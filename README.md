# s3lo-action

[![CI](https://github.com/OuFinx/s3lo-action/actions/workflows/ci.yml/badge.svg)](https://github.com/OuFinx/s3lo-action/actions/workflows/ci.yml)

**Use an S3 bucket as your container registry in CI.** One step installs the [s3lo](https://github.com/OuFinx/s3lo) CLI and, optionally, signs in to AWS without stored keys.

![Pushing two versions of an image: the second one uploads only the chunks that changed](https://raw.githubusercontent.com/OuFinx/s3lo/main/docs/assets/demo.gif)

## Usage

```yaml
- uses: OuFinx/s3lo-action@v1
  with:
    role-to-assume: arn:aws:iam::123456789012:role/my-role
    aws-region: us-east-1

- run: s3lo push myapp:${{ github.sha }} s3://my-bucket/myapp:${{ github.sha }}
```

- Installs the latest release, or the one you pin.
- Checks the download against the checksums published with the release.
- Linux and macOS runners, amd64 and arm64.

### Push an image to S3 (OIDC auth)

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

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
  uses: aws-actions/configure-aws-credentials@v6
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
    version: v3.1.0
```

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `version` | s3lo version to install (e.g. `v3.1.0`) | `latest` |
| `role-to-assume` | IAM role ARN to assume via OIDC | |
| `aws-region` | AWS region for the S3 bucket | |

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
| `ubuntu-24.04-arm` (arm64) | Yes |
| `macos-latest` (arm64) | Yes |
| `macos-15-intel` (amd64) | Yes |

## Releasing

1. Merge to `main` when CI is green. It installs s3lo on every supported runner and does a push and a pull.
2. Tag the version: `git tag vX.Y.Z && git push origin vX.Y.Z`.
3. Move the major tag that workflows use: `git tag -f v1 vX.Y.Z && git push origin v1 --force`.

To roll back, point `v1` at the previous version the same way. The action installs the latest s3lo by default, so a new s3lo release needs no release here.

## License

[MIT](LICENSE)
