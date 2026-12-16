# DevOps Practice API

A tiny Python API used to practice the software delivery path: Git, Docker, CI/CD, Terraform, AWS ECS, and monitoring.

## Run locally

Requires Python 3.10 or later. No third-party packages are needed.

```powershell
python app.py
```

Open these endpoints in a browser:

- http://localhost:8000/ — returns a greeting
- http://localhost:8000/health — returns the service health status

Stop the server with `Ctrl+C`.

## Run automated checks

```powershell
python -m unittest discover -s tests -v
```

The checks start the API on a temporary local port and verify the health response and the not-found response.

## Continuous integration

GitHub Actions runs the automated checks on every push and pull request. After checks pass on the default branch, it builds the Docker image and publishes it to GitHub Container Registry (GHCR). Open the **Actions** tab in the GitHub repository to see each run. The image is tagged `latest` and with the commit SHA.

## Build and run with Docker

```powershell
docker build -t devops-practice-api .
docker run --rm -p 8000:8000 devops-practice-api
```

In another terminal, check the containerized API:

```powershell
Invoke-RestMethod http://localhost:8000/health
```

Stop the container with `Ctrl+C`.

## Project roadmap

1. Create the API and repository
2. Add automated checks
3. Containerize with Docker
4. Build a CI workflow
5. Provision AWS infrastructure with Terraform
6. Deploy to ECS Fargate
7. Add CloudWatch logs and practice troubleshooting
