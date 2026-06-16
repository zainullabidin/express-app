# Express App

A containerized Node.js/Express application with a CI/CD deployment pipeline.

## How It Works

1. Push code to GitHub
2. GitHub Actions automatically builds a Docker image and pushes it to Docker Hub
3. Watchtower detects the new image and restarts the container automatically

## Run Locally

```bash
docker compose up
```

Then open http://localhost:8080

## Tech Stack

- Node.js / Express
- Docker
- GitHub Actions (CI/CD)
- Watchtower (auto-deployment)

## Part of

University of Helsinki - DevOps with Docker MOOC (Spring 2026)