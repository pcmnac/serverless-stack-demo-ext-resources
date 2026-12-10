# AGENTS.md

AWS CDK v2 app (plain ESM JavaScript) with the infrastructure of the extended Serverless Stack notes demo: DynamoDB notes table,
S3 uploads bucket, Cognito user and identity pools. `serverless-stack-demo-ext-api` imports its CloudFormation exports.

## Layout

- `bin/app.js`: CDK app entry point.
- `lib/`: `config.js` (stage, origins), one stack per file (`DynamoDBStack.js`, `S3Stack.js`, `CognitoStack.js`, `CognitoAuthRole.js`), `index.js`.
- `test/`: Vitest tests (config and assertions on synthesized templates).
- `.yarnrc.yml`, `yarn.lock`, `.yarn/`: Yarn 4 settings and lockfile.
- `.github/workflows/`: `ci.yml` (check, audit, dependency review) and `codeql.yml`.
- `docs/adr/`: decision records.

## Commands

- `corepack enable` then `yarn install --immutable`: install (Yarn 4, `yarn.lock`).
- `yarn check`: lint, format check, tests, `cdk synth`. Offline, no AWS credentials. This is what CI runs.
- `yarn lint`, `yarn format` (writes), `yarn format:check`, `yarn test`, `yarn synth`.
- `yarn diff` and `yarn deploy` need AWS credentials and touch real resources: never run them unless asked.

## Conventions

- Every dependency is an exact version (`defaultSemverRangePrefix: ''`). `.yarnrc.yml`: `enableScripts: false`,
  `npmMinimalAgeGate: 3d`, `nodeLinker: node-modules`, `enableTelemetry: false`.
- Node >= 22 (`engines`); `packageManager` pins Yarn. `resolutions` pins `tar`.
- Stack names and CloudFormation export names must not change: the API repo imports them.
- `prod` stage keeps safeguards (deletion protection, point-in-time recovery, versioning, `RETAIN`); other stages are disposable.
- GitHub Actions are pinned by commit SHA with a `# vX.Y.Z` comment.
- Dependabot commits use the `⬆️` prefix; `eslint` and `@eslint/js` are grouped.

## Do not

- Do not add `^`/`~` ranges, loosen `.yarnrc.yml`, or switch package manager (no npm/pnpm lockfiles).
- Do not commit secrets, `.env` files, `cdk.out/` or AWS account identifiers.
- Do not add AWS credentials or deploy steps to CI.
- Do not widen IAM permissions of the signed-in role or CORS origins to `*`.
- Do not push to `main`; open a PR.
