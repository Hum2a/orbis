<p align="center">
  <img src="https://github.com/Hum2a/orbis/actions/workflows/ci.yml/badge.svg" alt="CI" />
  <img src="https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js" alt="Next.js" />
  <img src="https://img.shields.io/badge/Cloudflare-Workers%20%26%20DO-F38020?style=for-the-badge&logo=cloudflare" alt="Cloudflare" />
  <img src="https://img.shields.io/badge/Three.js-3D%20Globe-000000?style=for-the-badge&logo=three.js" alt="Three.js" />
  <img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" alt="License" />
</p>

<h1 align="center">Orbis</h1>
<p align="center"><strong>A living digital planet you share in realtime.</strong></p>
<p align="center">
  Plant trees, water the land, and place structures on a persistent 3D globe.<br />
  Every planet is a Cloudflare Durable Object. Postgres keeps the history.
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#scripts">Scripts</a> ·
  <a href="#project-structure">Project structure</a> ·
  <a href="#deployment">Deployment</a> ·
  <a href="#contributing">Contributing</a>
</p>

---

## Features

- **Shared globe.** Open `/planet/earth-001` from two browsers and both see the same world. Changes travel over WebSocket as snapshots and diffs.
- **Plant, water, build.** The client sends intents. The Durable Object checks them (rate limit, bounds, tile capacity) and applies them.
- **Trees that grow.** Tiles carry moisture, fertility, pollution, and biome. A small tick runs about every two seconds; trees advance when conditions allow.
- **3D and 2D.** React Three Fiber renders the globe. Leaflet renders a flat map of the same entities, with hover labels.
- **Many planets.** Each `planetId` maps to its own Durable Object. Creating one is an authenticated HTTP call.
- **Optional persistence.** Without `DATABASE_URL` the world lives in the Durable Object. With Neon (or another Postgres), events and snapshots are stored.
- **NASA EPIC card.** If `NASA_API_KEY` is set, the planet page shows the latest public Earth image from NASA. The key stays on the server.

The shared model knows five tree species (`oak`, `pine`, `birch`, `willow`, `maple`) and four structures (`house`, `well`, `tower`, `farm`). The current planet UI plants an oak and places a well; other kinds are accepted by the worker if a client sends them.

## Tech stack

| Layer | What it uses |
| --- | --- |
| Web | Next.js 16 (App Router), React 19, Tailwind CSS 4, Zustand, TanStack Query |
| Globe | Three.js, React Three Fiber, Drei, r3f-globe |
| Map | Leaflet, React Leaflet |
| Shared | TypeScript, Zod message schemas (`@orbis/shared`) |
| Worker | Cloudflare Workers, SQLite-backed Durable Objects, Wrangler |
| Database | Postgres through `@neondatabase/serverless` (Neon or Supabase) |

There is no hosted demo in this repository. Run it locally with the steps below.

## Getting started

### Prerequisites

