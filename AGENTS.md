# AGENTS.md

## Cursor Cloud specific instructions

### Overview

AIxBlock is a monorepo containing a Django backend platform, a React frontend, a workflow engine (Activepieces fork), and several annotation editor modules. See `README.md` for the full getting-started guide.

### System dependencies

- **PostgreSQL 16** (or 14+), **Redis 7**, **Python 3.10**, **Node.js 18.19.0** (workflow) and **20.19.2** (frontend) via **nvm**, **pnpm** (globally installed).

### Services and ports

| Service | Command | Port | Notes |
|---|---|---|---|
| Platform backend | `source venv/bin/activate && set -a && source .env && set +a && python3 main.py` | 8080 (HTTPS, self-signed) | Must load `.env` vars before running |
| Platform worker | `source venv/bin/activate && set -a && source .env && set +a && python3 worker.py` | — | Background job processor (RQ) |
| Platform frontend | `cd frontend && nvm use 20.19.2 && PORT=3001 npm run start` | 3001 | Port 3000 conflicts with workflow backend; use PORT=3001 |
| Workflow engine | `make workflow-engine` | — | Uses Node 18.19.0 |
| Workflow backend | `make workflow-backend` | 3000 | Fastify API |
| Workflow frontend | `make workflow-frontend` | 4200 | Vite dev server; designed to be embedded in platform, shows "Page Not Found" when accessed directly |

### Key caveats

- **Start workflow before platform** to avoid database lock issues (per README).
- **Environment variables**: The Makefile uses `include .env` / `export`, but when running commands manually you must `set -a && source .env && set +a` first. The backend will fail with `SECRET_KEY setting must not be empty` otherwise.
- **Two Node.js versions**: `workflow/.nvmrc` = v18.19.0, `frontend/.nvmrc` = v20.19.2. Always `nvm use` before running commands in each directory.
- **Workflow frontend is embedded-only**: Navigating directly to `localhost:4200` shows "Page Not Found" because the `DefaultRoute` component renders 404 when not in embedded mode. This is by design.
- **Platform frontend pre-existing webpack errors**: The `@particle-network/authkit` package causes ~86 ESM module resolution errors (`antd`, `ahooks` imports). The dev server still runs but the UI may not fully render. This is a codebase issue, not a setup issue.
- **Database migrations**: Run `python3 migrate.py` with env vars loaded. This also seeds initial data and creates the admin user (`admin@test.com` / `admin123`).
- **Static files**: Run `mkdir -p static && python3 -c "from aixblock_core.server import _setup_env; _setup_env(); from django.core.management import call_command; call_command('collectstatic', '--noinput')"` with env vars loaded to collect Django admin static files.
- **Workflow install**: Use `make install-workflow` (runs `reset-workflow` first, then `npm install` + pnpm store setup). Warning about `${NPM_TOKEN}` in `.npmrc` is harmless for local dev.
- **Frontend install**: `cd frontend && nvm use && npm i --legacy-peer-deps`.

### Testing

- **Backend tests**: Django-based; run with `source venv/bin/activate && set -a && source .env && set +a && python3 -m pytest` or Django's test runner.
- **Frontend tests**: `cd frontend && npm test`.
- **Workflow tests**: `cd workflow && npx nx run-many --target=test` (Jest/Vitest based).
- **Lint (workflow)**: `cd workflow && npx nx run-many --target=lint`.

### Admin credentials (dev)

- Email: `admin@test.com`, Username: `admin`, Password: `admin123` (set in `.env.example`).
