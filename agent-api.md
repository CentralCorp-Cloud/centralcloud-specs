# Agent API protocol 1

All routes require a per-node Bearer token in production and are published only
through the node's certificate-verified Traefik HTTPS endpoint. The Agent stores
only the token SHA-256 digest and compares it in constant time. Legacy mTLS is
supported for existing nodes during migration. Mutations require UUID
`Idempotency-Key`, UUID `X-Correlation-ID` and an RFC3339
`X-Request-Timestamp`.

Existing lifecycle routes under `/v1/deployments` and `/v1/operations` remain
backward compatible. `GET /v1/health` reports identity, component health,
version, build metadata, protocol version and capabilities. `GET /v1/ready`
returns 200 only when SQLite, Docker and PostgreSQL are usable.
`GET /v1/resources` reports node capacity.

Error bodies use `{ "error": { "code", "message", "correlation_id" } }`.
Secrets, credentials and raw request payloads must never appear in errors.
