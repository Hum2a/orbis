# Changelog

All notable changes to Orbis are documented here. The project is at version 0.1.0 in each workspace `package.json`. Dates follow the git history.

## [Unreleased]

- Documentation pass: README aligned with the code, guides under `docs/`, and the standard GitHub community files completed.

## [0.1.0] - 2026-02-23

First published snapshot of the monorepo.

- Next.js planet UI with a React Three Fiber globe, Leaflet map, Zustand state, and a reconnecting WebSocket client.
- Cloudflare Worker that routes each `planetId` to a SQLite-backed `PlanetDO`, with plant, water, and build intents plus a tick loop.
- Shared TypeScript types and Zod message schemas, and a Neon-oriented Postgres schema for planets, events, and snapshots.
- Example env files, OpenNext config for deploying the web app to Cloudflare, and GitHub Actions CI (`npm ci`, `npm run build`).
- MIT licence, Contributor Covenant, issue and pull request templates, and Dependabot for npm.
- Dependency updates merged the same day: Zod 4.3.6, React DOM 19.2.4, Drei 10.7.7, `@neondatabase/serverless` 1.0.2, and Three.js types.

[Unreleased]: https://github.com/Hum2a/orbis/compare/master...HEAD
[0.1.0]: https://github.com/Hum2a/orbis/commits/master
