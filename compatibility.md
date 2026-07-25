# Compatibility

| Dashboard | Installer | Agent | Agent protocol | CentralPanel image | Agent config schema |
|---|---|---|---|---|---|
| >=1.0.0 | >=1.0.0 | >=1.3.0,<2.0.0 | 1 + bearer-v1 profile | digest from active Dashboard catalogue | 1 |

The Dashboard selects an exact Agent release compatible with the reported
Installer version and architecture. The Installer verifies the signed manifest
before changing the host. The Agent reports its protocol version during
readiness. Any mismatch stops finalization with `incompatible_component`.

`stable` and `beta` are catalogue selectors, not floating source branches.

The corrected managed-runtime bundle introduced in July 2026 is Installer
`1.0.9`, Agent `1.3.2` and CentralPanel `1.1.13` (or newer compatible
versions). This bundle is required to combine dynamic service UID/GID,
PostgreSQL firewall ordering, systemd runtime-directory creation, redacted
container diagnostics and HTTPS URL generation behind Traefik.

Per-plan storage quotas require Agent `1.3.5` and CentralPanel `1.1.14` or
newer. The Dashboard schedules quota-aware deployments only on nodes
advertising `storage_quota_v1`.
