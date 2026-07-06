# trvl-infra

Deployment infrastructure for the **TRVL** platform. This repo defines the reverse proxy and the Docker Compose stack that runs the isolated **dev** and **prod** backend environments side by side on a single host.

## Contents

- **`nginx.conf`** — Nginx reverse proxy. Terminates TLS (Let's Encrypt) for `cvision.site` and routes by path prefix:
  - `/dev/*`  → `trvl-back-dev` (development container)
  - `/prod/*` → `trvl-back-main` (production container)
  - Redirects all HTTP → HTTPS and handles CORS preflight (`OPTIONS`) requests.
- **`docker-compose.yml`** — Orchestrates the proxy, both backend environments (pulled from GHCR), and a dedicated PostgreSQL instance per environment, each with its own persistent volume and health check.

## Services

| Service | Description | Port |
|:---|:---|:---|
| `trvl-proxy` | Nginx + TLS reverse proxy | 80, 443 |
| `trvl-back-dev` | Dev backend (`ghcr.io/facultaddeingenieria/trvl-back-dev`) | via proxy `/dev` |
| `trvl-db-dev` | Dev PostgreSQL 17.6 | 5432 |
| `trvl-back-main` | Prod backend (`ghcr.io/facultaddeingenieria/trvl-back-main`) | via proxy `/prod` |
| `trvl-db-prod` | Prod PostgreSQL 17.6 | 5431 |

## Setup

1. Create the environment files (not committed — see `.gitignore`):
   ```bash
   cp .env.example .env.dev
   cp .env.example .env.prod
   # edit both with the real values for each environment
   ```
2. Ensure Let's Encrypt certificates exist at `/etc/letsencrypt/live/cvision.site/`.
3. Authenticate to GHCR and start the stack:
   ```bash
   docker login ghcr.io
   docker compose up -d
   ```

The CD pipelines in `trvl-back` push new images to GHCR and remotely restart the corresponding service here (`dev` branch → `trvl-back-dev`, `main` branch → `trvl-back-main`).
