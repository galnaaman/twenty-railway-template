# Twenty CRM — Custom Railway Template (Opereo)

Custom Railway template for deploying [Twenty CRM](https://twenty.com/) instances as part of the Clawdi white-glove service.

## Architecture

| Service | Image | Purpose |
|---------|-------|---------|
| **postgres** | `postgres:16` | Primary database |
| **redis** | `redis:8.2.1` | Job queue & caching |
| **twenty-server** | `twentycrm/twenty:latest` | API & frontend server |
| **twenty-worker** | `twentycrm/twenty:latest` | Background job processor |

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `APP_SECRET` | Encryption secret (generate with `openssl rand -base64 32`) | **Required** |
| `SERVER_URL` | Public URL of the Twenty instance | **Required** |
| `PG_DATABASE_PASSWORD` | PostgreSQL password | **Required** |
| `STORAGE_TYPE` | Storage backend (`local` or `s3`) | `local` |
| `TAG` | Docker image tag | `latest` |

## Deployment

### Via Railway Button

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/template/YOUR_TEMPLATE_ID)

### Via Clawdi API

The Clawdi API deploys instances programmatically using the Railway GraphQL API. See `apps/api/src/services/railway/` in the Clawdi repo.

## Pinning Versions

By default, this template deploys `twentycrm/twenty:latest`. To pin to a specific version, update the `TAG` variable (e.g., `v0.40.0`).

Available tags: https://hub.docker.com/r/twentycrm/twenty/tags

## License

MIT
