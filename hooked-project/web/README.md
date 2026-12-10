# Hookd web application

This directory contains the Next.js application within the Hookd repository. Hookd is a prototype; these instructions describe the checked-in implementation and do not certify production readiness.

## Run locally

From the repository root:

```bash
cd hooked-project/web
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Storage configuration

The application uses a local JSON key-value store by default in development, written to `.data/kv-store.json`. To use PostgreSQL, set `DATABASE_URL` to a `postgres://` or `postgresql://` connection string. The application creates its `app_kv` table when it first connects.

Production mode requires a PostgreSQL `DATABASE_URL`; file-based JSON storage is disabled in production. Configure secrets through the deployment environment, not source control:

- `DATABASE_URL` — PostgreSQL connection string.
- `ADMIN_DASHBOARD_KEY` — protects admin API operations and the system config check.
- `FICA_ENCRYPTION_KEY` — encryption key required by the production configuration check.

Do not expose these values as `NEXT_PUBLIC_*` variables. The source includes development-only fallback values; do not rely on them in a deployed environment.

## Operational routes

- `GET /api/system/database` — reports the active storage backend and store readiness.
- `GET /api/system/config` — reports whether required production configuration is present; requires the admin key.
- `POST /api/system/database/migrate` — imports legacy `.data/*.json` stores; requires the admin key.

These are implementation details, not a substitute for deployment access controls or operational review.

## Checks

The package scripts are:

```bash
npm run lint
npm run test
npm run build
```

The test script runs the checked-in Node test files through `tsx`. No result is implied by listing the commands.
