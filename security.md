# Security

Enrollment secrets are at least 256 random bits and stored only as keyed
HMAC-SHA-256 values. User codes use a non-ambiguous alphabet, expire after ten
minutes and are brute-force limited. Bootstrap credentials are enrollment-bound
and expire after installation.

Each node receives an independent 256-bit-or-greater bearer token exactly once
during enrollment over verified HTTPS. The Dashboard stores it encrypted with
`APP_KEY`; serialized models and audit records hide it. The installer stores
only its SHA-256 digest in a root-protected file and clears the transient value.
Revocation deletes the Dashboard copy and disables scheduling. Token rotation
must generate a new value; tokens are never shared through a global `.env`
variable.

Agent releases are immutable, checksummed and signed with Ed25519. Stable
publication fails without the release private key. The public verification key
is `agent-release-public-key.txt`; the private key must exist only as a CI
secret.

PostgreSQL has no host port exposed publicly. Docker has no TCP API. Agent
9443 binds only to the installer-detected Traefik bridge gateway and the
firewall restricts it to that bridge subnet; it is not an operator-configured
public port. Dashboard-to-node traffic uses normal certificate-verified HTTPS
on 443. TLS verification is never disabled.

Traefik currently receives the Docker socket as a read-only bind mount because
its Docker provider requires event and label discovery. Read-only does not make
the Docker API a security boundary: production deployments should migrate to a
least-privilege, version-pinned socket proxy policy once that policy is
validated against the required Traefik API calls.
