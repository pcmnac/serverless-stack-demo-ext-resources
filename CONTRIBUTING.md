# Contributing

## Setup

Requires Node.js >= 22 and Yarn 4 through Corepack (version pinned in `package.json`):

```sh
corepack enable
yarn install --immutable
```

No AWS account is needed for the checks.

## Check before a PR

```sh
yarn check
```

Runs ESLint, Prettier (check only), Vitest and `cdk synth`, all offline. CI runs the same plus `yarn npm audit --severity high`.
Use `yarn format` to fix formatting. Do not run `yarn deploy` as part of a contribution.

## Flow

1. Branch from an up-to-date `main`.
2. Make the change, with tests in `test/` when behavior changes.
3. Open a pull request to `main`. Do not push to `main` directly.

## Commits

Short, imperative messages; the history uses prefixes such as `feat:`, `chore:`, `docs:`, `ci:`. Dependabot uses `⬆️`.

## Dependencies

- Exact versions only: no `^`, `~` or `*`. `.yarnrc.yml` sets `defaultSemverRangePrefix: ''`.
- Install scripts are disabled (`enableScripts: false`).
- Keep `yarn.lock` in sync and keep Yarn as the package manager.
- GitHub Actions stay pinned by SHA.
- Never commit secrets, `.env` files, or real AWS identifiers.

## Security

Report vulnerabilities privately as described in [SECURITY.md](./SECURITY.md), not in public issues.
