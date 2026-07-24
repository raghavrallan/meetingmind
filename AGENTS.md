# AGENTS.md

## Cursor Cloud specific instructions

MeetingMind is a Docker Compose microservices app (6 FastAPI services + 3 Celery workers + Postgres/pgvector + Redis + MinIO + NGINX gateway) plus a Next.js frontend and an Electron desktop app. See `README.md` and `docker-compose.yml` for the full service list and standard commands. Notes below are the non-obvious bits for running it in this cloud VM.

### Starting the runtime (non-obvious)

- Docker is preinstalled in the snapshot, but there is **no systemd**, so `dockerd` is NOT auto-started. Start it manually once per VM boot:
  ```bash
  sudo dockerd > /tmp/dockerd.log 2>&1 &
  ```
  The daemon is preconfigured (`/etc/docker/daemon.json` uses `storage-driver: fuse-overlayfs` with `containerd-snapshotter: false`, and iptables is set to `iptables-legacy`) because Docker 29 + this kernel needs it. If `docker` commands fail with a socket error, `dockerd` isn't running.
- Run docker commands with `sudo` (the `ubuntu` user was added to the `docker` group, but that only applies to freshly-started login shells).

### Running the app in development mode

- Bring up the **backend stack via compose, excluding `frontend`**:
  ```bash
  sudo docker compose up -d --build postgres redis minio minio-init api-gateway \
    auth-svc meeting-svc transcript-svc ai-svc project-svc task-svc \
    ai-worker embedding-worker calendar-worker flower
  ```
- Run the **frontend in dev mode on the host** (do NOT use the compose `frontend` service): from `frontend/`, run `npm run dev` (Next.js on `:3000`). Deps are installed by the update script (`npm install --legacy-peer-deps`).
- Reason: the compose `frontend` service does a production `next build` that currently **fails prerendering `/meetings/live`**, so `docker compose up frontend` will not build. `npm run dev` does not prerender and works fine. The frontend calls the gateway at `http://localhost` (`NEXT_PUBLIC_API_URL`), so the browser must reach both `:3000` and `:80`.
- Postgres tables are auto-created by the services on boot; there is no migration step. Despite the README, there is no `seed.sql`/`seed.py` in the repo.
- `.env` is optional for the core stack — `docker-compose.yml` supplies working defaults for DB/Redis/MinIO/JWT. Copy `.env.example` to `.env` only to add real API keys.

### Auth / how to log into the web app

- The web dashboard uses **email + password**. Sign up at `http://localhost:3000/signup` (works fully offline, grants 1000 signup credits). The README's "auto device-login, no signup" note applies to the **Electron** app only, not the web frontend. OAuth (Google/Microsoft) buttons need OAuth client secrets and will fail without them.

### What does NOT work without external keys

- Live transcription (`DEEPGRAM_API_KEY`), AI note generation + RAG (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`), and calendar sync / OAuth (`GOOGLE_*`, `MICROSOFT_*`). The `ai-svc` and the workers still boot fine; they only fail at the point of the external API call. CRUD flows (projects, tasks, team, meetings/transcripts) work without any keys.

### Lint / tests

- There is **no lint configured**: `next lint` is deprecated and prompts interactively (no committed ESLint config), and `next.config.ts` sets `eslint.ignoreDuringBuilds: true`. No Python linter/formatter config is committed either.
- There is **no automated test suite** in the repo (no pytest/jest config or test files).

### Ports

- Frontend `:3000`, API gateway `:80`, auth `:8001`, meeting `:8002`, transcript `:8003`, ai `:8004`, project `:8005`, task `:8006`, Flower `:5555`, Postgres `:5432`, Redis `:6379`, MinIO `:9000`/console `:9001`.
