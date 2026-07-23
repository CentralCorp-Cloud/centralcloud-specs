# CentralPanel runtime contract

- Official image: `ghcr.io/centralcorp-cloud/centralpanel-cloud`, selected by
  immutable digest; linux/amd64 and linux/arm64.
- Runs as `10001:10001`, exposes HTTP 8080, and declares a `/up` healthcheck.
- Root filesystem is read-only; capabilities are dropped and
  `no-new-privileges` is enabled.
- The only persistent mount is `/app/storage`. `/tmp` and `/run` are tmpfs.
- PostgreSQL uses `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER` and
  `PGPASSWORD_FILE`/`DB_PASSWORD_FILE`.
- Managed values include `APP_ENV`, `APP_URL`, `CENTRALPANEL_MODE`,
  `CLOUD_PROJECT_ID` and `PANEL_MANAGED`. Secrets are mounted as files.
- Installation: `php artisan auto:install
  --bootstrap-file=/run/secrets/panel_bootstrap.json --no-interaction`.
- Upgrade: replace the digest, run `php artisan migrate --force
  --no-interaction`, healthcheck, and roll back on failure.
- Reset: `php artisan panel:admin-reset
  --bootstrap-file=/run/secrets/panel_admin_reset.json --no-interaction`.
- Stop and soft delete preserve PostgreSQL, encrypted secrets, backups and
  `/app/storage`. Purge is a separate Agent business operation requiring its
  one-time purge token.
