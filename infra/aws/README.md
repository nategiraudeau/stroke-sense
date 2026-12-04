# AWS deployment

API Gateway sends requests to Lambda. Cognito authenticates account requests.
S3 stores uploads and reports. DynamoDB stores job and quota records.
AWS Batch operates the CPU worker. EventBridge starts job reconciliation.

## Check the configuration on your computer

Use Terraform 1.10 as the minimum version. Start the Terraform checks from `infra/aws/`.

```sh
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

Build the Lambda ZIP from the repository root.

```sh
bash infra/aws/build_lambda.sh
```

On Windows, use `infra/aws/build_lambda.ps1`. See the
[AWS workflow](../../.github/workflows/strokesense-aws-dev-ci.yml) for tests.

## Prepare a deployment

**CAUTION:** Get approval from the AWS operator before you change the AWS configuration or apply a plan.
These operations can add costs.

1. Use a deployment role with access to the stack and the private state bucket.

2. Use an approved S3 state bucket with encryption, versioning, and “Block Public Access”.

3. Copy [the backend example](backend.s3.tf.example) to `backend.tf`.
   Use a bucket in a different stack.

4. Set the bucket name in `backend.tf`. Keep encryption and locking on.

5. Set `TF_VAR_alert_email` to the alert email address.

6. Check the VPC and subnets against [the variables example](terraform.tfvars.example).

7. Set the full CORS origins. Set the full Cognito callback and logout URLs.

8. Examine a saved plan against the correct S3 state before you apply it.

Keep the Google OAuth client secret in a private secret store. Terraform state
and plan files can contain secrets. Keep these files out of GitHub.
Use `terraform init -reconfigure` for a new backend.
If local state contains the stack, examine the migration before you use
`terraform init -migrate-state`. Use `terraform plan -out` to save the plan
for review.

## Connect the website

Set the Google OAuth redirect to the value of
`terraform output google_oauth_redirect_uri`. Keep the secret in Cognito.
Set the Cognito callback to the full website URL that ends in `/demos/`.

| Terraform output | Website variable |
| --- | --- |
| `api_base_url` | `STROKESENSE_AWS_API_URL` |
| `cognito_domain` | `STROKESENSE_COGNITO_DOMAIN` |
| `cognito_user_pool_client_id` | `STROKESENSE_COGNITO_CLIENT_ID` |

Before you enable CPU analysis on the [website](../../website-aws-dev/README.md),
check the worker, quotas, refunds, and cost alerts. Upload a test video. Then open its report. Check guest demo access without a Google account.

## Worker limits

Free jobs use 2 vCPUs and 4 GiB of memory. The private Premium CPU preview
uses 4 vCPUs and 8 GiB. Keep `enable_paid_cpu_analysis=false` and `enable_gpu=false`.
For the private preview, use Cognito `sub` values in `premium_cpu_preview_subs`.

The CPU worker image contains the analysis files for the full public sample.
The worker checks the files before it uses them. Guest jobs use guest IDs and quotas. Private videos use the full analysis pipeline.
See the [worker build](../../strokesense/Dockerfile.aws-cpu) for the commands and runtime settings.

## API routes

Send a Cognito bearer token for account routes. The handler makes sure that the account is the owner. Guest job routes use a different token.

| Function | Routes |
| --- | --- |
| Public health | `GET /health` |
| Public sample | `GET /public/sample`, `POST /public/sample` |
| Account | `GET /account` |
| Multipart upload | `POST /uploads/start`, `POST /uploads/part`, `POST /uploads/complete`, `POST /uploads/abort` |
| Jobs | `POST /analysis/jobs`, `GET /analysis/jobs`, `GET /analysis/jobs/{id}`, `POST /analysis/jobs/{id}/delete` |
| Reports | `GET /reports/{id}`, `GET /reports/{id}/artifacts` |
| Website ratings | `GET /feedback`, `POST /feedback` |
| Admin review | `POST /analysis/jobs/{id}/review`, `GET /admin/jobs`, `GET /admin/videos/{id}` |

Use each multipart URL in full. Save the `ETag` for each part.
Send the part numbers and the related ETags when you complete the upload.
Report and video URLs have a time limit. The owner must give consent for admin review.
See the [API handler](../../strokesense/aws_app/handler.py) and
[browser client](../../website-aws-dev/assets/aws-client.js) for the request format.
