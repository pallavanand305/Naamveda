# Naamveda

A full-stack web app for an AI-assisted Indian baby naming platform, with a FastAPI backend and a frontend directory.

## What it does

- **Backend (FastAPI)** provides a versioned API under `/api/v1` and includes:
  - health/root endpoints (`/`, `/health`)
  - CORS configuration via settings
  - request timing/logging middleware
  - global exception handler
- Backend dependencies indicate support for auth (JWT/passlib), database access (SQLAlchemy), OpenAI integration, Razorpay payments, and PDF generation.
- Frontend and backend are organized as separate folders; deployment/config files for Render/Docker are included.

## Tech stack

- Backend: Python, FastAPI, Uvicorn, Pydantic
- DB/Auth/Utils: SQLAlchemy, python-jose, passlib, bcrypt, loguru
- Integrations/libraries: OpenAI SDK, Razorpay, ReportLab
- Frontend: separate `frontend/` app (see that folder for its stack)
- Deployment: Docker Compose / Render config files (`docker-compose.yml`, `render.yaml`)

## Project layout

- `backend/` – FastAPI backend (`backend/app/main.py`, API routes, core config)
- `frontend/` – frontend application
- `docker-compose.yml` – local compose setup
- `render.yaml` and deployment docs (`*.md`, `*.txt`) – deployment notes/config

## Setup

### Prerequisites

- Python 3.x
- Node.js + npm (for the frontend, if running it locally)

### Backend setup

```bash
cd backend
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Configure backend environment variables as required by `app.core.config` (and deployment docs in repo).

Run backend:

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend setup

See `frontend/` for its exact install/run commands.

## Run with Docker Compose

From the repository root:

```bash
docker compose up --build
```

## Usage example

Check backend health:

```bash
curl http://localhost:8000/health
```

Open API docs:

```text
http://localhost:8000/docs
```
