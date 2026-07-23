# Compatibility

| Dashboard | Installer | Agent | Agent protocol | CentralPanel image | Agent config schema |
|---|---|---|---|---|---|
| >=1.0.0 | >=1.0.0 | >=1.3.0,<2.0.0 | 1 + bearer-v1 profile | digest from active Dashboard catalogue | 1 |

The Dashboard selects an exact Agent release compatible with the reported
Installer version and architecture. The Installer verifies the signed manifest
before changing the host. The Agent reports its protocol version during
readiness. Any mismatch stops finalization with `incompatible_component`.

`stable` and `beta` are catalogue selectors, not floating source branches.
