# Redline AI

AI-assisted emergency intelligence and dispatch platform. Redline processes emergency call text or audio through speech-to-text, intent classification, emotion analysis, severity scoring, dispatch routing, audit logging, and real-time dashboard updates.

## What Is In This Repo

| Area | Path | What it does |
|---|---|---|
| FastAPI backend | `backend/app/main.py` | Production application entrypoint, lifespan setup, middleware, metrics, and API router mounting. |
| API routes | `backend/app/api/v1/` | Auth, emergency call processing, and versioned API endpoints. |
| Agents | `backend/app/agents/` | STT, intent, emotion, severity, and dispatch agent implementations. |
| Services | `backend/app/services/` | Call processing, audit, cache, dispatch, geocoding, tenant, translation, severity, and Whisper services. |
| ML loading | `backend/app/ml/`, `ml/` | ONNX intent/emotion loaders plus training, quantization, and dataset scripts. |
| Dashboard | `backend/app/dashboard/` | Server-rendered dashboard and call store. |
| Persistence | `backend/app/models/`, `backend/alembic/` | SQLAlchemy models and migrations. |
| Legacy Node prototype | `src/`, root `package.json` | Earlier Express/Twilio prototype kept in the repo. |
| Infrastructure | `Dockerfile`, `docker-compose.yml`, `k8s/`, `backend/grafana/` | Container, Compose, Kubernetes, Redis, Prometheus, and Grafana assets. |
| Tests | `backend/tests/`, `tests/` | Python backend tests, E2E tests, load tests, and legacy Jest tests. |

## Processing Pipeline

```text
Audio or text input
  -> WhisperService for speech-to-text
  -> Intent model or keyword fallback
  -> Emotion model or heuristic fallback
  -> Severity engine
  -> Dispatch service
  -> Database + audit log + dashboard/WebSocket update
```

The FastAPI lifespan loads Redis, database schema, optional GCS-hosted models, Whisper, intent model, emotion model, and background event listeners. If ONNX models are missing, the service degrades to fallback classifiers instead of failing the whole app.

## Runtime Capabilities

- Tenant-aware API and rate limiting.
- JWT authentication and security middleware.
- Structured JSON logging with request context.
- Prometheus metrics at `/metrics`.
- PostgreSQL and Redis integration.
- Whisper STT with bounded concurrency.
- ONNX model loading for intent/emotion.
- Celery background task support.
- Dashboard and WebSocket connection manager.
- Kubernetes manifests and edge Dockerfile for lower-resource deployment targets.

## Local Development

```bash
git clone https://github.com/mangod12/redline-AI.git
cd redline-AI/backend

python -m venv .venv
. .venv/Scripts/activate  # Windows PowerShell users can use .venv\Scripts\Activate.ps1
pip install -r requirements.txt

set SECRET_KEY=replace-with-local-dev-secret
set USE_SQLITE=true
uvicorn app.main:app --reload --port 8000
```

Open:

- API docs: `http://localhost:8000/docs` when docs are enabled.
- Metrics: `http://localhost:8000/metrics`.
- Health routes: see the API router and dashboard routes in `backend/app/api/v1/` and `backend/app/dashboard/`.

You can also run the older Node prototype from the repository root:

```bash
npm install
npm test
npm start
```

## Configuration

Start from `.env.example`.

Important backend settings:

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Required. Application refuses startup without it. |
| `APP_ENV` | Enables production safety checks. |
| `POSTGRES_PASSWORD` | Required in production. |
| `USE_SQLITE` | Local development fallback. |
| `ALLOWED_ORIGINS` | CORS allow-list. Wildcard origins are rejected. |
| `ENABLE_DOCS` | Controls OpenAPI docs exposure. Production forces a warning if enabled. |
| `GCS_MODEL_BUCKET` | Optional Cloud Storage bucket for model downloads on Cloud Run. |
| `WHISPER_MODEL_SIZE` | Whisper model size. |

## Tests And Quality

Python backend:

```bash
cd backend
python -m pytest tests/ -v --tb=short --ignore=tests/test_load_simulation.py
ruff check app/ --select=E,F,W --ignore=E501,F401,E402
ruff format --check app/
```

Legacy Node prototype:

```bash
npm test
```

CI includes lint, Python tests, permissive type checks for critical paths, security audit jobs, and artifact upload for test results.

## Deployment

The repo includes:

- `backend/Dockerfile` for the FastAPI service.
- `backend/Dockerfile.edge` for low-resource/edge style deployment.
- `docker-compose.yml` for local service composition.
- `k8s/` manifests for deployment, HPA, Redis, ingress, config, and Prometheus rules.
- `backend/grafana/` dashboard provisioning.

The public Cloud Run demo URL can be rate-limited or unavailable. Treat deployment links as operational endpoints to verify at runtime, not as guaranteed always-on documentation.

## Current Limitations

- ML model availability depends on local files or configured Cloud Storage downloads.
- The repository still contains an older Node/Twilio prototype alongside the newer FastAPI backend.
- Some tests are intentionally load/E2E oriented and should be run separately from fast unit checks.
- Production deployments must provide real secrets, locked-down CORS origins, PostgreSQL, Redis, and model storage.

## License

ISC. See `package.json`.
