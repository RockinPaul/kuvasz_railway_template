# kuvasz on Railway

A one-click [Railway](https://railway.com) template for [kuvasz](https://github.com/kuvasz-uptime/kuvasz), the open-source uptime and SSL monitor with status pages, a REST API and an MCP server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kuvasz)

## What it deploys

| Service | Runs | Source |
|---|---|---|
| `kuvasz` | kuvasz 4.11.1, port 8080 | this repo's `Dockerfile` (`FROM kuvaszmonitoring/kuvasz:4.11.1`) |
| `Postgres` | PostgreSQL 18, private network only | `postgres/Dockerfile` (`FROM ghcr.io/railwayapp-templates/postgres-ssl:18` with `PGDATA` baked in), 5 GB volume |

Healthcheck `/api/v2/health` (300 s timeout for first-start migrations). Restart policy: always.

## First login

1. In Railway, open the `kuvasz` service → **Variables** and copy `ADMIN_PASSWORD`.
2. Open the service's public domain and sign in as `admin`.
3. Add monitors, notification integrations and status pages in the UI, or through the API or YAML.

```bash
curl https://YOUR-DOMAIN/api/v2/http-monitors -H "X-API-KEY: YOUR-ADMIN_API_KEY"
```

MCP: `https://YOUR-DOMAIN/mcp`, bearer token `ADMIN_MCP_API_KEY` (the REST key is not accepted there).

## Variables (`kuvasz` service)

| Variable | Default | Purpose |
|---|---|---|
| `ADMIN_PASSWORD` | `${{secret(24)}}` | Web login password for `admin`. |
| `ADMIN_API_KEY` | `${{secret(32)}}` | REST API key. |
| `ADMIN_MCP_API_KEY` | `${{secret(32)}}` | MCP key, separate from the REST key. |
| `MICRONAUT_SECURITY_TOKEN_JWT_SIGNATURES_SECRET_GENERATOR_SECRET` | `${{secret(64)}}` | Signs web sessions; fixed so logins survive restarts. |
| `DATABASE_HOST` | `${{Postgres.RAILWAY_PRIVATE_DOMAIN}}` | Database host on the private network. |
| `DATABASE_PASSWORD` | `${{Postgres.POSTGRES_PASSWORD}}` | Database password, generated on the `Postgres` service (`${{secret(32)}}`). |

Set in the image: `ADMIN_USER=admin`, `ENABLE_MCP_SERVER=true`, `TZ=UTC`, `DATABASE_PORT=5432`, `DATABASE_NAME=postgres`, `DATABASE_USER=postgres`. Two optional switches worth knowing: `ENABLE_MCP_READ_ONLY_MODE=true` limits MCP clients to reading, and `ENABLE_FAILED_AUTHENTICATION_LOGGING=true` logs failed logins and wrong API keys. Every other setting in the [configuration reference](https://kuvasz-uptime.dev/setup/configuration/) can be added as a variable (OIDC, retention, metrics exporters, SMTP).

## How it fits together

- **Bind:** kuvasz (Micronaut/Netty) listens on `[::]:8080`, which accepts IPv4 and IPv6, so the public edge and the private network both reach it.
- **Postgres without literal variables:** the stock Railway Postgres service carries fixed-value variables (`PGDATA`, `POSTGRES_USER`, …) that template generation turns into blank required fields. The template's `Postgres` builds `postgres/Dockerfile` instead, which bakes `PGDATA` into the image and uses the image's default user and database, so only the generated password remains a variable.
- **No app volume:** all state is in Postgres. The image's `/config/kuvasz.yml` is upstream's empty placeholder; YAML-as-code needs a file you add yourself.
- **Memory:** upstream caps the heap at 192 MB (`JAVA_TOOL_OPTIONS`); the process uses more than that in total (JVM and Netty native memory). Raise the heap with that variable if you run hundreds of monitors.
- **Public routes:** besides the login page and `/api/v2/health`, published status pages and push-monitor heartbeat URLs are anonymous by design. Heartbeat URLs carry a per-monitor secret; treat them as credentials.
- **OIDC:** with `ENABLE_OIDC=true` every identity the provider accepts gets full rights and the admin password is no longer used; set `OIDC_ALLOWED_EMAILS` or restrict at the provider.
- **Not supported:** Docker container monitors (they need the host's Docker socket). Email alerts need SMTP, which Railway blocks below the Pro plan; use Slack, Discord, Telegram, PagerDuty, ntfy or webhooks.

## Upgrading

Bump the tag in `Dockerfile`, read the [upgrade notes](https://kuvasz-uptime.dev/upgrade-notes/), back up the Postgres volume, redeploy. Migrations run at start; downgrades are not supported.
