# serverless-stack-demo-ext-resources

The infrastructure of the extended "notes" demo from the [Serverless Stack](https://sst.dev) (SST) tutorial, as an [AWS CDK](https://docs.aws.amazon.com/cdk/) app. It creates the AWS resources the other repos of the demo depend on:

| Stack (`<stage>-notes-ext-infra-<id>`) | Resources                                                                                                                                                                                                           |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dynamodb`                             | The notes table (on-demand, partition key `userId`, sort key `noteId`).                                                                                                                                             |
| `s3`                                   | The uploads bucket for note attachments (private, TLS only, CORS limited to the configured origins).                                                                                                                |
| `cognito`                              | Email sign-up user pool, a browser app client (no secret), an identity pool without unauthenticated access, and the IAM role signed-in users assume (only their own `private/<identity id>/` prefix in the bucket). |

How the four repos fit together:

1. **This repo** deploys the resources above and exports the table name/ARN and the authenticated role name as CloudFormation exports (`<stage>-notes-ext-infra-ExtTableName`, `...ExtTableArn`, `...ExtCognitoAuthRole`).
2. [`serverless-stack-demo-ext-api`](https://github.com/pcmnac/serverless-stack-demo-ext-api) imports those exports and deploys the Lambda/API Gateway services (notes CRUD, Stripe billing, an SNS notification job).
3. [`serverless-notes-api`](https://github.com/pcmnac/serverless-notes-api) is the earlier, single-service version of the notes API (with its own copy of the infrastructure).
4. [`serverless-notes-client`](https://github.com/pcmnac/serverless-notes-client) is the React app that signs users in with Cognito, calls the API and uploads attachments.

The original SST v0 tooling (`@serverless-stack/*`, AWS CDK v1) is gone: this is now plain AWS CDK v2. Stack names and export names are unchanged, so the API repo keeps working.

## Requirements

- Node.js 22 or newer.
- Yarn 4 through [Corepack](https://nodejs.org/api/corepack.html) (`corepack enable`; the version is pinned in `package.json`).
- To deploy only: an AWS account and credentials configured in your environment. Nothing in this repo needs them for `check`.

## Install

```bash
corepack enable
yarn install --immutable
```

## Usage

Settings come from the environment or CDK context (see [`.env.example`](./.env.example)): `STAGE` (default `dev`), `ALLOWED_ORIGINS` (default `http://localhost:5173`) and the region.

```bash
yarn synth                                     # build the CloudFormation templates into cdk.out/, no AWS access needed
yarn diff                                      # compare with what is deployed (needs credentials)
ALLOWED_ORIGINS=https://notes.example.com yarn deploy -c stage=prod   # deploy every stack (needs credentials)
```

After a deploy, the outputs `UserPoolId`, `UserPoolClientId`, `IdentityPoolId` and `AttachmentsBucketName` are what the client is configured with (`VITE_*` variables in `serverless-notes-client`).

The `prod` stage turns on safeguards: DynamoDB deletion protection and point-in-time recovery, Cognito user pool deletion protection, S3 versioning, and `RETAIN` for the table, bucket and user pool. Other stages are disposable (`DESTROY`, bucket emptied on delete).

## Scripts

| Script                      | What it does                                                               |
| --------------------------- | -------------------------------------------------------------------------- |
| `yarn test`                 | Vitest: configuration parsing and assertions on the synthesized templates. |
| `yarn lint`                 | ESLint (flat config).                                                      |
| `yarn format`               | Prettier, writing changes (`format:check` only checks).                    |
| `yarn synth`                | `cdk synth`: builds the templates, no AWS access.                          |
| `yarn check`                | Lint, format check, tests and synth (what CI runs).                        |
| `yarn diff` / `yarn deploy` | `cdk diff` / `cdk deploy --all`: need AWS credentials; never run by CI.    |

## Project layout

- `bin/app.js`: the CDK app entry point.
- `lib/`: `config.js` (stage and origins), one stack per file, `index.js` wires them.
- `test/`: Vitest tests over `aws-cdk-lib/assertions`.

## Supply-chain protections

- **No dependency install scripts.** `enableScripts: false` in `.yarnrc.yml`; nothing here needs one.
- **Exact versions, no ranges.** `defaultSemverRangePrefix: ''`; every dependency is exact and `yarn.lock` is committed. CI installs with `yarn install --immutable`.
- **3-day quarantine.** `npmMinimalAgeGate: 3d`: Yarn refuses versions published less than 3 days ago.
- **Engines enforced.** `"engines": {"node": ">=22.0.0"}`; `packageManager` pins Yarn.
- **GitHub Actions pinned by SHA** (`uses: owner/repo@<sha> # vX.Y.Z`), `contents: read` permissions, CodeQL and dependency review on pull requests. No deploy job and no AWS credentials in CI.
- **Dependabot** (`.github/dependabot.yml`) bumps everything weekly with a 3-day cooldown.
- `yarn npm audit --severity high` runs in CI. `resolutions` pins `tar` to a patched release (reached only through the macOS-only optional `fsevents` -> `node-gyp`).

## Documentation

[AGENTS.md](./AGENTS.md) (notes for coding agents), [docs/adr](./docs/adr/README.md) (decision records) and [CONTRIBUTING.md](./CONTRIBUTING.md).

## Security

See [SECURITY.md](./SECURITY.md).

## License

MIT, see [LICENSE](./LICENSE). The code derives from the [Serverless Stack](https://sst.dev) tutorial by Anomaly Innovations, whose copyright notice is kept; the modifications are by Paulo César Coutinho.
