# repo-infra-db

Terraform that creates the PostgreSQL database for an auto repair shop REST API: one Amazon RDS instance and a Secrets Manager secret that holds its connection URL.

[![CI](https://github.com/JairNunes/repo-infra-db/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/JairNunes/repo-infra-db/actions/workflows/ci-cd.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
![Terraform](https://img.shields.io/badge/Terraform-%3E%3D_1.5-844FBA?style=flat-square&logo=terraform&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16.3-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Amazon RDS](https://img.shields.io/badge/Amazon-RDS-527FFF?style=flat-square)
![AWS Secrets Manager](https://img.shields.io/badge/AWS-Secrets_Manager-DD344C?style=flat-square)

## What this project shows

- **The whole database stack in one small root module.** The instance, subnet group, security group, parameter group and secret are all declared in [`main.tf`](main.tf).
- **Encrypted storage that grows on its own, with automated backups.** `storage_encrypted = true`, gp3 storage that scales from 20 GB to 50 GB, 7-day backup retention and fixed backup and maintenance windows ([`main.tf`](main.tf)).
- **Query logging configured as code.** A `postgres16` parameter group sets `log_statement = all` and logs statements slower than 1000 ms; PostgreSQL logs are exported to CloudWatch ([`main.tf`](main.tf)).
- **The password never enters the repository.** `db_password` is a `sensitive` variable with no default ([`variables.tf`](variables.tf)), it is commented out in [`terraform.tfvars.example`](terraform.tfvars.example), and the `database_url` output masks it ([`outputs.tf`](outputs.tf)).
- **Remote, locked state and a manual-only pipeline.** State lives in S3 with a DynamoDB lock ([`backend.tf`](backend.tf)). CI validates every push and changes AWS only when started by hand ([`ci-cd.yml`](.github/workflows/ci-cd.yml)).

## Architecture

```mermaid
flowchart LR
    api["NestJS API on EKS<br/>repo-app and repo-infra-k8s"]
    fn["Auth Lambda<br/>repo-lambda-auth"]
    tf["Terraform"]
    state[("S3 state bucket<br/>DynamoDB lock table")]

    subgraph created["Created by this repository"]
        sg["Security group<br/>inbound TCP 5432"]
        db[("RDS PostgreSQL 16.3<br/>single AZ, encrypted storage")]
        secret["Secrets Manager secret<br/>connection URL as JSON"]
    end

    api -->|"Prisma"| sg
    fn -->|"pg driver"| sg
    sg --> db
    tf -->|"writes endpoint and credentials"| secret
    tf -->|"reads and locks state"| state
```

| Resource | What gets created |
|---|---|
| `aws_db_instance` | PostgreSQL 16.3, class `db.t3.micro` (default), 20 GB gp3 with autoscaling to 50 GB, encrypted at rest, single AZ, backups kept 7 days, PostgreSQL logs exported to CloudWatch |
| `aws_db_parameter_group` | Family `postgres16`, `log_statement = all`, `log_min_duration_statement = 1000` |
| `aws_security_group` | Inbound TCP 5432 from the default VPC CIDR and from `allowed_cidrs` (default `0.0.0.0/0`); all outbound |
| `aws_db_subnet_group` | Every subnet of the account's default VPC |
| `aws_secretsmanager_secret` | `<db_identifier>/connection-url`, a JSON document with `DATABASE_URL`, host, port, database, username and password |

Values marked "default" come from [`variables.tf`](variables.tf); the rest are fixed in [`main.tf`](main.tf).

- The instance runs in the default VPC and is reachable on port 5432.
- Two clients use it: the NestJS API (through Prisma) and the auth Lambda (through `pg`). Both receive the connection URL as a deploy parameter.
- This repository creates an empty database (default name `oficina`). The tables come from the Prisma migrations in [repo-app](https://github.com/JairNunes/repo-app/blob/main/prisma/schema.prisma), which run when the API container starts.

## Tech stack

- Terraform `>= 1.5.0` (CI pins 1.7.5), AWS provider `~> 5.40`
- Amazon RDS for PostgreSQL 16.3, AWS Secrets Manager
- S3 and DynamoDB for remote state
- GitHub Actions

## Run it locally

> **This creates billable AWS resources.** Run `terraform destroy` when you are done.

You need Terraform, the AWS CLI and AWS credentials. The S3 bucket and DynamoDB table named in [`backend.tf`](backend.tf) must exist before `terraform init`. S3 bucket names are global, so if the name is taken, pick another one and change `bucket` in `backend.tf`.

```bash
# One-time: state bucket and lock table (names must match backend.tf)
aws s3api create-bucket --bucket oficina-mecanica-tfstate --region us-east-1
aws dynamodb create-table --table-name oficina-mecanica-tflock \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST --region us-east-1

export TF_VAR_db_password='<choose-a-password>'   # the only required variable
terraform init
terraform plan
terraform apply
terraform output db_endpoint
terraform destroy
```

Pass the password only through `TF_VAR_db_password`. A `terraform.tfvars` file is not git-ignored in this repository. Engine and provider versions are the ones that were current when the project was built; check them against what AWS supports today before applying.

### Inputs

| Name | Description | Default |
|---|---|---|
| `aws_region` | AWS region | `us-east-1` |
| `environment` | Environment name, used in tags | `prod` |
| `db_identifier` | RDS instance identifier, also the prefix of the other resource names | `oficina-mecanica-db` |
| `db_name` | Initial database name | `oficina` |
| `db_username` | RDS admin username | set in `variables.tf` |
| `db_password` | RDS admin password (sensitive) | none, required |
| `instance_class` | RDS instance class | `db.t3.micro` |
| `publicly_accessible` | Whether RDS is reachable from the internet | `true` |
| `allowed_cidrs` | Extra CIDRs allowed to connect | `["0.0.0.0/0"]` |

### Outputs

| Name | Description |
|---|---|
| `db_endpoint` | Host and port of the instance |
| `db_address` | Host only |
| `db_port` | Port |
| `db_name` | Database name |
| `db_security_group_id` | ID of the security group attached to the instance |
| `db_subnet_group_name` | Name of the DB subnet group |
| `db_secret_arn` | ARN of the Secrets Manager secret |
| `database_url` | Connection URL with the password masked |

## Tests

There are no automated infrastructure tests. The static checks that CI runs also work locally and do not touch AWS: `terraform fmt -check -recursive`, then `terraform init -backend=false` and `terraform validate`.

## Project structure

```
.
├── main.tf                     # provider, security group, parameter group, RDS instance, secret
├── variables.tf                # inputs and their defaults
├── outputs.tf                  # endpoint, security group ID, secret ARN, masked URL
├── backend.tf                  # S3 state with DynamoDB lock
├── terraform.tfvars.example    # sample values, no secrets
└── .github/workflows/ci-cd.yml # validate on push, manual plan, apply and destroy
```

## Design decisions and trade-offs

- **Public endpoint, open by default.** The instance sits in the default VPC, and `publicly_accessible = true` and `allowed_cidrs = ["0.0.0.0/0"]` are the defaults in [`variables.tf`](variables.tf). The auth Lambda runs outside a VPC and the EKS cluster has its own VPC with no peering, so both clients come in through the public endpoint. The cost is a database port exposed to the internet with the admin password as the only barrier. Real use needs private subnets, a narrow `allowed_cidrs` and clients in the same or a peered VPC.
- **Built to be torn down.** `deletion_protection = false`, `skip_final_snapshot = true` and `recovery_window_in_days = 0` on the secret let `terraform destroy` finish in one pass and let the next `apply` reuse the same names. The cost: a destroy deletes the data without a final snapshot, and the secret cannot be restored.
- **Single AZ on a small instance.** `multi_az = false` and `db.t3.micro` by default. There is no standby and no automatic failover.
- **Password as a Terraform variable.** `db_password` comes from `TF_VAR_db_password` (a repository secret in CI). It ends up in the Terraform state (S3 object with `encrypt = true`) and in the secret's JSON. There is no rotation, and the URL is built by string interpolation without URL-encoding, so the password must avoid characters that are reserved in URLs.
- **The secret is written but not read yet.** No sibling repository fetches it at runtime. `repo-lambda-auth` and `repo-infra-k8s` receive the URL as a deploy parameter, so the same value is kept in more than one place.
- **Verbose logging and immediate changes.** `log_statement = all` sends every statement to CloudWatch, which helps debugging but grows with traffic and can capture sensitive values. `apply_immediately = true` applies modifications at once instead of waiting for the maintenance window.

## CI/CD

- **On push and pull request:** [`ci-cd.yml`](.github/workflows/ci-cd.yml) runs `terraform fmt -check` and `terraform validate` (after `terraform init -backend=false`). This job does not touch AWS and needs no credentials.
- **Manual only:** `plan`, `apply` and `destroy` run when the workflow is started by hand (`workflow_dispatch`, input `action` = `plan`, `apply` or `destroy`). They need the repository secrets `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `DB_PASSWORD`.
- Nothing is applied automatically on push, because the AWS environment is not kept running.

## Related repositories

- [repo-app](https://github.com/JairNunes/repo-app): NestJS REST API for the auto repair shop, deployed to EKS
- [repo-lambda-auth](https://github.com/JairNunes/repo-lambda-auth): Lambda functions for customer authentication by national ID (CPF) and notifications
- [repo-infra-k8s](https://github.com/JairNunes/repo-infra-k8s): Terraform for the VPC, EKS cluster, ECR and Kubernetes resources
- [repo-infra-db](https://github.com/JairNunes/repo-infra-db): Terraform for the RDS PostgreSQL instance and its connection secret (this repository)

Deploy order: `repo-infra-db`, `repo-lambda-auth`, `repo-infra-k8s`, then `repo-app`.

## Context

Started as a capstone project for a postgraduate program in software architecture (FIAP, 2026). I keep it public as a sample of how I design and build.

## License

MIT. See [LICENSE](LICENSE).
