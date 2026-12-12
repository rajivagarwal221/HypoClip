<h1 align="center">HypoClips</h1>

<p align="center">
  Self-hosted AI video clipping: turn long videos and live streams into captioned, vertical short-form clips.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-blue.svg" alt="License: AGPL-3.0" /></a>
  <a href="docs/README.md"><img src="https://img.shields.io/badge/docs-docs%2F-green.svg" alt="Documentation" /></a>
</p>

---

HypoClips takes a long video (a podcast, a talk, a stream VOD, or a stream that is **live right now**), finds the moments most likely to perform as short clips, scores them, and renders them as 9:16 clips with face-centred cropping, word-synced captions, hook titles and optional B-roll. You can edit the clips in a built-in studio, export them with platform presets, and post them to YouTube, TikTok and Instagram.

HypoClips is built on [SupoClip](https://github.com/FujiwaraChoki/supoclip) (AGPL-3.0). This repository keeps SupoClip's full pipeline and adds:

- **Live stream clipping**: record a live Twitch, Kick or YouTube broadcast, make clips every five minutes while it is still running, and upload each clip to YouTube as a public Short.
- **Groq as an LLM provider** (`groq:*` models).
- **The HypoClips brand** in the web app (name, mark, colours and copy in every locale).
- **More caption fonts in the clip studio**: all 22 bundled fonts can now be chosen, not only four.

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Quick start (Docker)](#quick-start-docker)
- [Configuration](#configuration)
- [Live stream clipping](#live-stream-clipping)
- [Using the app](#using-the-app)
- [Local development without Docker](#local-development-without-docker)
- [Testing](#testing)
- [Repository layout](#repository-layout)
- [Known gaps](#known-gaps)
- [Documentation](#documentation)
- [License](#license)

## Features

- **Many sources.** Paste a YouTube video, a Twitch VOD or clip, or a Kick VOD or clip, or upload your own file. Live broadcasts go through the separate `/live` page.
- **AI clip selection.** An LLM (Google Gemini, OpenAI, Anthropic, OpenRouter, Groq, or a local Ollama model) reads the transcript and picks the best 15 to 60 second segments. Videos over 15 minutes are analysed in overlapping 12-minute windows, then all candidates are re-ranked together.
- **Virality scoring.** Each clip gets hook, engagement, value and shareability scores.
- **Workflows.** Besides plain highlights, a task can make a numbered **series**, every moment about a **topic**, one stitched **recap**, or a **trailer**. Free-text instructions can steer any of them. See [docs/workflows.md](docs/workflows.md).
- **Vertical reframing.** Face detection (MediaPipe, then OpenCV DNN, then a Haar cascade) keeps the speaker centred in 9:16.
- **Captions.** Word-level timestamps from AssemblyAI, local Whisper, or YouTube captions; caption templates with animation styles; 22 bundled fonts in `backend/fonts/`; emoji captions.
- **Hook titles, transitions and B-roll.** An AI-written headline on each clip's opening seconds, transition clips from `backend/transitions/`, and optional Pexels stock-footage overlays.
- **Clip studio.** Trim, split and merge clips, edit words and caption style, change framing, and ask an AI editor (Claude by default) for changes in plain language. Export with TikTok, Reels or Shorts presets. See [docs/editor.md](docs/editor.md).
- **Social publishing.** Connect your own YouTube, TikTok and Instagram accounts, then post or schedule clips. Views, likes, comments and shares are pulled back and used to steer future clip selection.
- **Live progress.** Pipeline progress streams to the browser over server-sent events.
- **REST API and MCP server.** API keys from `/settings/api-keys` authenticate the backend directly, and the server in [`mcp/`](mcp/) lets Claude, Cursor and other MCP clients create and download clips.
- **Self-host or paid mode.** With `SELF_HOST=true` (the default) there are no plans or limits. With `SELF_HOST=false` the app turns on Stripe and App Store billing, monthly minute allowances and subscription emails.

## How it works

```
Browser ──► Frontend (Next.js 15, Better Auth, Prisma)
                │  signed requests
                ▼
           Backend API (FastAPI) ──► PostgreSQL
                │  ARQ jobs via Redis          ▲
                ▼                              │
   ┌─────────── Workers ───────────────────────┘
   │  video worker : download → transcribe → LLM selects clips → render (MoviePy/FFmpeg)
   │  live worker  : Streamlink records the broadcast → 5-minute windows → video worker
   │  cron worker  : media cleanup, replication, scheduled social posts, metrics, live upload retries
   │  ai worker    : clip-studio AI edits (own queue, so edits stay fast while renders run)
   └─► clips stored locally (TEMP_DIR) or in S3-compatible storage
```

Creating a task returns at once; the work happens in the workers, and the browser follows along over SSE. Database migrations in `backend/src/migrations/sql/` run automatically when the backend starts. More detail is in [docs/architecture.md](docs/architecture.md).

### Docker services

| Service | Port (host) | What it runs |
|---|---|---|
| `frontend` | `127.0.0.1:${FRONTEND_PORT}` → 3107 | Next.js app (UI, auth, billing webhooks, API proxy routes) |
| `backend` | `127.0.0.1:8000` | FastAPI API, interactive docs at `/docs` |
| `worker` | none | `python -m src.workers.run_workers`: the video worker, the live worker and (unless `EMBED_CRON_WORKER=0`) the cron worker |
| `ai-worker` | none | ARQ worker for clip-studio AI edits |
| `mcp` | `127.0.0.1:9100` | MCP server over HTTP |
| `postgres` | `127.0.0.1:5432` (via `docker-compose.override.yml`) | PostgreSQL 15, schema from `init.sql` |
| `redis` | `127.0.0.1:6379` | Job queues and progress pub/sub |
| `cron-worker` | none | Optional, profile `cron`, for running the cron worker separately |
| `bgutil` | none | Optional, profile `youtube-proxy`, a PO-token helper for yt-dlp |
| `vector` | none | Optional, profile `axiom`, ships logs to Axiom |

## Quick start (Docker)

You need Docker with Compose, an AssemblyAI API key (or use local Whisper), and a key for one LLM provider (or a local Ollama).

```bash
git clone https://github.com/rajivagarwal221/HypoClip.git
cd HypoClip
cp .env.example .env
```

Edit `.env` and set at least:

```env
ASSEMBLY_AI_API_KEY=your_assemblyai_key
LLM=google-gla:gemini-3-flash-preview
GOOGLE_API_KEY=your_google_key

# Change these before exposing the app anywhere
BETTER_AUTH_SECRET=a_long_random_string
BACKEND_AUTH_SECRET=another_long_random_string
APP_SETTINGS_ENCRYPTION_KEY=a_third_long_random_string
```

Then start everything:

```bash
docker compose up -d --build
docker compose logs -f        # the first build takes several minutes
```

Open [http://localhost:3107](http://localhost:3107), create an account, and paste a video link. The API is at [http://localhost:8000](http://localhost:8000) (docs at `/docs`).

`./start.sh` does the same with a few pre-flight checks. If your `.env` has no `FRONTEND_PORT`, Compose falls back to port `3001`.

To make a user an admin (needed for the admin page and, by default, for workflows and social publishing), set `is_admin = true` on their row in the `users` table.

## Configuration

All settings live in `.env`; [`.env.example`](.env.example) documents each one and [docs/configuration.md](docs/configuration.md) is the full reference. The ones most people need:

### Transcription

| Variable | Purpose |
|---|---|
| `TRANSCRIPTION_PROVIDER` | `assemblyai` (default), `whisper` (local, no key) or `youtube_captions` (YouTube sources only) |
| `ASSEMBLY_AI_API_KEY` | Needed for `assemblyai` |
| `WHISPER_MODEL_SIZE` | `tiny` to `large-v3`, default `medium` |
| `TRANSCRIPTION_LANGUAGE` | Empty to auto-detect, or a language code to force one |

### LLM

`LLM` takes the form `provider:model`. Set the key that matches the provider.

| Provider | Example `LLM` | Key |
|---|---|---|
| Google | `google-gla:gemini-3-flash-preview` | `GOOGLE_API_KEY` |
| OpenAI | `openai:gpt-5.2` | `OPENAI_API_KEY` |
| Anthropic | `anthropic:claude-4-sonnet` | `ANTHROPIC_API_KEY` |
| OpenRouter | `openrouter:anthropic/claude-sonnet-5.5` | `OPENROUTER_API_KEY` |
| Groq | `groq:openai/gpt-oss-20b` | `GROQ_API_KEY` (see [Known gaps](#known-gaps)) |
| Ollama | `ollama:gpt-oss:20b` | none locally; `OLLAMA_BASE_URL`, `OLLAMA_API_KEY` optional |

If `LLM` is empty, the backend picks a default from whichever key is set. Related settings: `RERANK_LLM` (model for the long-video re-rank, defaults to `LLM`), `AI_EDIT_MODEL` (clip-studio editor, defaults to Claude Sonnet), `GROQ_MAX_TOKENS` (256 to 4096, default 2048), `MAX_CLIPS` (default 10).

Admins can also set the API keys and `LLM` from the admin page; those values are stored encrypted in the database with `APP_SETTINGS_ENCRYPTION_KEY`.

### Downloads, limits and storage

| Variable | Purpose |
|---|---|
| `YOUTUBE_DOWNLOAD_PROVIDER` | `yt_dlp` (default, free), `apify` or `rapidapi` |
| `YOUTUBE_PROXY_URL`, `YOUTUBE_POT_PROVIDER_URL` | Optional proxy and PO-token helper for YouTube |
| `TWITCH_DOWNLOAD_PROVIDERS`, `KICK_DOWNLOAD_PROVIDERS` | Ordered provider chains for Twitch and Kick VODs |
| `APIFY_API_TOKEN` | Enables the paid Apify fallbacks |
| `MAX_VIDEO_DURATION` | Longest accepted source in seconds (default 5400); also caps a live recording |
| `MAX_VIDEO_UPLOAD_BYTES` | Largest accepted upload (default 4 GB); also caps a live recording |
| `MEDIA_STORAGE` | `local` (default) or S3-compatible storage via the `MEDIA_S3_*` variables, see [docs/media-storage.md](docs/media-storage.md) |
| `PEXELS_API_KEY` | Turns on B-roll |

### Feature access

| Variable | Purpose |
|---|---|
| `SOCIAL_PUBLISHING_ACCESS` | `off` (default), `admins` or `all`. Must not be `off` to use live clipping. |
| `SOCIAL_PUBLISHING_PROVIDERS` | Which of `youtube,tiktok,instagram` are offered |
| `YOUTUBE_OAUTH_CLIENT_ID`, `YOUTUBE_OAUTH_CLIENT_SECRET`, `SOCIAL_OAUTH_REDIRECT_BASE_URL` | YouTube OAuth app, needed to connect a channel |
| `WORKFLOWS_ACCESS` | Who can use series, topic, recap and trailer: `admins` (default), `all` or `off` |
| `SELF_HOST` | `true` (default) for no billing; `false` turns on Stripe, plans and emails |

## Live stream clipping

Open **`/live`** (also linked from the home page as "Clip a live stream"), paste a live URL, pick a connected YouTube channel, and start.

Accepted URLs:

- Twitch channel: `https://www.twitch.tv/<channel>`
- Kick channel: `https://kick.com/<channel>`
- YouTube live video: `https://www.youtube.com/watch?v=<id>` or `https://www.youtube.com/live/<id>`

What happens:

1. The API creates a live session and queues it on the dedicated live queue. Each account can run one live session at a time, and submitting the same URL twice returns the existing session.
2. The live worker records the stream with Streamlink (`720p`, falling back to `best`) into `TEMP_DIR/live/<session>/recording.ts`.
3. Every five minutes of recorded video becomes its own clip task in the normal pipeline, so clips appear while the broadcast continues. When the stream ends or you press **Stop recording**, the remaining tail (if at least 30 seconds) is processed too.
4. As each clip finishes rendering, it is queued for upload to the chosen YouTube channel as a **public** Short (title from the clip's hook, `#Shorts` hashtag). A cron job retries clips that could not be queued.
5. Recording stops on its own at `MAX_VIDEO_DURATION` or `MAX_VIDEO_UPLOAD_BYTES`, or if no video arrives for about a minute. If the worker restarts mid-recording, it processes what was saved.

The `/live` page lists your sessions, refreshes every ten seconds, and links to each highlight task.

**Chat as a signal (optional).** Chat activity is counted in ten-second buckets (message text and usernames are thrown away), and bursts are passed to the clip-selection model as hints. Twitch chat needs `TWITCH_CHAT_USERNAME` and `TWITCH_CHAT_TOKEN`; YouTube chat needs `YOUTUBE_DATA_API_KEY`. Kick has no chat signal. Without chat, selection works from the transcript alone.

**Requirements.**

- `SOCIAL_PUBLISHING_ACCESS` set to `admins` or `all`, YouTube in `SOCIAL_PUBLISHING_PROVIDERS`, the YouTube OAuth variables set, and a YouTube channel connected under **Settings → Social**.
- Streamlink and FFmpeg on the worker. Both are installed in the Docker image (Streamlink comes from `backend/pyproject.toml`).
- The API and the live worker must share the same `TEMP_DIR` volume (they do in the default Compose setup).
- Enough disk for the whole recording. One live worker records one stream at a time, so other sessions wait in its queue; a single recording job can run for up to four hours.

More detail: [docs/live-stream-clipping.md](docs/live-stream-clipping.md).

## Using the app

| Page | What it is for |
|---|---|
| `/` | Paste a link or upload a file, pick caption style, font, clip length and workflow, and start a task |
| `/tasks/<id>` | Live progress, generated clips with scores, download, publish, and opening the clip studio |
| `/live` | Live stream clipping |
| `/list` | Your past tasks |
| `/settings` | Account, `/settings/api-keys` for REST and MCP access, `/settings/social` for connected accounts |
| `/analytics` | Performance of published clips (when social publishing is on) |
| `/admin` | Runtime settings, feature flags, announcements (admins only) |

The rest of the frontend (blog, guides, pricing, legal pages) is marketing content inherited from SupoClip and rebranded.

## Local development without Docker

You need Python 3.11+, [uv](https://docs.astral.sh/uv/), Node with pnpm, FFmpeg, PostgreSQL and Redis.

```bash
# Backend API
cd backend
uv sync
uv run uvicorn src.main:app --reload --host 0.0.0.0 --port 8000

# Workers (video + live + cron), in another terminal
cd backend
uv run python -m src.workers.run_workers

# AI editing worker (optional)
cd backend
uv run arq src.workers.ai_worker.AIWorkerSettings

# Frontend
cd frontend
pnpm install
pnpm run dev            # http://localhost:3107
```

See [docs/development.md](docs/development.md) for the environment each process needs.

## Testing

```bash
make check       # frontend lint + TypeScript
make test        # backend pytest + frontend Vitest (needs Postgres and Redis)
make test-e2e    # Playwright browser tests against a real database
```

Single files: `cd backend && .venv/bin/pytest --no-cov tests/test_live_ranking.py`, `cd frontend && pnpm run test`, `cd mcp && uv run --with pytest pytest tests -q`. CI runs the same suites from `.github/workflows/tests.yml`.

## Repository layout

```
.
├── backend/                 FastAPI API and workers (Python, uv)
│   ├── src/
│   │   ├── main.py          app factory; main_refactored.py is a compatibility import
│   │   ├── api/routes/      HTTP routes (tasks, media, editor, social, billing, live_sessions, admin, ...)
│   │   ├── services/        business logic (tasks, video, clips, editor, AI edits, social, billing, email)
│   │   ├── repositories/    raw-SQL data access
│   │   ├── workers/         ARQ workers: video, cron, AI editing, job queue, progress
│   │   ├── live/            live capture (Streamlink), chat counters, chat ranking, YouTube auto-publish
│   │   ├── workflows/       series, topic, recap and trailer planning
│   │   ├── media/           transcription, captions, reframing, FFmpeg helpers
│   │   ├── social/          YouTube, TikTok and Instagram publishers
│   │   ├── migrations/sql/  SQL migrations applied at startup
│   │   ├── ai.py            LLM agents and provider setup (incl. Groq)
│   │   └── config.py        environment and runtime settings
│   ├── fonts/               caption fonts (TTF)
│   ├── transitions/         transition clips
│   └── tests/               pytest suite
├── frontend/                Next.js 15 app (React 19, Tailwind v4, shadcn/ui, Better Auth, Prisma, next-intl)
│   ├── src/app/             routes, including /live and /api/live-sessions proxy routes
│   ├── src/components/      UI, landing page, clip studio, brand mark
│   ├── messages/            translations for each locale
│   ├── prisma/              auth and billing schema
│   └── e2e/                 Playwright tests
├── mcp/                     MCP server for Claude, Cursor and other clients
├── docs/                    setup, configuration, architecture, API, editor, workflows, live clipping, ...
├── deploy/render-worker/    Compose file for a video worker on a separate machine
├── observability/           Vector config for log shipping
├── scripts/                 production monitoring and storage setup helpers
├── docker-compose.yml       full stack
├── docker-compose.override.yml  exposes Postgres on 127.0.0.1:5432
├── init.sql                 initial database schema
├── start.sh                 Docker start with pre-flight checks
└── Makefile                 test and check targets
```

## Known gaps

These are things the code does today that you may trip over:

- **Groq key in Docker.** `GROQ_API_KEY` and `GROQ_MAX_TOKENS` are not passed through `docker-compose.yml`, so putting them in `.env` alone does nothing in Docker. Set the Groq key on the admin page instead, or add both variables to the `backend` and `worker` environments. `start.sh` also still warns that `groq:*` is unsupported; the warning is harmless.
- **Twitch chat credentials in Docker.** `TWITCH_CHAT_USERNAME` and `TWITCH_CHAT_TOKEN` are likewise not in `docker-compose.yml`; add them to the `worker` environment to use Twitch chat as a signal.
- **SupoClip names under the hood.** Container names, the database name and user (`supoclip`), the live queue (`supoclip_live`), MCP tool names, `start.sh` and some docs still say SupoClip.
- **Outbound links.** `frontend/src/lib/site.ts` still points the hosted-app, GitHub, App Store and MCP links at SupoClip's sites and company details. Change them before running a public instance.
- **Debian mirror.** The backend and frontend Dockerfiles switch apt to `ftp.in.debian.org` with long timeouts. Builds outside India work, but you may prefer the default mirror.

## Documentation

| Guide | What it covers |
|---|---|
| [Setup](docs/setup.md) | Docker-first install, local development, first-run checklist |
| [Configuration](docs/configuration.md) | Every environment variable and provider option |
| [App guide](docs/app-guide.md) | Screens, workflows, admin features |
| [Architecture](docs/architecture.md) | How the frontend, API, workers, queue and pipeline fit together |
| [API reference](docs/api-reference.md) | Backend endpoints, API keys, admin and billing routes |
| [Clip studio](docs/editor.md) | The editor, exports and AI editing |
| [Workflows](docs/workflows.md) | Series, topic, recap and trailer |
| [Live stream clipping](docs/live-stream-clipping.md) | The `/live` feature |
| [Media storage](docs/media-storage.md) | Local and S3-compatible storage |
| [Render worker](docs/render-worker.md) | Running the video worker on another machine |
| [Development](docs/development.md) | Running without Docker, tests, contributing |
| [Troubleshooting](docs/troubleshooting.md) | Common failures and fixes |

## License

HypoClips is released under the [AGPL-3.0 License](LICENSE), as is SupoClip, the project it is built on. If you run a modified version as a network service, the AGPL requires you to offer its source to its users. Contribution terms are in [CONTRIBUTING.md](CONTRIBUTING.md).
