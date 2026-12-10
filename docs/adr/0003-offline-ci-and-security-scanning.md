# 0003. Offline CI and security scanning

- Status: Accepted
- Date: 2026-12-09

## Context

This repo creates AWS resources, but a public repo should not hold cloud credentials, and checks should be reproducible by anyone.

## Decision

- `ci.yml` runs on push to `main` and on pull requests: Node 24, `corepack enable`, `yarn install --immutable`,
  `yarn check` (lint, format check, tests, `cdk synth`), `yarn npm audit --severity high`. A `dependency-review` job runs on pull requests.
- No deploy job and no AWS credentials in CI; `yarn diff` and `yarn deploy` are manual.
- `codeql.yml`: CodeQL on push to `main`, pull requests and weekly.
- Every GitHub Action is pinned by commit SHA with a `# vX.Y.Z` comment, with `contents: read` permissions.

## Consequences

- CI proves that the stacks synthesize and match the template assertions, not that a deploy works.
- Action upgrades arrive as Dependabot PRs.
