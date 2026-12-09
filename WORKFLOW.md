# How MeetMind works

This document describes how the pieces of MeetMind fit together: what runs where, how a request
flows through the system, where data lives and how the project is tested and deployed.

## Architecture overview

MeetMind is a monorepo with two deployable apps:

| Directory | What it is |
|---|---|
| `frontend/` | Next.js 15 (App Router, React 19, Tailwind CSS v4) single-page app. All data is fetched client-side from the API. |
| `backend/` | FastAPI app wrapped by a python-socketio ASGI server (`app/main.py`), SQLAlchemy 2 models, Alembic migrations and the processing pipeline. The same Docker image runs either the API (`api`) or a Celery worker (`worker`). |
| `ml/` | Offline scripts: demo audio generation and diarization error-rate evaluation. |
| `scripts/` | `smoke.sh` (end-to-end API check), `screenshots.mjs` (README screenshots), `socket-listen.mjs`. |

The backend has two execution modes, chosen by configuration:

- **Full stack** (Docker Compose): `REDIS_URL` is set, uploads are handed to Celery workers through Redis,
  progress events fan out to Socket.IO through Redis pub/sub, rate-limit counters live in Redis and audio is
  stored in MinIO/S3.
- **Inline** (`TASK_ALWAYS_EAGER=true` or no `REDIS_URL`): the pipeline runs as a FastAPI background task
  inside the API process, progress is emitted directly on the in-process Socket.IO server and rate limits are
  in memory. The hosted demo runs this way.

## Request and data flow

```mermaid
flowchart TD
  U[Browser] -->|HTML/JS| FE[Next.js frontend<br/>Vercel]
  FE -->|"fetch /api/v1/* (Bearer JWT + httpOnly refresh cookie)"| API[FastAPI REST<br/>auth, RBAC, rate limit]
  FE <-->|"Socket.IO meeting:progress"| SIO[python-socketio server]
  API --> DB[(PostgreSQL + pgvector<br/>SQLite in local dev)]
  API --> ST[(Audio storage<br/>S3/MinIO or local disk)]
  API -->|enqueue_pipeline| D{Redis configured?}
  D -->|yes| R[(Redis)] --> W[Celery worker]
  D -->|no| BG[In-process background task]
  W --> P
  BG --> P
  subgraph P[Pipeline: app/services/pipeline.py]
    N[normalize<br/>FFmpeg] --> T[transcribe<br/>sidecar / faster-whisper / Whisper API]
    T --> Di[diarize<br/>spectral / pyannote]
    Di --> M[merge speakers]
    M --> S[summarize<br/>offline / Claude / GPT / Gemini / Ollama]
    S --> I[index<br/>embeddings into transcript_chunks]
  end
  P -->|stage progress| SIO
  P --> DB
  P --> ST
  API -.->|OAuth, Calendar| G[Google APIs]
  API -.->|webhook| SL[Slack]
```

Typical flow for an upload:

1. The user signs in (`POST /api/v1/auth/login`). The API returns a short-lived access token and sets a
   rotating refresh cookie; `frontend/src/lib/api.ts` retries once with `/auth/refresh` on a 401.
2. `POST /api/v1/workspaces/{id}/meetings` stores the audio (and an optional transcript sidecar) and calls
   `app/services/dispatch.py::enqueue_pipeline`.
3. `run_pipeline` atomically claims the meeting (conditional `UPDATE` with a run id), then walks the stages
   above, committing progress after each one. Every stage update is emitted as a `meeting:progress`
   Socket.IO event; `frontend/src/hooks/use-progress.ts` subscribes, and the meeting list and detail pages
   also re-fetch on a short interval while a meeting is processing, so progress still appears without a socket.
4. When the meeting is `completed`, the frontend loads the transcript, waveform peaks and insights. Audio is
   streamed from `GET /meetings/{id}/audio?token=` with Range support.
5. "Ask your meetings" (`POST /workspaces/{id}/ask`) embeds the question, retrieves the nearest
   `transcript_chunks` and answers with timestamped citations.

Stale or crashed runs are re-queued by `recover_stale_meetings` (on worker start, or on API start in inline mode).

## Main components

### Backend (`backend/app`)

