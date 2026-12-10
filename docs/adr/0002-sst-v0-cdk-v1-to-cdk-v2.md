# 0002. From SST v0 / CDK v1 to plain CDK v2

- Status: Accepted
- Date: 2026-12-09

## Context

The infrastructure was an SST v0.3 app on AWS CDK v1 (`@serverless-stack/*`), both end-of-life, with the SST build
output (`build/`) committed. The API repo imports this app's CloudFormation exports.

## Decision

- Plain AWS CDK v2 (`aws-cdk-lib`, `aws-cdk` CLI) in ESM JavaScript, with the same three stacks and the same stack and export names.
- Safer defaults: encryption, a private TLS-only bucket with CORS limited to `ALLOWED_ORIGINS`, a 12-character Cognito
  password policy, and a signed-in role limited to `Get/Put/DeleteObject` on its own `private/<identity id>/` prefix
  (it previously had `s3:*` plus Cognito and analytics actions on `*`).
- `prod` stage: DynamoDB deletion protection and point-in-time recovery, Cognito deletion protection, S3 versioning, `RETAIN`.
- Remove the committed `build/` folder.
- Tests: Vitest over `aws-cdk-lib/assertions` on the synthesized templates.

## Consequences

- Deploying over an existing SST/CDK v1 stack may replace resources; run `yarn diff` first.
- The authenticated role no longer has `cognito-sync`, `cognito-identity` or `mobileanalytics` permissions; the client does not use them.
- Anything that needs the exports must keep their names.
