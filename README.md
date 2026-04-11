# s3lo-action

[![CI](https://github.com/OuFinx/s3lo-action/actions/workflows/ci.yml/badge.svg)](https://github.com/OuFinx/s3lo-action/actions/workflows/ci.yml)

GitHub Action for [s3lo](https://github.com/OuFinx/s3lo) — use AWS S3 as a container image registry in CI. Installs the `s3lo` CLI and makes it available to all subsequent steps.

## Usage

```yaml
- uses: OuFinx/s3lo-action@v1
  with:
    role-to-assume: arn:aws:iam::123456789012:role/my-role
    aws-region: us-east-1
```

This installs the latest `s3lo` release, configures AWS credentials via OIDC, and makes `s3lo` available to all subsequent steps.

### Push an image to S3 (OIDC auth)

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: OuFinx/s3lo-action@v1
        with:
          role-to-assume: arn:aws:iam::123456789012:role/my-role
          aws-region: us-east-1

      - name: Build and push
        run: |
          docker build -t myapp:${{ github.sha }} .
          s3lo push myapp:${{ github.sha }} s3://my-bucket/myapp:${{ github.sha }}
```

### Pull an image from S3

```yaml
- uses: OuFinx/s3lo-action@v1
  with:
    role-to-assume: arn:aws:iam::123456789012:role/my-role
    aws-region: us-east-1

- name: Pull image
  run: s3lo pull s3://my-bucket/myapp:${{ github.sha }}
```

### Copy from a public registry to S3

```yaml
- uses: OuFinx/s3lo-action@v1
  with:
    role-to-assume: arn:aws:iam::123456789012:role/my-role
    aws-region: us-east-1

- name: Mirror alpine to S3
  run: s3lo copy alpine:latest s3://my-bucket/alpine:latest
```

### Copy between S3 buckets

```yaml
- uses: OuFinx/s3lo-action@v1
  with:
    role-to-assume: arn:aws:iam::123456789012:role/my-role
    aws-region: us-east-1

- name: Promote to production
  run: s3lo copy s3://staging-bucket/myapp:${{ github.sha }} s3://prod-bucket/myapp:${{ github.sha }}
```

### Bring your own credentials

If you prefer to configure AWS credentials separately (e.g. using static keys or a custom auth step):

```yaml
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-region: us-east-1
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

- uses: OuFinx/s3lo-action@v1

- run: s3lo push myapp:${{ github.sha }} s3://my-bucket/myapp:${{ github.sha }}
```

### Pin to a specific version

```yaml
- uses: OuFinx/s3lo-action@v1
  with:
    role-to-assume: arn:aws:iam::123456789012:role/my-role
    aws-region: us-east-1
    version: v1.3.0
```

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `version` | s3lo version to install (e.g. `v1.3.0`) | `latest` |
| `role-to-assume` | IAM role ARN to assume via OIDC | — |
| `aws-region` | AWS region for the S3 bucket | — |

## Authentication

When `role-to-assume` is set, the action authenticates via **OIDC** (no long-lived credentials needed). Your workflow must have `id-token: write` permission:

```yaml
permissions:
  id-token: write
  contents: read
```

If `role-to-assume` is omitted, the action skips AWS auth and uses whatever credentials are already in the environment (instance profile, `AWS_*` env vars, etc.).

### Minimum IAM policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:HeadObject",
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": [
        "arn:aws:s3:::YOUR-BUCKET",
        "arn:aws:s3:::YOUR-BUCKET/*"
      ]
    }
  ]
}
```

For pull-only workflows, remove `s3:PutObject`.

## Supported platforms

| Runner | Supported |
|--------|-----------|
| `ubuntu-latest` (amd64) | Yes |
| `ubuntu-latest` (arm64) | Yes |
| `macos-latest` (arm64) | Yes |
| `macos-13` (amd64) | Yes |

## License

[MIT](LICENSE)