| Module | Responsibility |
|---|---|
| `main.py` | Builds the FastAPI app, CORS, request-context and rate-limit middleware, routers, Socket.IO wrapper. |
| `api/routes/` | `auth` (JWT, refresh, Google OAuth), `workspaces` (members, roles), `meetings` (upload, transcript, audio, speakers, export, share, Slack), `action_items`, `ask` (RAG + search), `integrations` (Calendar import), `public` (shared links), `health`. |
| `api/deps.py`, `services/access.py` | Current user, workspace membership and role checks (404 for other tenants). |
| `services/pipeline.py` | Stage orchestration, claims, heartbeats, stale-job recovery, usage recording. |
| `services/dispatch.py`, `worker.py` | Celery vs. inline dispatch. |
| `stt/` | Transcription back ends (`sidecar`, `faster_whisper`, `openai_whisper`), VAD, features, spectral and pyannote diarizers, speaker merge. |
| `intelligence/` | Summaries, decisions, action items with resolved due dates; offline heuristic engine and LLM engine with map-reduce for long meetings. |
| `llm/` | Provider adapters (Anthropic, OpenAI, Gemini, Ollama). |
| `embeddings/` | `hashing` (offline) and `openai` embedders. |
| `services/storage.py` | S3/MinIO or local-disk storage for audio and peaks. |
| `services/export.py`, `slack.py`, `google.py` | Markdown/PDF export, Slack Block Kit posts, Google OAuth and Calendar. |
| `realtime.py`, `services/progress.py` | Socket.IO rooms per meeting/workspace and progress emitters. |
| `core/` | Settings (`config.py`), security (JWT, hashing), rate limiting, error handlers, structured logging. |
| `seed.py` | Demo workspace, users, processed meetings and tasks (`SEED_DEMO=true`). |

### Frontend (`frontend/src`)

| Path | Responsibility |
|---|---|
| `app/(auth)/` | Login and register forms. |
| `app/(app)/` | Authenticated pages: `meetings` (list + detail), `board` (Kanban), `ask`, `dashboard` (usage), `settings` (workspace, members, integrations). |
| `app/share/[token]` | Public read-only view of a shared meeting. |
| `lib/api.ts`, `lib/auth-context.tsx` | Typed API client with token refresh; session and active workspace state. |
| `components/` | App shell, waveform player (WaveSurfer.js), transcript viewer, insights panel, Kanban board, upload dialog, recorder (MediaRecorder), ask chat, usage charts (Recharts), theme toggle. |
| `app/globals.css` | Design tokens for the light (white and green) and dark (black) themes. Theme switching uses `next-themes` with the `class` strategy, persisted in `localStorage`. |

## Data model

Tables are defined in `backend/app/models` and created by Alembic (`backend/alembic/versions`).

| Table | Purpose |
|---|---|
| `users`, `refresh_tokens`, `oauth_accounts` | Accounts, rotating refresh tokens (reuse detection), Google identities. |
| `workspaces`, `memberships` | Tenants and per-user roles (`viewer`, `member`, `admin`, `owner`). |
| `meetings` | Metadata, storage keys, status/stage/progress, pipeline run id and heartbeat, insights JSON, stage timings, share token and expiry. |
| `speakers`, `transcript_segments` | Diarized speakers and timestamped, speaker-labelled transcript lines. |
| `transcript_chunks` | Windows of transcript with a 384-dimension embedding (pgvector, HNSW index on Postgres) for RAG. |
| `action_items` | Kanban tasks with owner, assignee, due date, status, position and the source timestamp. |
| `usage_events` | Per-call usage (STT, diarization, LLM, embeddings): audio minutes, tokens and cost. |

## External services

| Service | Used for | Required |
|---|---|---|
| PostgreSQL 16 + pgvector | Primary database (Neon in the hosted demo) | Yes (SQLite works for local development) |
| Redis | Celery broker, Socket.IO pub/sub, rate-limit counters | No (inline mode without it) |
| S3 / MinIO | Audio storage | No (`STORAGE_BACKEND=local`) |
| FFmpeg | Audio normalisation | No (WAV-only fallback) |
| Anthropic / OpenAI / Gemini / Ollama | LLM notes and answers | No (offline engine by default) |
| faster-whisper / OpenAI Whisper, pyannote | Real speech-to-text and diarization | No (sidecar transcripts and spectral diarizer by default) |
| Google OAuth + Calendar | Sign-in and meeting import | No |
| Slack incoming webhooks | Posting summaries | No |

## Local setup

With Docker (Postgres, Redis, MinIO, API, worker and frontend):

```bash
cp .env.example .env
docker compose up -d --build
open http://localhost:20700
```

Without Docker (SQLite, local storage, inline pipeline):

```bash
cd backend && uv sync -p 3.12
TASK_ALWAYS_EAGER=true STORAGE_BACKEND=local uv run alembic upgrade head
TASK_ALWAYS_EAGER=true STORAGE_BACKEND=local SEED_DEMO=true uv run python -m app.seed
TASK_ALWAYS_EAGER=true STORAGE_BACKEND=local uv run uvicorn app.main:app --port 20701

cd frontend && npm ci && npm run dev   # http://localhost:20700, API at NEXT_PUBLIC_API_URL (default http://localhost:20701)
```

