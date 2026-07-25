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

Creating a deployment includes `resources.storage_bytes`, expressed as a
positive integer number of bytes. Agents supporting this contract advertise
the `storage_quota_v1` capability and pass the value to CentralPanel through
`CENTRALCLOUD_STORAGE_QUOTA_BYTES`.

`GET /v1/deployments/{id}` includes:

```json
{
  "resources": {
    "memory_bytes": 536870912,
    "cpu_limit": 0.5,
    "storage_bytes": 5368709120
  },
  "storage": {
    "limit_bytes": 5368709120,
    "used_bytes": 314572800,
    "measured_at": "2026-07-25T07:00:00Z"
  }
}
```

Usage is the sum of logical sizes of regular files under the deployment's
`/app/storage` mount. Symbolic links are not followed.

Error bodies use `{ "error": { "code", "message", "correlation_id" } }`.
Secrets, credentials and raw request payloads must never appear in errors.
