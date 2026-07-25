# CentralPanel runtime contract

- Official image: `ghcr.io/centralcorp-cloud/centralpanel-cloud`, selected by
  immutable digest; linux/amd64 and linux/arm64.
- The image defaults to `10001:10001`; a managed node overrides this with the
  numeric non-root UID/GID of its Agent service so panels, protected secrets
  and backup helpers share the bind-mount ownership. It exposes HTTP 8080 and
  declares a `/up` healthcheck.
- Root filesystem is read-only; capabilities are dropped and
  `no-new-privileges` is enabled.
- The only persistent mount is `/app/storage`. `/tmp` and `/run` are tmpfs.
- PostgreSQL uses `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER` and
  `PGPASSWORD_FILE`/`DB_PASSWORD_FILE`.
- Managed values include `APP_ENV`, `APP_URL`, `CENTRALPANEL_MODE`,
  `CLOUD_PROJECT_ID`, `PANEL_MANAGED`, `CENTRALCLOUD_STORAGE_ROOT=/app/storage`
  and `CENTRALCLOUD_STORAGE_QUOTA_BYTES`. Secrets are mounted as files.
- The storage quota covers all of `/app/storage`. CentralPanel displays usage
  and blocks client additions that would exceed it. Technical Laravel writes
  remain available so the application can operate even at the limit.
- With `PANEL_MANAGED=true`, Traefik supplies trusted `X-Forwarded-*` headers;
  Laravel generates pages, forms and asset URLs with the forwarded HTTPS
  scheme.
- Installation: `php artisan auto:install
  --bootstrap-file=/run/secrets/panel_bootstrap.json --no-interaction`.
- Upgrade: replace the digest, run `php artisan migrate --force
  --no-interaction`, healthcheck, and roll back on failure.
- Reset: `php artisan panel:admin-reset
  --bootstrap-file=/run/secrets/panel_admin_reset.json --no-interaction`.
- Stop and soft delete preserve PostgreSQL, encrypted secrets, backups and
  `/app/storage`. Purge is a separate Agent business operation requiring its
  one-time purge token.
