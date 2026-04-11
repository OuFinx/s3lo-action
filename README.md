# s3lo-action

[![CI](https://github.com/OuFinx/s3lo-action/actions/workflows/ci.yml/badge.svg)](https://github.com/OuFinx/s3lo-action/actions/workflows/ci.yml)

GitHub Action for [s3lo](https://github.com/OuFinx/s3lo) — use AWS S3 as a container image registry in CI. Installs the `s3lo` CLI and makes it available to all subsequent steps.

## Usage

```yaml
- uses: OuFinx/s3lo-action@v1
```

This installs the latest `s3lo` release. Subsequent steps can run any `s3lo` command directly.

### Push an image to S3

```yaml
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-region: us-east-1
    role-to-assume: arn:aws:iam::123456789012:role/my-role

- uses: OuFinx/s3lo-action@v1

- name: Push image
  run: s3lo push myapp:${{ github.sha }} s3://my-bucket/myapp:${{ github.sha }}
```

### Pull an image from S3

```yaml
- uses: OuFinx/s3lo-action@v1

- name: Pull image
  run: s3lo pull s3://my-bucket/myapp:${{ github.sha }}
```

### Copy from a public registry to S3

```yaml
- uses: OuFinx/s3lo-action@v1

- name: Mirror alpine to S3
  run: s3lo copy alpine:latest s3://my-bucket/alpine:latest
```

### Copy between S3 buckets

```yaml
- uses: OuFinx/s3lo-action@v1

- name: Promote image to production bucket
  run: s3lo copy s3://staging-bucket/myapp:${{ github.sha }} s3://prod-bucket/myapp:${{ github.sha }}
```

### Pin to a specific version

```yaml
- uses: OuFinx/s3lo-action@v1
  with:
    version: v1.3.0
```

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `version` | s3lo version to install (e.g. `v1.3.0`) | `latest` |

## Authentication

s3lo uses the standard AWS credentials chain. Use [aws-actions/configure-aws-credentials](https://github.com/aws-actions/configure-aws-credentials) before this action to authenticate.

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
