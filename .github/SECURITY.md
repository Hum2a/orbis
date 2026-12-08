# Security policy

## Supported versions

| Version | Supported |
| --- | --- |
| 0.1.x (current `master`) | Yes |

Only the default branch is maintained. There are no older release tags yet.

## Reporting a vulnerability

Please report privately:

1. Open a [GitHub security advisory](https://github.com/Hum2a/orbis/security/advisories/new) for [Hum2a/orbis](https://github.com/Hum2a/orbis).
2. Describe the impact, the component (web app, worker, schema, or dependency), and how to reproduce it.
3. Do not open a public issue, and do not include live `DATABASE_URL`, `ADMIN_SECRET`, or `NASA_API_KEY` values.

Humza Butt (@Hum2a) will acknowledge the report and follow up on the advisory. Please give a reasonable window before any public write-up.

## What to include

- Planet id and whether Postgres was configured (yes or no, never the connection string).
- Worker and browser versions if the bug is in the WebSocket path.
- Whether `ADMIN_SECRET` was set. The create-planet route skips the bearer check when that secret is empty, which is worth knowing but is not itself a hidden vulnerability.

## Out of scope

- Missing production deployment (this repo does not ship a live URL).
- Self-hosted instances with secrets committed by the operator.
- Rate-limit bypass that only affects a local `wrangler dev` session you control.
