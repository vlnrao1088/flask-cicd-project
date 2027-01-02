# Flask CI/CD Pipeline | GitHub Actions + AWS

A practical CI/CD project that tests a Python Flask application, builds and publishes a Docker image to Amazon ECR, deploys the image to an Amazon EC2 instance using AWS Systems Manager (SSM), verifies the application health endpoint, and sends success/failure notifications through Amazon SNS.

**Repository:** https://github.com/vlnrao1088/flask-cicd-project  
**Branch:** `main`  
**AWS Region:** `us-east-1`

## Architecture

```text
Git push to main
      |
      v
GitHub Actions
      |-- Checkout and install requirements
      |-- Run pytest (stops deployment on failure)
      |-- Assume AWS IAM role using GitHub OIDC
      |-- Build Docker image tagged with Git commit SHA
      |-- Push image to Amazon ECR
      |-- Send SSM command to EC2
      |       |-- Pull image and replace container
      |       `-- Check http://127.0.0.1:5000/health
      `-- Separate notification job -> Amazon SNS -> Email
```

## Technology stack

- Python and Flask: web API
- pytest: automated tests
- Docker: application packaging
- GitHub Actions: CI/CD workflow in `.github/workflows/cicd.yml`
- AWS IAM OIDC: short-lived GitHub Actions authentication
- Amazon ECR: Docker image registry
- Amazon EC2: container host
- AWS Systems Manager (SSM): remote deployment commands
- Amazon SNS: pipeline result emails

## Project structure

```text
flask-cicd-project/
  app.py
  test_app.py
  requirements.txt
  Dockerfile
  .github/workflows/cicd.yml
  README.md
```

## Local setup and testing

From Windows PowerShell in the repository directory:

```powershell
python -m pip install -r requirements.txt
python -m pytest -v
python app.py
```

In another terminal, check the application:

```powershell
curl.exe -i http://localhost:5000/health
```

Expected healthy response:

```json
{"status":"healthy"}
```

## Docker build and local test

```powershell
docker build -t flask-cicd:local .
docker run --rm -p 5000:5000 --name flask-local flask-cicd:local
```

Then test `http://localhost:5000/health`. Stop the foreground container with Ctrl+C.

## AWS configuration (overview)

1. Create the ECR repository `flask-cicd` in `us-east-1`.
2. Prepare an EC2 instance with Docker, AWS CLI, and a working SSM agent; grant its instance role permission to pull the ECR image.
3. Configure a GitHub OIDC provider and an IAM role trusted only by the intended repository and branch. Store its ARN as the GitHub Actions secret `AWS_ROLE_ARN`.
4. Grant the GitHub Actions role permissions for ECR publishing, SSM command execution/status retrieval, and `sns:Publish` on the notifications topic. Use least privilege.
5. Create the SNS topic `flask-cicd-notifications` and confirm its email subscription.

**Project identifiers:**

- ECR image registry: `733360597550.dkr.ecr.us-east-1.amazonaws.com/flask-cicd`
- EC2 instance: `i-0565762eff4f91f9b`
- Container: `flask-container`
- SNS topic: `arn:aws:sns:us-east-1:733360597550:flask-cicd-notifications`

Do not commit AWS access keys, tokens, private keys, or passwords.

## Automated deployment

A push to `main` starts the workflow. After tests pass, GitHub Actions builds an image tagged with `${GITHUB_SHA}`, pushes it to ECR, and sends an SSM `AWS-RunShellScript` command to EC2. The EC2 script pulls the image, replaces `flask-container`, and retries the `/health` request. The workflow polls SSM for completion.

A separate `notify` job assumes the AWS role independently and publishes a success or failure message through SNS. A failure message includes the failed pipeline stage when it can be determined.

## Verify deployment on EC2

```bash
docker ps
docker inspect flask-container --format '{{.Config.Image}}'
curl -i http://localhost:5000/health
docker logs --tail 50 flask-container
```

Compare the Docker image tag with the commit SHA in the successful GitHub Actions run. Matching tags plus the deployment log provide evidence of automated deployment.

## Evidence and test results

The companion **Flask_CICD_Evidence.pdf** contains the screenshots supplied for local testing, Docker logs, the EC2 application, GitHub Actions, image verification, SNS notifications, and final checks. The screenshots are presented as collected; they have not been recreated.

Observed in project verification: the EC2 container was running a commit-tagged ECR image and `/health` returned `{"status":"healthy"}`. A successful GitHub Actions run and SNS success/failure emails were also reported. A failed deployment notification demonstrates deployment-stage failure handling; it is **not** proof of a deliberately failing pytest test.

## Troubleshooting

- **OIDC AssumeRole denied:** compare the token `sub` claim with the IAM role trust policy.
- **Deployment SSM failure:** inspect `aws ssm get-command-invocation` output and verify the EC2 instance role and SSM agent.
- **Health check failure:** check `docker ps`, `docker logs`, and `curl -i http://localhost:5000/health` on EC2.
- **No SNS email:** confirm subscription, SNS topic ARN, and `sns:Publish` permissions.
- **Workflow YAML failure:** validate indentation and ensure the full `run:` block was committed.

## Security and production notes

The assignment uses the Flask development server; for production use a production WSGI server, TLS, monitoring, and a safer rollout/rollback strategy. The current container replacement process can interrupt availability and does not implement automatic rollback.
