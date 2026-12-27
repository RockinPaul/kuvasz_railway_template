# Changelog

## 2026-12-27 — kuvasz 4.11.1

- `kuvasz` runs `kuvaszmonitoring/kuvasz:4.11.1` (was 4.9.0), across four releases (4.10.0, 4.10.1, 4.11.0, 4.11.1). No variable was added, renamed or made required.
- Three forward-only migrations run at the first start: `V38` (heartbeat history for push monitors), `V39` (meta values on monitors) and `V40` (DNS monitors can read every section of an answer).
- **Security (4.11.0):**
  - HTTP Basic authentication is off. The API and the web UI no longer accept `admin` and its password in an `Authorization: Basic` header; use `ADMIN_API_KEY` for scripts. The login form works as before.
  - Micronaut's `/api/v2/beans`, `/api/v2/info`, `/api/v2/metrics`, `/api/v2/refresh`, `/api/v2/routes` and `/api/v2/threaddump` are off, also with the API key. The healthcheck `/api/v2/health` is unchanged.
  - The web UI can no longer be shown in a frame on another site. Published status pages still can.
  - A YAML import sent by another website through a signed-in browser is rejected, and API errors no longer include database error details.
  - The image takes Alpine's current security fixes and drops fonts and `openssl`, which kuvasz does not use. 4.11.1 updates dependencies with known vulnerabilities.
- **4.10.0:** a request header value on an HTTP monitor that contains `{{`, `{%` or `{#` is now read as a template; wrap a literal one in `{% verbatim %}…{% endverbatim %}`. The host of an ICMP, TCP or DNS monitor can no longer be empty, start with `-` or contain spaces. Existing monitors are only checked again when you edit them.
- New optional variables: `ENABLE_MCP_READ_ONLY_MODE=true` limits MCP clients to reading, and `ENABLE_FAILED_AUTHENTICATION_LOGGING=true` logs failed logins and wrong API keys. Behind Railway's proxy the logged address is the proxy's.

### Upgrading an existing deployment

1. Back up the `Postgres` volume. The migrations are forward-only and kuvasz does not support downgrades.
2. Redeploy `kuvasz` from this repo's `main`. `Postgres` is unchanged.
3. If a script signs in with `Authorization: Basic`, switch it to `X-API-KEY: YOUR-ADMIN_API_KEY`.

Rehearsed on Railway on 2026-12-27 with two one-click copies of the published template:

- **In place:** a copy on 4.9.0 got an HTTP monitor and a push monitor with one heartbeat, then its `kuvasz` service was redeployed from this version. Flyway went from 37 to 40 applied migrations (`V38` to `V40` in under a second), the healthcheck ran and passed, both monitors kept their ids, settings and `UP` status, the HTTP monitor went on checking every minute, a new heartbeat was accepted on the old push URL, and the old monitor took a meta value.
- **Fresh:** a copy whose database was dropped and recreated first, so 4.11.1 built the schema itself: 40 migrations in three seconds, healthcheck passed, new monitors reached `UP`.
- On both: `/api/v2/health` 200 without credentials; the monitor API 401 without a key, with the MCP key and with `Authorization: Basic` (200 with Basic on 4.9.0); `/api/v2/routes`, `/beans`, `/info`, `/metrics` and `/threaddump` 404 with the API key (`/routes` was 200 on 4.9.0); the login form signs in with `ADMIN_PASSWORD` and rejects a wrong password; `/login` carries `X-Frame-Options: SAMEORIGIN`; `/mcp` 401 without a token and with the REST key, 200 with `ADMIN_MCP_API_KEY`, 52 tools.

## 2026-12-03 — first release

- `kuvasz` from `kuvaszmonitoring/kuvasz:4.9.0` (released 2026-11-29) with `ADMIN_USER=admin`, `ENABLE_MCP_SERVER=true`, `TZ=UTC`.
- `Postgres` built from `postgres/Dockerfile` (Railway's `postgres-ssl:18` with `PGDATA` baked in), 5 GB volume; `kuvasz` reaches it through `DATABASE_HOST` and `DATABASE_PASSWORD` references.
- Generated admin password, REST API key, MCP key and JWT signing secret. Zero inputs at deploy.
- Healthcheck `/api/v2/health` with a 300 s timeout, restart policy always.

### Upgrading an existing deployment

Back up the Postgres volume, bump the tag (or redeploy from this repo), and watch the first start's migration logs. Downgrades are not supported.
