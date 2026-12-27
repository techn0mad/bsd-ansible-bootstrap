# TODO

## Functionality

### Deactivation and uninstallation

- [ ] Implement `./install.sh --disable-boot-hook`.
    - Disable automatic boot-time reconciliation.
    - Preserve the existing Ansible readiness configuration.
    - Preserve the locally stored controller trust configuration.
    - Permit subsequent reactivation without reinitializing trust.
- [ ] Implement `./install.sh --uninstall`.
    - Disable and remove boot-time integration.
    - Remove the installed bootstrap components.
    - Remove the locally stored controller trust configuration.
    - Preserve the existing Ansible readiness configuration.
    - Preserve diagnostic logs.
- [ ] Implement `./install.sh --revoke-trust`.
    - Disable automatic reconciliation.
    - Ensure that reconciliation is not in progress.
    - Remove the locally stored controller trust configuration.
    - Remove the controller's authorized SSH key.
    - Address existing authenticated sessions.
    - Verify that controller access has been revoked.
- [ ] Ensure that all lifecycle operations are idempotent.
- [ ] Extend the platform adapter contract to support these operations.

## Verification

### Readiness contract

- [ ] Verify detection of violations of each readiness invariant.
- [ ] Verify repair of each violated readiness invariant.
- [ ] Verify that reconciliation makes no unnecessary changes when
      all readiness invariants are satisfied.
- [ ] Verify that unsuccessful reconciliation returns an appropriate
      exit status and diagnostic information.

### Lifecycle operations

- [ ] Verify that deactivation preserves Ansible readiness.
- [ ] Verify that automatic reconciliation can be re-enabled following
      deactivation.
- [ ] Verify that uninstallation preserves Ansible readiness.
- [ ] Verify that revoked controller trust is not restored at boot.
- [ ] Verify that repeated lifecycle operations are harmless.
- [ ] Verify that unrelated system configuration is preserved.

### Platform acceptance testing

- [ ] Execute the documented Quick Start on a pristine OpenBSD system.
- [ ] Execute the documented Quick Start on a pristine FreeBSD system.
- [ ] Execute the documented Quick Start on a pristine NetBSD system.
- [ ] Verify boot-time reconciliation on each supported platform.
- [ ] Execute lifecycle operation tests on each supported platform.

## Documentation

- [ ] Document the supported platform and compatibility matrix:
    - Operating system releases.
    - Python versions.
    - `ansible-core` versions.
    - Required Ansible collections.
- [ ] Document scope and limitations explicitly.
- [ ] Document platform-specific deactivation, uninstallation and
      trust-revocation procedures.
- [ ] Document exit status conventions and diagnostic information.
- [ ] Update the platform adapter contract.
- [ ] Update the README with lifecycle command invocations once
      implemented and verified.
- [ ] Document the procedure for replacing or rotating the trusted
      controller public key.

## Release engineering

- [ ] Define release acceptance criteria.
- [ ] Automate platform compatibility and regression testing where
      practical.
- [ ] Publish test results for each release.
- [ ] Evaluate signed release artifacts and independently verifiable
      archive checksums.
