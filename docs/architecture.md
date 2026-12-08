# Architecture

Orbis is an npm workspace with three packages: `@orbis/web`, `@orbis/worker`, and `@orbis/shared`.

```
┌─────────────────┐     WebSocket      ┌──────────────────────┐
│   Next.js App   │ ◄────────────────► │  Cloudflare Worker   │
│  (Three.js +    │                    │  + Durable Objects   │
│   Leaflet)      │                    │  (PlanetDO per id)   │
└────────┬────────┘                    └──────────┬───────────┘
         │                                        │
         │                                        │ events, snapshots
         │                                        ▼
         │                               ┌────────────────────┐
         │                               │  Postgres (Neon)   │
         │                               └────────────────────┘
         │
         └── UI, NASA EPIC route
```

The worker does not assume a single planet. `idFromName(planetId)` picks the Durable Object. Missing `DATABASE_URL` is safe: database calls no-op and the object keeps state in memory (and in its own SQLite storage for the class).

## Routes

| Surface | Path |
| --- | --- |
| Home | `/` — short intro and a link to Earth |
| Planet | `/planet/[planetId]` — globe or map, action buttons, connection status |
| NASA image | `GET /api/nasa/epic` — server route, needs `NASA_API_KEY` |
| WebSocket | `GET /api/ws?planetId=` or `/ws` with an `Upgrade: websocket` header |
| Planet meta | `GET /api/planets/:planetId` |
| Snapshot | `GET /api/planets/:planetId/snapshot` or `.../snapshot/latest` |
| Create | `POST /api/planets/:planetId` with `Authorization: Bearer <ADMIN_SECRET>` when the secret is set |

## WebSocket messages

Defined in `packages/shared` and checked with Zod.

**Server → client**

| Type | Role |
| --- | --- |
| `WELCOME` | `planetId`, server time, tick interval, session id |
| `SNAPSHOT` | Full tile and entity maps plus `snapshotVersion` |
| `DIFF` | `tilesChanged`, `entitiesUpsert`, `entitiesRemove` |
| `REJECTED` | Intent failed (`requestId`, reason such as `rate_limited`) |

**Client → server**

| Type | Payload |
| --- | --- |
| `INTENT_PLANT_TREE` | `requestId`, `planetId`, `lat`, `lng`, `species` |
| `INTENT_WATER_TILE` | `requestId`, `planetId`, `tileId`, `amount` |
| `INTENT_BUILD` | `requestId`, `planetId`, `lat`, `lng`, `kind` |
| `PING` | Client timestamp |

The object rejects unknown species, out-of-range coordinates, a full tile (10 entities), and actions inside the cooldown (about two seconds per session).

## Simulation

`PlanetDO` schedules an alarm about every 2 seconds (`SMALL_TICK_MS`). On that tick it updates tile moisture and tree growth. A larger step runs when the clock crosses a ~60 second boundary. Diffs are broadcast only when a value actually moves past a small threshold.

Tiles are 5° cells (`tileId` is `latIndex:lngIndex`). Biomes are `ocean`, `desert`, `grassland`, `forest`, `tundra`, and `wetland`.

## Persistence

`apps/worker/schema.sql` creates:

- `planets` — id, name, seed
- `planet_events` — append-only log (`planet_id`, session, action, JSON payload)
- `planet_snapshots` — versioned JSON snapshots (`storage_kind` inline, with a column reserved for an object-storage key)

Helpers in `apps/worker/src/db.ts` use the Neon serverless driver and tagged templates only.

## Web client

- `lib/use-planet-ws.ts` connects, reconnects with backoff, and applies `SNAPSHOT` / `DIFF`.
- `lib/planet-store.ts` (Zustand) holds tiles, entities, connection, and the selected action.
- `components/Globe.tsx` raycasts clicks to latitude and longitude and draws trees and structures.
- `components/Map2D.tsx` is loaded without SSR and shows the same entities on Leaflet.

`NEXT_PUBLIC_WS_URL` defaults to `http://localhost:8787` when unset.
