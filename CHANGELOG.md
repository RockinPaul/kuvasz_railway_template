# Changelog

## 2026-12-03 — first release

- `kuvasz` from `kuvaszmonitoring/kuvasz:4.9.0` (released 2026-11-29) with `ADMIN_USER=admin`, `ENABLE_MCP_SERVER=true`, `TZ=UTC`.
- `Postgres` built from `postgres/Dockerfile` (Railway's `postgres-ssl:18` with `PGDATA` baked in), 5 GB volume; `kuvasz` reaches it through `DATABASE_HOST` and `DATABASE_PASSWORD` references.
- Generated admin password, REST API key, MCP key and JWT signing secret. Zero inputs at deploy.
- Healthcheck `/api/v2/health` with a 300 s timeout, restart policy always.

### Upgrading an existing deployment

Back up the Postgres volume, bump the tag (or redeploy from this repo), and watch the first start's migration logs. Downgrades are not supported.