- Node.js 20.19+ (CI uses 20) for the web build. Wrangler 4 needs Node.js 22.12+ to run or deploy the worker.
- npm 10+
- Optional: a [Neon](https://neon.tech) Postgres database and `psql`
- Optional: a [NASA API key](https://api.nasa.gov/) for the daily Earth image

### Install

```bash
git clone https://github.com/Hum2a/orbis.git
cd orbis
npm install
```

### Environment

Copy the examples and replace the placeholders. Do not commit `.env.local` or `.dev.vars`.

Web (`apps/web/.env.local`, from `apps/web/.env.local.example`):

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_WS_URL` | Worker origin. Local default: `http://localhost:8787` |
| `NASA_API_KEY` | Server-only key for `/api/nasa/epic`. Omit it and the card stays hidden. |

Worker (`apps/worker/.dev.vars`, from `apps/worker/.dev.vars.example`):

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Postgres connection string. Omit it for an in-memory planet. |
| `ADMIN_SECRET` | Bearer token for `POST /api/planets/:planetId`. |
| `DEFAULT_PLANET_ID` | Fallback id. Wrangler already sets `earth-001`. |

Apply the schema when you want persistence:

```bash
psql "$DATABASE_URL" -f apps/worker/schema.sql
```

### Run

Terminal 1, worker (http://localhost:8787):

```bash
npm run dev:worker
```

Terminal 2, web (http://localhost:3000):

```bash
npm run dev
```

Open the home page and choose **Enter Earth**, or go straight to http://localhost:3000/planet/earth-001. Pick Plant, Water, or Build, then click the globe or the map.

## Scripts

From the repository root:

| Command | What it does |
| --- | --- |
| `npm run dev` | Next.js dev server for `@orbis/web` |
| `npm run dev:worker` | `wrangler dev` for `@orbis/worker` |
| `npm run build` | Builds every workspace that defines `build` (the web app) |
| `npm run build:web` | `next build` in `apps/web` |

Workspace scripts you will use less often:

| Command | What it does |
| --- | --- |
| `npm run deploy --workspace=@orbis/worker` | `wrangler deploy` |
| `npm run db:init --workspace=@orbis/worker` | Prints how to apply `schema.sql` |
| `npm run typecheck --workspace=@orbis/shared` | Typechecks the shared package |
| `npm run pages:build --workspace=@orbis/web` | OpenNext build for Cloudflare |
| `npm run preview --workspace=@orbis/web` | OpenNext build, then local preview |
| `npm run deploy:web --workspace=@orbis/web` | OpenNext build and deploy |
| `npm run start --workspace=@orbis/web` | `next start` after a production build |

GitHub Actions runs `npm ci` and `npm run build` on pushes and pull requests to `master` and `main`.

## Project structure

```
orbis/
├── apps/
│   ├── web/                 # Next.js UI
│   │   ├── app/             # Home, /planet/[planetId], NASA route
│   │   ├── components/      # Globe.tsx, Map2D.tsx
│   │   └── lib/             # Zustand store, WebSocket hook, lat/lng
│   └── worker/              # Cloudflare Worker
│       ├── src/             # Router, PlanetDO, Neon helpers
│       ├── schema.sql       # planets, events, snapshots
│       └── wrangler.json
├── packages/shared/         # Tile, entity, and message types
├── docs/                    # Architecture, development, deployment
└── .github/                 # CI, templates, community health files
```

## How a click becomes world state

1. The page sends `INTENT_PLANT_TREE`, `INTENT_WATER_TILE`, or `INTENT_BUILD` on `/api/ws?planetId=...`.
2. `PlanetDO` validates the payload with Zod, enforces a short cooldown, and updates tiles and entities.
3. Clients already connected receive a `DIFF`. New connections receive `WELCOME` and a `SNAPSHOT`.
4. When `DATABASE_URL` is set, the object appends an event and periodically writes a snapshot.

Details, including the message table and the tick loop, are in [docs/architecture.md](docs/architecture.md). Local workflow notes are in [docs/development.md](docs/development.md).

## Deployment

There is no production URL checked into this repo. The worker deploys with Wrangler; the Next.js app can go to Cloudflare via OpenNext or to any host that runs Next.js.

```bash
cd apps/worker
npx wrangler login
npx wrangler secret put DATABASE_URL
npx wrangler secret put ADMIN_SECRET
npx wrangler deploy
```

Point `NEXT_PUBLIC_WS_URL` at the worker origin, then build the web app. See [docs/deployment.md](docs/deployment.md) for OpenNext, Vercel, and creating another planet:

```bash
curl -X POST "https://<your-worker>.workers.dev/api/planets/mars-001" \
  -H "Authorization: Bearer <ADMIN_SECRET>"
```

Visit `/planet/mars-001` after the web app is using that worker.

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](.github/CONTRIBUTING.md) and the [Code of Conduct](.github/CODE_OF_CONDUCT.md). Security reports go through [GitHub private advisories](https://github.com/Hum2a/orbis/security/advisories/new) — see [SECURITY.md](.github/SECURITY.md). Questions can also go to [SUPPORT.md](SUPPORT.md).

## Licence

[MIT](LICENSE). Copyright (c) 2025 Orbis.

## Contact

Humza Butt — [GitHub @Hum2a](https://github.com/Hum2a) · repository [Hum2a/orbis](https://github.com/Hum2a/orbis).
