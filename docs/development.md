# Development

## Setup

```bash
git clone https://github.com/Hum2a/orbis.git
cd orbis
npm install
cp apps/web/.env.local.example apps/web/.env.local
cp apps/worker/.dev.vars.example apps/worker/.dev.vars
```

Edit the copies. Leave `DATABASE_URL` unset until you have a database. Wrangler reads `apps/worker/.dev.vars` automatically and does not load it from git.

Postgres, when you want it:

```bash
psql "$DATABASE_URL" -f apps/worker/schema.sql
```

## Daily loop

```bash
npm run dev:worker   # http://localhost:8787
npm run dev          # http://localhost:3000
```

Useful checks:

```bash
npm run build
npm run typecheck --workspace=@orbis/shared
```

The worker answers plain HTTP with a one-line hint if you open `http://localhost:8787` in a browser. The globe needs the WebSocket upgrade, which the Next.js app performs.

## Conventions

- Domain types live in `@orbis/shared`. Apps import them; they do not redefine `TileState`, `Entity`, or the message schemas.
- The web app uses the `@/` alias for its own files (`apps/web`).
- Do not import from `apps/web` into the worker or the reverse. Share code through `packages/shared`.
- Incoming client messages go through `safeParse`. Intents that fail return `REJECTED` with a reason string.
- Database SQL uses Neon tagged templates. Do not build queries by concatenating strings.
- Default branch for pull requests is `master`.

Cursor rules under `.cursor/rules/` describe the same boundaries for agents (frontend, worker, Neon, schema, WebSocket, naming, TypeScript). They are local editor guidance, not runtime configuration.

## What not to commit

`.env.local`, `.dev.vars`, `.next/`, `.open-next/`, `.wrangler/`, and `node_modules/` are gitignored. Wrangler secrets for production are set with `wrangler secret put`, not checked in.
