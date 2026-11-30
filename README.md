# GitHub Actions – E-Commerce (Python) Pipeline

A minimal Flask "e-commerce" web app used to demonstrate a full CI/CD pipeline built entirely with **reusable GitHub Actions workflows**: lint & test → Docker build & push → deploy to a self-hosted (EC2) runner.

## What is CI and CD?

- **CI (Continuous Integration):** Every time code is pushed, it's automatically linted and tested — in this project, that's the `lint_test.yml` stage (`ruff check .` + `pytest`). It catches bugs early, before the app is built or deployed.
- **CD (Continuous Deployment):** Once CI passes, the app is automatically built, pushed, and deployed without manual steps — here, that's `docker.yml` (build & push the Docker image) followed by `cd.yml` (deploy it on EC2 with `docker compose`).

## Application

| File | Purpose |
|---|---|
| `app.py` | Flask app with a single `/` route that renders `templates/index.html` |
| `test_app.py` | `pytest` test asserting `/` returns HTTP 200 |
| `requirements.txt` | `flask`, `gunicorn`, `pytest`, `ruff` |
| `Dockerfile` | Builds a `python:3.13-slim` image, installs dependencies, serves the app with `gunicorn` on port `80` |
| `docker-compose.yml` | Runs the published image `sumeetgaurav/e-commerce-python:v1`, mapping port `80:80` |

## Workflows (`.github/workflows/`)

All workflow files except `ci_cd.yml` are **reusable workflows** (`on: workflow_call`) — they do nothing by themselves and only run when called by another workflow.

### 1. `ci_cd.yml` — Orchestrator
- **Trigger:** `push` (any push to the repository)
- **Role:** The only workflow with a real trigger. It calls the three reusable workflows below in order, wiring their dependencies together with `needs` so each stage only runs if the previous one succeeds.

```
Code-Linter-and-Test  →  Docker-Build-and-Push  →  Deploy-to-EC2
   (lint_test.yml)         (docker.yml)              (cd.yml)
```

- `secrets: inherit` is passed to `Docker-Build-and-Push` and `Deploy-to-EC2` so the repository/organization secrets (e.g. `DOCKERHUB_TOKEN`) are available inside those reusable workflows.

### 2. `lint_test.yml` — Code Quality & Tests
- **Trigger:** `workflow_call` (called by `ci_cd.yml`)
- **Runner:** `ubuntu-latest`
- **Strategy:** Matrix build across Python `3.12`, `3.13`, `3.14` — the job runs once per version, in parallel.
- **Steps:**
  1. Checkout code (`actions/checkout@v7`)
  2. Set up the matrix Python version (`actions/setup-python@v7`) with `pip` caching
  3. Install dependencies from `requirements.txt`
  4. Lint with **Ruff** (`ruff check .`) — enforces PEP 8 / style and catches basic errors
  5. Run the test suite (`python -m pytest`)

This is the **CI** gate: if linting or tests fail on any Python version, the pipeline stops and nothing is built or deployed.

### 3. `docker.yml` — Build & Push Docker Image
- **Trigger:** `workflow_call` (called by `ci_cd.yml`, after lint/test succeeds)
- **Runner:** `self-hosted`
- **Steps:**
  1. Checkout code
  2. `docker/login-action` — logs in to Docker Hub using `vars.DOCKER_USERNAME` and `secrets.DOCKERHUB_TOKEN`
  3. `docker/setup-buildx-action` — enables Buildx for building the image
  4. `docker/build-push-action` — builds the image from the `Dockerfile` and pushes it to Docker Hub as `${{ vars.DOCKER_USERNAME }}/e-commerce-python:v1`
- A commented-out step shows an alternative/previous approach: SSH into an EC2 host directly via `appleboy/ssh-action` to pull and run the image. This has since been replaced by the dedicated `cd.yml` deployment workflow below (kept in the file as a reference/history note).

### 4. `cd.yml` — Continuous Deployment
- **Trigger:** `workflow_call` (called by `ci_cd.yml`, after the image is built and pushed)
- **Runner:** `self-hosted` (expected to be an EC2 instance acting as a self-hosted GitHub Actions runner)
- **Steps:**
  1. Checkout code (needed so `docker-compose.yml` is present on the runner)
  2. `docker compose up -d --build --force-recreate` — pulls/rebuilds and (re)starts the container defined in `docker-compose.yml`, replacing any previously running container

## End-to-End Flow

1. **Developer pushes code** to the repository (any branch/push event).
2. GitHub Actions triggers **`ci_cd.yml`**, the orchestrator.
3. **Stage 1 – Lint & Test** (`lint_test.yml`) runs on GitHub-hosted `ubuntu-latest` runners across Python 3.12/3.13/3.14 in parallel:
   - Installs dependencies, runs `ruff check .`, runs `pytest`.
   - If any matrix job fails, the pipeline stops here — no image is built, nothing is deployed.
4. **Stage 2 – Docker Build & Push** (`docker.yml`) runs only after Stage 1 succeeds (`needs: Code-Linter-and-Test`):
   - Executes on a **self-hosted** runner.
   - Logs into Docker Hub, builds the image from the `Dockerfile`, and pushes it as `e-commerce-python:v1`.
5. **Stage 3 – Deploy to EC2** (`cd.yml`) runs only after Stage 2 succeeds (`needs: [Code-Linter-and-Test, Docker-Build-and-Push]`):
   - Executes on the same (or another) **self-hosted** runner — typically the target EC2 instance itself.
   - Runs `docker compose up -d --build --force-recreate`, which pulls the freshly pushed image (per `docker-compose.yml`) and restarts the container, exposing the Flask app on port `80`.
6. **Result:** The latest tested and linted version of the app is live, served by `gunicorn` inside the Docker container on the EC2 host.

```
push → ci_cd.yml (orchestrator)
          │
          ├─► lint_test.yml   (ubuntu-latest, matrix: 3.12/3.13/3.14)
          │       ruff check . → pytest
          │
          ├─► docker.yml      (self-hosted, needs lint_test)
          │       docker login → buildx → build & push → Docker Hub
          │
          └─► cd.yml          (self-hosted/EC2, needs docker.yml)
                  docker compose up -d --build --force-recreate
```

## Secrets & Variables Used

| Name | Type | Used in | Purpose |
|---|---|---|---|
| `DOCKER_USERNAME` | Repository/Org **variable** | `docker.yml` | Docker Hub username and image namespace |
| `DOCKERHUB_TOKEN` | Repository/Org **secret** | `docker.yml` | Docker Hub login token |

> The commented-out `appleboy/ssh-action` block in `docker.yml` also references `EC2_HOST`, `EC2_USER`, and `EC2_SSH_KEY` — these were used in an earlier SSH-based deployment approach, now superseded by the self-hosted-runner based `cd.yml`.

## Notes

- **CI gate before CD:** Nothing is built or deployed unless linting and tests pass on all supported Python versions.
- **Separation of concerns:** Each workflow file has a single responsibility (lint/test, build/push, deploy) and is composed via reusable workflow calls — easy to reuse, test, or swap independently.
- **Self-hosted deployment runner:** Build and deploy steps run on a self-hosted runner (the EC2 target), avoiding the need to expose SSH credentials to GitHub-hosted runners.
