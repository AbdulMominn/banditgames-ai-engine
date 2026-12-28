# Bandit Games AI Engine

A FastAPI service that selects game moves using Monte Carlo Tree Search (MCTS).

## Overview

The service accepts a board state and player mark, runs a search and returns the selected row and column. The request can specify a skill level to control the simulation budget.

## Technology stack

- Python 3.11 in the Docker image
- FastAPI, Uvicorn and Pydantic
- Docker and Docker Compose

## Key features

- Move selection through MCTS
- Easy, medium and hard simulation budgets
- HTTP health check
- Tests for search behavior and the move endpoint

## How it works

The search evaluates legal moves through tree expansion, simulated play and backpropagation. The API maps the requested skill level to a simulation count and returns the chosen coordinates with optional statistics.

## Local setup

Create a virtual environment from the repository root

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate the environment using `.venv\Scripts\activate`.

## Run

```bash
uvicorn backend.api.app:app --host 0.0.0.0 --port 8080
```

Alternatively, build and start the service with Docker Compose

```bash
docker compose up --build
```

The service exposes port 8080.

## API

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Check service health |
| `POST /v1/move` | Select a move for a board state |

The move request includes `board`, `mark` and an optional `skill`. The response contains `row`, `col` and optional `stats`.

## Testing

The tests use pytest and FastAPI's TestClient. Install the test tools in the virtual environment before running them

```bash
pip install pytest httpx
python -m pytest backend/tests
```

## Project structure

```text
backend/
  api/    FastAPI application, routes and request schemas
  core/   MCTS implementation
  tests/  Search and API tests
Dockerfile           Container build
docker-compose.yml   Local service configuration
requirements.txt     Python dependencies
```
