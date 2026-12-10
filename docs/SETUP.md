# Setup

Local development setup for Atlas Univerziteta. For hosting and production configuration, see [DEPLOYMENT.md](./DEPLOYMENT.md).

## Prerequisites

- Node.js 26.x and npm
- Docker with Compose, for the development database (or a PostgreSQL installed on your machine, see [Native PostgreSQL](#native-postgresql))

Optional for local development - the placeholders in `server/.env.example` work:

- a Resend API key for signup confirmation emails - used only in production; elsewhere the server logs the confirmation link to the console instead
- GitHub OAuth credentials (create them at <https://github.com/settings/developers>) - needed in production, and locally only to try GitHub login
- Google OAuth credentials (create them at <https://console.cloud.google.com/apis/credentials>) - needed in production, and locally only to try Google login

## Installation

```bash
git clone https://github.com/goran1010/atlas-univerziteta.git
cd atlas-univerziteta
npm run install:all
cp server/.env.example server/.env
cp webapp/.env.example webapp/.env
```

Fill in the BetterAuth secret in `server/.env`. The database URLs already point at the development database (see [Development database](#development-database)), and the email and OAuth placeholders can stay as they are locally. Adjust the webapp server URL if needed.

## Environment variables

### Server (`server/.env.example`)

- `DATABASE_URL`: PostgreSQL connection string for development; the example points at the development database container
- `TEST_DATABASE_URL`: PostgreSQL connection for server tests (credentials/host only - the suite creates and drops its own databases, so the user needs `CREATEDB` rights, which the container's user has)
- `RESEND_API_KEY`: API key for confirmation emails, required in production only (elsewhere the confirmation link is logged to the console)
- `RESEND_FROM_EMAIL`: optional sender address for confirmation emails, defaults to `onboarding@resend.dev` (Resend's shared test domain)
- `WEBAPP_URL`: webapp origin allowed by credentialed CORS and by the origin check on state-changing `/users` requests
- `SERVER_URL`: public server base URL used in confirmation links
- `PORT`: server port, usually `3000`
- `BETTER_AUTH_SECRET`: BetterAuth secret (at least 32 characters, generate with `openssl rand -base64 32`)
- `NODE_ENV`: runtime mode, usually `development`
- `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET`: GitHub OAuth; must be set, but the placeholders work unless you try GitHub login locally
- `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET`: Google OAuth; must be set, but the placeholders work unless you try Google login locally

Local OAuth callback URLs to register with GitHub and Google: `http://localhost:3000/api/auth/callback/github` and `http://localhost:3000/api/auth/callback/google`.

### Webapp (`webapp/.env.example`)

- `VITE_API_URL`: API base URL used by the React app - `http://localhost:3000` locally, `https://api.atlasuniverziteta.com` on Netlify (see [DEPLOYMENT.md](./DEPLOYMENT.md))
- `VITE_PUBLIC_API_URL`: absolute API base URL shown on the `/api-docs` page for external consumers - falls back to `VITE_API_URL` when unset (fine for local development)
- `VITE_SITE_URL`: absolute site URL for canonical links and Open Graph meta tags - defaults to `https://atlasuniverziteta.com` when unset

## Database setup and running

```bash
npm run db:up      # start the development database
npm run db:setup   # apply migrations + generate Prisma client
npm run db:seed    # optional seed data
npm run dev:all    # server + webapp together
```

`npm run db:refold` rewrites the folded `search*` columns from the source
fields. App writes keep them in sync automatically; run it after editing
entities with manual SQL, or once after a change to the fold rules in
`server/src/search/fold.ts` or `fields.ts`. For production, see
[DEPLOYMENT.md](./DEPLOYMENT.md#refolding-search-columns).

Local defaults: server `http://localhost:3000`, webapp `http://localhost:5173`.

### Development database

`npm run db:up` starts PostgreSQL 18, the version production runs, in a container from `docker-compose.dev.yml`, and waits until it accepts connections. It listens on `localhost:5433`, reachable from this machine only, so a native PostgreSQL on the default port 5432 can keep running alongside it.

- `npm run db:down` stops it; the data stays in a Docker volume for the next `npm run db:up`
- `docker compose -f docker-compose.dev.yml down -v` stops it and deletes the data; run `npm run db:setup` and `npm run db:seed` after the next `npm run db:up`
- It does not start by itself after a reboot; run `npm run db:up` again

To open `psql` from the host, or inside the container without a local PostgreSQL client:

```bash
psql postgresql://atlas:atlas_dev@localhost:5433/atlas-univerziteta
docker compose -f docker-compose.dev.yml exec db psql -U atlas -d atlas-univerziteta
```

### Native PostgreSQL

To use a PostgreSQL installed on your machine instead, skip `npm run db:up` and point `DATABASE_URL` and `TEST_DATABASE_URL` in `server/.env` at it. The server tests need a user with `CREATEDB` rights.

## Testing

```bash
npm run test:all        # server + webapp + e2e
npm run test:server
npm run test:webapp
npm run test:coverage:all
```

Server tests are split into two vitest projects: `unit` (no database needed) and `integration` (real Postgres). From `server/`, `npm run test:unit` and `npm run test:integration` run them separately.

Integration tests require `TEST_DATABASE_URL` with a user that can `CREATEDB`. The database named in the URL is never used - the test setup creates a fresh template database per run (schema via migrations, no seed data) and a clone per test file, dropping them afterwards.

### E2E and accessibility tests

Playwright drives the real stack (server + webapp) in Chromium, and axe-core scans every public page for WCAG 2.1 A/AA violations:

```bash
npm run test:e2e
npm run test:e2e:ui
```

First run only: install the browser with `npm run install:browsers`.

The suite is self-contained - it boots both apps on dedicated ports (server `3100`, webapp `5273`) and resets + seeds its own `uniatlas_e2e` database (derived from `DATABASE_URL` in `server/.env`, or `E2E_DATABASE_URL` if set), so dev servers and dev data are never touched. On failure, screenshots and traces land in `e2e/test-results/` and a browsable report in `e2e/playwright-report/` (`npm run report` from `e2e/` opens it).

## Quality checks

```bash
npm run lint:all
npm run typecheck:all
npm run format:check:all
npm run spell
```
