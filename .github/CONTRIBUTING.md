# Contributing to Orbis

Thanks for helping improve the planet. By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Bugs and ideas

- Search [open issues](https://github.com/Hum2a/orbis/issues) before opening another.
- Use the [bug report](ISSUE_TEMPLATE/bug_report.md) or [feature request](ISSUE_TEMPLATE/feature_request.md) template.
- For a vulnerability, follow [SECURITY.md](SECURITY.md). Do not include exploit detail in a public issue.

## Pull requests

1. Branch from `master`.
2. Keep the change focused. Documentation-only work does not need a drive-by refactor.
3. Run `npm run build` when you touch TypeScript, and `npm run dev` plus `npm run dev:worker` when the behaviour is visible in the app.
4. Describe what changed and why. Link issues with `Fixes #123` when the pull request closes them.

The default branch is `master`. CI builds the web workspace on pull requests.

## Local setup

See [docs/development.md](../docs/development.md). Short version:

```bash
npm install
npm run dev:worker   # terminal 1
npm run dev          # terminal 2
```

## Code style

- TypeScript, with shared domain types in `@orbis/shared` only.
- Match the file you are editing: two-space indent, named exports where the neighbours use them.
- Validate client WebSocket payloads with the existing Zod schemas.
- SQL goes through the Neon tagged-template helper. Do not concatenate SQL strings.
- Do not commit `.env.local`, `.dev.vars`, or lockfile-unrelated build output.

## Questions

Open a [discussion](https://github.com/Hum2a/orbis/discussions) or an issue. Maintainer: [Humza Butt (@Hum2a)](https://github.com/Hum2a).
