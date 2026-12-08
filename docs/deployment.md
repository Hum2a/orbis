# Deployment

Orbis has two deployable pieces: the Worker (`orbis-worker`) and the Next.js app. This repository does not pin a production hostname. Substitute the origin Wrangler prints, and set `NEXT_PUBLIC_WS_URL` to that origin (no trailing path) before building the web app.

## Worker

From `apps/worker` (or via the workspace script):

```bash
npx wrangler login
npx wrangler secret put DATABASE_URL
npx wrangler secret put ADMIN_SECRET
npx wrangler deploy
```

`DEFAULT_PLANET_ID` is a non-secret var in `wrangler.json` (`earth-001`). Durable Object migrations already declare `PlanetDO` as a SQLite-backed class (`new_sqlite_classes`, tag `v1`). Do not rename that migration tag after the first production deploy; add a new tag if the class set changes.

`DATABASE_URL` is optional. Without it the worker still runs; restarts can drop world history that was never snapshotted to Postgres.

## Web on Cloudflare (OpenNext)

`apps/web` depends on `@opennextjs/cloudflare` and ships `open-next.config.ts`.

```bash
# NEXT_PUBLIC_WS_URL must be the deployed worker origin
npm run deploy:web --workspace=@orbis/web
```

`preview` builds and serves the OpenNext output locally. `pages:build` only builds.

## Web on a Node host

```bash
npm run build:web
npm run start --workspace=@orbis/web
```

Set `NEXT_PUBLIC_WS_URL` and, if you want the Earth card, `NASA_API_KEY` in the host environment. Bind the process to the host’s `PORT`.

A static `output: 'export'` build is not configured. The NASA route and the default Next server are part of the app, so use a Node host or OpenNext rather than a purely static export.

## Another planet

```bash
curl -X POST "https://<your-worker>.workers.dev/api/planets/mars-001" \
  -H "Authorization: Bearer <ADMIN_SECRET>"
```

Then open `/planet/mars-001`. If `ADMIN_SECRET` is unset, the route does not check a bearer token — set the secret before exposing the worker.

## Schema

Run `apps/worker/schema.sql` once against the production database before relying on events and snapshots. There is no migration runner in the repo; the script is idempotent (`CREATE TABLE IF NOT EXISTS`).
