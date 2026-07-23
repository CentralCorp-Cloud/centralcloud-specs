# Architecture

The installer initiates an outbound HTTPS device authorization flow. The
Dashboard stores only keyed hashes of enrollment secrets. Once approved, it
reserves one Node in `PROVISIONING` and returns the immutable node identity,
requested Agent release, expected DNS name and a high-entropy per-node bearer
token. The Dashboard stores that token using Laravel encrypted casts. The
installer immediately reduces it to a SHA-256 digest; only that digest is
written on the node.

Traefik obtains the public server certificate with ACME, terminates HTTPS on
443 and forwards requests to the Agent on the node-local Docker bridge. Port
9443 is bound only to the automatically detected bridge gateway, denied from
public networks and allowed only from the Traefik subnet. This remains true
when firewall management is explicitly skipped. Operators do not maintain
Dashboard or node CIDR allowlists. The legacy CSR/mTLS endpoint remains
available only for already deployed protocol-1 nodes during migration.

The installer configures Docker, PostgreSQL, Traefik and the Agent, reports
monotonic progress, then submits a sanitized validation report. The Dashboard
performs its own HTTPS Bearer calls to `/v1/ready` and `/v1/resources`; only this
successful independent check changes the Node to `READY`.

The Dashboard uses bounded HTTP requests and polling. Cleanup and validation
retries are part of `centralcloud:tick`, so shared hosting needs neither Redis
nor a permanent worker.
