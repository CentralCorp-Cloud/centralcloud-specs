# Stable errors

Enrollment errors: `enrollment_disabled`, `authorization_pending`,
`slow_down`, `access_denied`, `expired_token`, `invalid_token`,
`token_consumed`, `enrollment_revoked`, `progress_out_of_order`,
`idempotency_conflict`, `invalid_csr`, `invalid_csr_san`,
`certificate_already_issued`, `certificate_not_required`,
`completion_already_recorded`, `incompatible_component`,
`validation_failed`, `agent_unreachable`, `agent_identity_mismatch`.

Installer errors use uppercase component codes, including
`UNSUPPORTED_OS`, `UNSUPPORTED_ARCH`, `SYSTEMD_REQUIRED`,
`ROOT_REQUIRED`, `INSUFFICIENT_MEMORY`, `INSUFFICIENT_DISK`,
`PORT_IN_USE`, `POSTGRES_PORT_IN_USE`, `MANIFEST_INVALID`,
`SIGNATURE_INVALID`, `CHECKSUM_MISMATCH`, `CERTIFICATE_INVALID`,
`SSH_PROTECTION_FAILED` and `VALIDATION_FAILED`.

Public messages must be actionable and sanitized. A correlation ID is always
included; private keys, tokens, passwords, Authorization headers and raw secret
payloads are forbidden.
