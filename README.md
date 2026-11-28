README.md
# Serverless-Url-Shortener# Serverless URL Shortener

A serverless API on AWS that turns long URLs into short links, defined with Terraform and deployed through GitHub Actions.

> **Status:** 🚧 In progress. This README describes the planned design. See [Progress](#progress) for what is built.

## Architecture

```mermaid
flowchart LR
    Client([Client]) -->|HTTPS| API["API Gateway<br/>(HTTP API)"]
    API -->|"POST /links"| Create["Lambda<br/>create link"]
    API -->|"GET /{code}"| Redirect["Lambda<br/>redirect"]
    Create -->|PutItem| DB[("DynamoDB")]
    Redirect -->|GetItem| DB
    Create -.->|errors| Alarm["CloudWatch alarm"]
    Redirect -.->|errors| Alarm
    Alarm --> SNS["SNS"] --> Email([Email alert])
```

## Features (planned)

- Create a short link from a long URL
- Redirect short links to the original URL
- Expire links after 30 days
- Accept only `http` and `https` URLs
- Prevent short code collisions with conditional writes

## Tech Stack

| Purpose | Tool |
|---|---|
| API | Amazon API Gateway (HTTP API) |
| Compute | AWS Lambda (Python) |
| Database | Amazon DynamoDB (on-demand) |
| Access control | AWS IAM |
| Monitoring | Amazon CloudWatch and Amazon SNS |
| Infrastructure as code | Terraform |
| CI/CD | GitHub Actions with OIDC |

## API Design

| Method | Route | Auth | Success | Errors |
|---|---|---|---|---|
| `POST` | `/links` | IAM | `201` with short code | `400` invalid URL, `403` unauthorized |
| `GET` | `/{code}` | None | `302` redirect | `404` unknown or expired |

Example request body for `POST /links`:

```json
{ "url": "https://example.com/a/very/long/path" }
```

Example response:

```json
{ "code": "aB3xY9k" }
```

## Project Structure (planned)

```text
.
├── .github/workflows/deploy.yml
├── lambda/
│   ├── create_link.py
│   └── redirect.py
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- An AWS account with MFA enabled and a budget alert
- AWS CLI 2.32.0 or later
- Terraform 1.15.0 or later, with AWS provider 6.23.0 or later
- Git

### Deploy

These commands will work once the Terraform code has been added.

```bash
git clone https://github.com/YOUR-USERNAME/serverless-url-shortener.git
cd serverless-url-shortener/terraform
aws login
terraform init
terraform plan
terraform apply
```

## Design Decisions

| Decision | Reason |
|---|---|
| Serverless services | No servers to manage, and costs follow usage |
| DynamoDB on-demand | Simple key lookups with no capacity planning |
| One IAM role per Lambda | Each function gets only the permissions it needs |
| Check expiry in code | DynamoDB TTL does not delete items immediately |
| IAM auth on `POST` | Prevents anonymous users from creating links |
| OIDC for deployments | No long-lived AWS keys stored in GitHub |

## Progress

- [ ] 1. Secure the AWS account and set up tools
- [ ] 2. Create the DynamoDB table
- [ ] 3. Write the Lambda functions
- [ ] 4. Add IAM roles
- [ ] 5. Connect the HTTP API
- [ ] 6. Add monitoring and alerts
- [ ] 7. Set up CI/CD
- [ ] 8. Test, document, and clean up

## Testing

- [ ] `terraform apply` builds the stack from scratch
- [ ] A short link redirects to the original URL
- [ ] Unknown and expired links return `404`
- [ ] Unauthorized `POST` requests are rejected
- [ ] A forced Lambda error sends an email alert

## Challenges and Lessons Learned

_To be added during the build._

## Cleanup

Remove the deployed resources to avoid unexpected charges:

```bash
cd terraform
terraform destroy
```

The S3 bucket for Terraform state, if created separately, must also be deleted separately.
