# Ansible Bootstrap Service

## Who?

`bsd-ansible-bootstrap` is intended for system administrators who
manage BSD-based systems using Ansible.

## What?

`bsd-ansible-bootstrap` is a lightweight, idempotent bootstrap service
that establishes and maintains Ansible readiness on BSD hosts.

Implemented in POSIX shell, it uses native operating system facilities
and requires no pre-existing installation of third-party software on
the target host.

It configures FreeBSD, OpenBSD and NetBSD systems to satisfy the
[Ansible managed-node
requirements](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html#managed-node-requirements)
and establishes the authentication and privilege escalation
capabilities necessary for remote management.

## When?

The configuration is idempotent and can be reapplied at any time. Once
automatic reconciliation has been enabled, the service performs a
self-check and, if necessary, repairs the configuration at every
system boot.

## Where?

The tool can be downloaded as a release archive from GitHub, and is
installed from a local terminal session on the target system.

## Why?

Ansible requires certain capabilities to be present on a managed host
before it can provision that host. A newly installed BSD system does
not necessarily provide all of these capabilities, creating a
bootstrapping problem: the configuration management tool cannot be
used until its own prerequisites have been established.

Furthermore, these prerequisites can become unsatisfied during the
operational lifetime of a system, potentially rendering the host
inaccessible to Ansible.

This tool provides a consistent, platform-independent mechanism for
establishing and maintaining those prerequisites, reducing manual
intervention and simplifying the deployment and operation of BSD-based
infrastructure.

## How?

The tool consists of a common reconciliation engine and a set of
operating system-specific adapters. The engine defines what
constitutes an Ansible-ready system, while the adapters implement the
necessary operations using each operating system's native privilege
escalation mechanism, package management, service management and
security facilities. Rather than unconditionally executing a sequence
of installation commands, the engine inspects the actual system state,
identifies unsatisfied prerequisites, makes the necessary corrections
and verifies the resulting configuration. This process is idempotent,
meaning that subsequent executions on a correctly configured system
make no unnecessary changes.

During initial installation, the administrator establishes a trust
relationship between the managed host and the Ansible controller by
supplying the controller's public SSH key. A separate controller-side
test utility then verifies remote authentication, Python
compatibility, privilege escalation, Ansible module execution and
reconciliation idempotency. Once these tests have passed, the
administrator can enable automatic reconciliation at system startup.

Unlike a conventional bootstrap script that runs only once, the tool
can continue to maintain Ansible readiness throughout the operational
lifetime of the system. Once automatic reconciliation has been
enabled, it checks for configuration drift at each boot and repairs
discrepancies where it can safely do so, without requiring the Ansible
controller to be available. Its responsibilities are deliberately
limited to maintaining the infrastructure necessary for Ansible to
function, leaving all other aspects of system configuration and
application provisioning to Ansible itself.

### Readiness contract

A host is considered ready for Ansible management when the following
five invariants are satisfied:

1. The SSH service is correctly configured, enabled at boot and
   running.
2. A dedicated `ansible` service account exists and is usable.
3. The trusted controller's public SSH key is installed in the service
   account's authorized keys with appropriate ownership and
   permissions.
4. An Ansible-compatible Python interpreter is installed and
   executable by the service account.
5. The service account can escalate privileges to root
   noninteractively using the platform's supported privilege
   escalation mechanism.

These invariants describe the local system state required for Ansible
management. End-to-end readiness also depends on network connectivity
and correct controller configuration, and is verified separately using
the controller-side test utility.

### Operating model

1. **Initialize trust once.** Supply the controller's *public* SSH key
   through a trusted installation channel (console, installer
   customization, provider provisioning API, or a separately
   authenticated download). The bootstrap initializer validates and
   stores the key in a root-controlled local configuration.
2. **Verify identity.** Display and log the key's SHA-256 SSH
   fingerprint. Optionally require an expected fingerprint supplied
   through an **independent trusted channel**; reject a mismatch. A
   digest delivered alongside a substituted key does not, by itself,
   authenticate that key.
3. **Reconcile.** At boot (if enabled) or when invoked manually, check
   the five readiness invariants and repair only those that need
   repair. Verify the resulting state before reporting success.
4. **Hand off.** Exit. Ansible manages everything outside the
   readiness contract.

A completion marker may be retained for diagnostics, but **must not
substitute for checking actual system state**: a host can lose Python
or its authorized key after an earlier successful bootstrap.

### Security model

The bootstrap service executes with root privileges and establishes a
persistent trust relationship between the managed host and the Ansible
controller. Possession of the corresponding controller private key,
together with access to the managed host's SSH service, provides the
ability to execute commands with root privileges.

The controller's private key must therefore be appropriately
protected. Only the public key is installed on the managed host.

Once automatic reconciliation has been enabled, removal of the Ansible
service account, its authorized controller key or its privilege
escalation configuration may be treated as configuration drift and
repaired at a subsequent boot.

Before revoking controller access, administrators must disable
automatic reconciliation and remove the locally stored controller
trust configuration. Simply removing the controller's authorized SSH
key may result in its restoration at the next system boot.

Disabling reconciliation and removing the stored trust configuration
does not itself revoke existing SSH access or privilege escalation
permissions.

## Quick start

The following procedure prepares a newly installed OpenBSD, FreeBSD or
NetBSD host for Ansible management and enables automatic maintenance
of Ansible readiness at boot.

### Prerequisites

**Target host:**

- A minimal installation of OpenBSD, FreeBSD or NetBSD. Currently
  validated on OpenBSD 7.9, FreeBSD 15.1 and NetBSD 11.0.
- Root console access.
- Network connectivity, DNS resolution and access to the operating
  system's package repositories.

**Ansible controller:**

- A compatible installation of `ansible-core`. Currently validated
  against version 2.21.
- An Ed25519 SSH key pair.
- A local checkout of this repository.
- The `community.general` Ansible collection if managing OpenBSD
  hosts.

No additional software needs to be installed on the target before
beginning.

### 1. Prepare the controller's SSH public key

The examples assume that the controller uses its default Ed25519 SSH
key. If a dedicated Ansible key is used, substitute the appropriate
key path and configure the controller to use the corresponding private
key.

On the **controller**, display the public key and its SHA-256 fingerprint:

```sh
cat ~/.ssh/id_ed25519.pub
ssh-keygen -lf ~/.ssh/id_ed25519.pub -E sha256 | awk '{print $2}'
```

The installer will prompt for the complete public key and, optionally,
its fingerprint.

Never copy the controller's private key to the target.

### 2. Download and install the bootstrap service

On the **target, as root**, select a release tag from the [available
releases](https://github.com/techn0mad/bsd-ansible-bootstrap/releases).

Start a POSIX-compatible shell:

```sh
/bin/sh
```

Enter the desired release tag when prompted:

```sh
VERSION=
while [ -z "${VERSION}" ]; do
    printf 'Enter release tag: '
    IFS= read -r VERSION || exit 1
done

URL="https://codeload.github.com/techn0mad/bsd-ansible-bootstrap/tar.gz/refs/tags/${VERSION}"
```

Ensure that a valid release tag has been entered before proceeding.

Download and extract the release archive using the operating system's
native utilities.

```sh
WORKDIR=$(mktemp -d /tmp/bsd-ansible-bootstrap.XXXXXXXX) || exit 1
cd "${WORKDIR}" || exit 1
pwd
```

**OpenBSD and NetBSD:**

```sh
ftp -o bsd-ansible-bootstrap.tar.gz "${URL}" &&
    tar xzf bsd-ansible-bootstrap.tar.gz || exit 1
```

**FreeBSD:**

```sh
fetch -o bsd-ansible-bootstrap.tar.gz "${URL}" &&
    tar xzf bsd-ansible-bootstrap.tar.gz || exit 1
```

Retain the extracted installation directory until automatic
reconciliation has been enabled in step 4.

Release tags follow the `v`-prefixed version convention. GitHub's
generated source archive omits the leading `v` from the extracted
directory name.

Enter the platform-specific installation directory and run the
installer:

```sh
cd "bsd-ansible-bootstrap-${VERSION#v}/$(uname -s)" &&
    ./install.sh || exit 1
```

Supply the controller's public key and optional fingerprint when prompted.

The installer establishes the prerequisites for Ansible management and
verifies the resulting system configuration. Record the reported
values of `ansible_python_interpreter` and `ansible_become_method` for
use in your Ansible inventory.

Automatic boot-time reconciliation is not yet enabled.

### 3. Validate the target

On the **controller**, establish SSH host-key trust with the target,
verifying its host-key fingerprint through a trusted channel.

From a local checkout of the repository corresponding to the selected
release, run:

```sh
sh lib/controller-test.sh -a 192.168.1.88
```

Replace `192.168.1.88` with the target's IP address or hostname.

The test suite verifies SSH authentication, controller key identity,
Python availability, Ansible module execution, privilege escalation
and reconciliation idempotency.

A successful test run reports zero failures and returns an exit status
of zero.

Resolve any reported failures before proceeding.

### 4. Enable automatic reconciliation

On the **target, as root**, return to the platform-specific
installation directory and run:

```sh
./install.sh --enable-boot-hook
```

The bootstrap service will now run automatically at each system
startup, checking and repairing the prerequisites for Ansible
management.

Boot-time reconciliation results are recorded in:

```text
/var/log/ansible-bootstrap.log
```

The service exits after reconciliation; no resident daemon is required.

### 5. Configure the Ansible inventory

On the **controller**, add the target to your Ansible inventory using
the interpreter path and privilege escalation method reported by the
installer.

The following example illustrates an inventory containing all three
supported platforms:

```ini
[bsd]
openbsd ansible_host=192.168.1.87 ansible_python_interpreter=/usr/local/bin/python3.13 ansible_become_method=community.general.doas
freebsd ansible_host=192.168.1.88 ansible_python_interpreter=/usr/local/bin/python3.14 ansible_become_method=sudo
netbsd  ansible_host=192.168.1.89 ansible_python_interpreter=/usr/pkg/bin/python3.14 ansible_become_method=sudo

[bsd:vars]
ansible_user=ansible
ansible_become=true
```

Use the interpreter paths reported by your own hosts rather than
assuming those shown above.

Verify connectivity and privilege escalation:

```sh
ansible -i inventory.ini bsd -e ansible_become=false -m ping
ansible -i inventory.ini bsd -b -m command -a 'id -u'
```

All hosts should respond successfully, and the second command should
return `0` for each host.

The hosts are now ready for provisioning by Ansible.

### Subsequent operation

The bootstrap service can also be invoked manually on the target as
root.

Check readiness without modifying the system:

```sh
/usr/local/libexec/ansible-bootstrap check
```

Reconcile and verify readiness:

```sh
/usr/local/libexec/ansible-bootstrap apply
```

For platform-specific requirements, limitations and troubleshooting,
consult the [OpenBSD](OpenBSD/README.md), [FreeBSD](FreeBSD/README.md)
or [NetBSD](NetBSD/README.md) documentation.

## Deactivation and uninstallation

Deactivation, uninstallation and revocation of controller trust are
distinct operations. Administrators should select the operation
appropriate to their requirements.

Perform these operations as root on the target system, preferably from
a local console or through an independent administrative connection.

### Deactivation

Deactivation disables automatic reconciliation at system startup
without removing the bootstrap service or modifying the existing
Ansible readiness configuration.

The host remains manageable by Ansible, but configuration drift is no
longer detected and repaired automatically at boot. Manual invocation
of the reconciliation engine remains possible.

Automatic reconciliation can subsequently be re-enabled without
reinitializing controller trust.

### Uninstallation

Uninstallation removes the bootstrap service, its boot-time
integration and its locally stored configuration, including the
stored controller public key.

The existing Ansible readiness configuration is preserved, including:

- The SSH service and its configuration.
- The `ansible` service account.
- The controller's authorized SSH key.
- The Python interpreter.
- The privilege escalation configuration.

This allows an administrator to discontinue use of the bootstrap
service without interrupting management of the host by Ansible.

Packages and operating system facilities that may be used by other
applications should not be removed as a consequence of uninstalling
the bootstrap service.

### Revocation of controller trust

Revoking controller trust requires explicit removal of the
authentication and authorization configuration that permits the
controller to manage the host.

To revoke controller trust:

1. Disable automatic reconciliation.
2. Ensure that no reconciliation operation is in progress.
3. Remove the locally stored controller trust configuration.
4. Remove the controller's public SSH key from the service account's
   authorized keys.
5. Terminate any existing sessions and processes associated with the
   revoked controller.
6. Remove the privilege escalation permissions associated with the
   service account if they are no longer required.
7. Disable or remove the service account if it is no longer required.
8. Verify that the revoked controller can no longer authenticate to
   or manage the target.

Removing only the controller's authorized SSH key while automatic
reconciliation remains enabled may result in its restoration at a
subsequent system boot.

Revocation prevents subsequent authorized access but does not undo
changes previously made by the controller.

### Platform-specific procedures

Consult the [OpenBSD](OpenBSD/README.md),
[FreeBSD](FreeBSD/README.md) or [NetBSD](NetBSD/README.md)
documentation for platform-specific deactivation, uninstallation
and trust-revocation procedures.

### Implementation status:

The following section describes the intended behaviour of
deactivation, uninstallation and controller trust
revocation. Automated support for these operations is planned. See
`TODO.md`.
