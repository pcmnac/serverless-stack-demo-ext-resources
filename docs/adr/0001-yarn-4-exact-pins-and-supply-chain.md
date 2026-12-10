# 0001. Yarn 4, exact pins and supply-chain settings

- Status: Accepted
- Date: 2026-12-09

## Context

The repo used Yarn 1 with version ranges. Malicious npm releases are usually yanked within hours, and dependency
lifecycle scripts run arbitrary code on install.

## Decision

- Keep Yarn (the repo had `yarn.lock`), moved from Yarn 1 to Yarn 4 through Corepack; `packageManager` pins it.
  No conversion to npm or pnpm (owner decision).
- `.yarnrc.yml`: `enableScripts: false`, `defaultSemverRangePrefix: ''` (exact versions), `npmMinimalAgeGate: 3d`,
  `nodeLinker: node-modules` (no Plug'n'Play), `enableTelemetry: false`.
- Every dependency is an exact version; `yarn.lock` is committed and CI uses `yarn install --immutable`.
- `resolutions` pins `tar` to 8.1.3; it is reached only through the optional, macOS-only `fsevents` -> `node-gyp`.
- `engines.node` is `>=22.0.0`. Dependabot moves pins weekly with a 3-day cooldown; `eslint` and `@eslint/js` are grouped.

## Consequences

- Every version change is a reviewable diff.
- Contributors need Corepack (`corepack enable`).
- The `tar` resolution must be revisited when the dependency path changes.