## Tests

| Suite | Command | Needs |
|---|---|---|
| Backend lint, format, types | `cd backend && uv run ruff check app tests && uv run ruff format --check app tests && uv run mypy app` | – |
| Backend unit/integration | `cd backend && uv run pytest --cov=app` | – (SQLite, mocked HTTP) |
| Migrations on Postgres | `uv run alembic upgrade head && uv run alembic downgrade base && uv run alembic upgrade head && uv run alembic check` | Postgres with pgvector |
| Frontend lint, types, unit | `cd frontend && npm run lint && npm run typecheck && npm test` | – (Vitest + Testing Library) |
| Frontend build | `cd frontend && npm run build` | – |
| End-to-end | `./scripts/smoke.sh` and `cd frontend && npx playwright test` | Running Compose stack |

GitHub Actions (`.github/workflows/ci.yml`) runs all of the above on every push and pull request, including a
Postgres + pgvector migration and seed job and a full Docker Compose end-to-end job.

## Deployment

| Part | Where | How it is deployed |
|---|---|---|
| Frontend | Vercel project `meetmind`, production alias <https://meetmind-henna.vercel.app> | Built from `frontend/` with `NEXT_PUBLIC_API_URL` pointing at the API (`vercel deploy --prod --build-env NEXT_PUBLIC_API_URL=...` from `frontend/`). |
| API | Render web service `meetmind-api` (Docker, free plan), <https://meetmind-api-pf32.onrender.com> | Auto-deploys from `main` using `backend/Dockerfile`; the entrypoint runs `alembic upgrade head`, optionally seeds, then starts Uvicorn on `$PORT`. Health check: `/health`. |
| Database | Neon Postgres (pgvector) | Referenced by `DATABASE_URL` on Render. |

The hosted API runs in inline mode (no Redis, no Celery worker) with the offline transcript, diarization,
summary and embedding back ends and local (ephemeral) audio storage. Free instances sleep after inactivity,
so the first request can take about a minute.

## Environment variables

Names only; see `.env.example` for descriptions and defaults.

**Backend**

- App: `ENVIRONMENT`, `LOG_LEVEL`, `LOG_JSON`, `SEED_DEMO`
- Auth: `JWT_SECRET`, `ACCESS_TOKEN_TTL_MINUTES`, `REFRESH_TOKEN_TTL_DAYS`, `REFRESH_COOKIE_SECURE`, `REFRESH_COOKIE_SAMESITE`
- URLs and proxy: `CORS_ORIGINS`, `FRONTEND_URL`, `PUBLIC_API_URL`, `TRUST_PROXY_HEADERS`, `FORWARDED_ALLOW_IPS`, `PORT`
- Database: `DATABASE_URL`, `DB_POOL_SIZE`, `DB_MAX_OVERFLOW` (Compose also uses `POSTGRES_PASSWORD`)
- Queue: `REDIS_URL`, `TASK_ALWAYS_EAGER`, `WORKER_CONCURRENCY`, `PIPELINE_STALE_AFTER_S`
- Storage: `STORAGE_BACKEND`, `LOCAL_STORAGE_PATH`, `S3_*`, `MAX_UPLOAD_MB` (Compose also uses `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`)
- Speech: `STT_BACKEND`, `WHISPER_MODEL_SIZE`, `WHISPER_DEVICE`, `WHISPER_COMPUTE_TYPE`, `DIARIZER_BACKEND`, `HF_TOKEN`, `INSTALL_ML` (build arg)
- LLM: `LLM_PROVIDER`, `LLM_MODEL`, `ANTHROPIC_API_KEY`, `ANTHROPIC_MODEL`, `OPENAI_API_KEY`, `OPENAI_MODEL`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `OLLAMA_BASE_URL`, `OLLAMA_MODEL`, `LLM_TIMEOUT_S`, `LLM_FALLBACK_OFFLINE`, `LONG_MEETING_THRESHOLD_S`, `MAP_CHUNK_S`
- Retrieval: `EMBEDDING_BACKEND`, `EMBEDDING_DIM`, `RAG_TOP_K`
- Integrations: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`, `SLACK_ALLOWED_HOSTS`
- Limits and sharing: `RATE_LIMIT_ENABLED`, `RATE_LIMIT_DEFAULT_PER_MINUTE`, `RATE_LIMIT_AUTH_PER_MINUTE`, `RATE_LIMIT_UPLOAD_PER_MINUTE`, `SHARE_LINK_DEFAULT_DAYS`

**Frontend**

- `NEXT_PUBLIC_API_URL` (build time): base URL of the API.
