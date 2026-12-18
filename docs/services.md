# Services

Every service is a Docker container in its own `~/<service>/` directory with its own `docker-compose.yml`. Compose plugin, one stack per app, host bind-mounts for anything that must survive container recreation.

## Port map

| Port | Service |
|---|---|
| 3107 | SupoClip frontend |
| 8000 | SupoClip API |
| 4533 | Navidrome |
| 3001 | BookOrbit |
| 5678 | n8n |
| 3000 | **not free** — WhatsApp bridge (localhost only) |
| 9050 | **not free** — onion-tor SOCKS, published on `127.0.0.1` only (curl verification of the hidden service) |

All WebUIs publish on `0.0.0.0` but the only routable path to them is Tailscale — no router port-forwards exist. The one public-facing thing is the Tor hidden service below, which needs no port forward at all.

## SupoClip

Self-hosted OpusClip alternative ([FujiwaraChoki/supoclip](https://github.com/FujiwaraChoki/supoclip)) — takes a YouTube/Twitch/Kick URL or an uploaded file and renders vertical 9:16 clips with subtitles. Lives in `~/supoclip` (git clone; local edits to `docker-compose.yml`: uploads/clips bind-mounted to `/mnt/immich/supoclip/{uploads,clips}`, frontend/backend ports published on `0.0.0.0` instead of `127.0.0.1`).

- Services: frontend (Next.js, 3107), backend (FastAPI, 8000), worker + ai-worker (ARQ renders), postgres, redis. The compose file also defines an MCP service; it is not started.
- **Build needs BuildKit + buildx**: the frontend Dockerfile uses `RUN --mount=type=cache`. No distro buildx package is installed, so the plugin lives user-level at `~/.docker/cli-plugins/docker-buildx` (v0.39.1) and builds run with `DOCKER_BUILDKIT=1` — otherwise Compose falls back to the classic builder and fails at the pnpm install step.
- **CPU-only**: `BACKEND_CPU_ONLY=true` (no CUDA torch wheels) — this box has no usable GPU. `FRONTEND_BUILD_TARGET=runner` for the production frontend image. First build from source takes ~15-20 min on the 4-core CPU (three image tags share the same big backend layers).
- Transcription: `TRANSCRIPTION_PROVIDER=whisper`, `WHISPER_MODEL_SIZE=small` (model baked into the image) — no AssemblyAI key needed, but slow (roughly realtime or worse).
- Clip-selection LLM: wired to Narla's **OpenCode Go** key via the OpenAI-compatible Ollama path — `LLM=ollama:deepseek-v4.1-flash`, `OLLAMA_BASE_URL=https://opencode.ai/zen/go/v1`, `OLLAMA_API_KEY=<go key>`. OpenCode's relay rejects requests without an `x-opencode-session` header (400 MissingSessionID), so `backend/src/ai.py` has a local patch (tagged `Local patch (2026-12-18)`) that builds an `httpx.AsyncClient` with that header when the base URL contains `opencode.ai`. `backend/src` is bind-mounted into the containers, so `docker compose restart backend worker` applies it with no rebuild. Verified inside the backend container: model replied OK and tool calling works. Consumes the same OpenCode Go usage windows as Hermes; if the window is exhausted clip selection fails. Without a key the UI works but tasks cannot select clips.
- Updates: images are local builds, so `docker compose build --pull && docker compose up -d` (not `pull`). Postgres/redis sidecars stay on their pinned tags; never bump them casually.
- License: SupoClip Noncommercial Source License 1.1 — free for one individual creator's own use (including monetized channels), not for teams/companies/client work/paid hosting.
- Auth/API secrets (`BETTER_AUTH_SECRET`, `BACKEND_AUTH_SECRET`, `APP_SETTINGS_ENCRYPTION_KEY`, `REDIS_PASSWORD`) are random values in `~/supoclip/.env` (chmod 600); never committed.

## n8n

Workflow automation (webhooks, cron-style schedules, API-to-API glue). Single container, `n8nio/n8n:latest`, host port 5678, SQLite (no sidecar DB), data in `~/n8n/data` bind-mounted to `/home/node/.n8n` so workflows/credentials survive recreation. Deployed 2026-12-18.

- `N8N_SECURE_COOKIE=false` — required for login over plain HTTP (Tailscale, no TLS).
- Timezone `Asia/Kolkata` via `GENERIC_TIMEZONE` + `TZ`.
- Runs as the image's built-in `node` user (uid 1000) — no `user:` override; `~/n8n/data` was `mkdir`-ed by hand before first boot so it isn't root-owned.
- Footprint: ~500–530 MB at idle. On a 7.6 GiB box that already leans on zram, don't add more fat stacks without retiring something.
- Updates: `cd ~/n8n && docker compose pull && docker compose up -d && docker image prune -f`.
- Execute-logs can grow the SQLite DB; the instance prunes by default (`EXECUTIONS_DATA_PRUNE` on), so no manual job.
- **LLM provider = OpenCode Go** (credential "OpenCode Go", type OpenAI): API key is the Go key (same as `~/supoclip/.env` `OLLAMA_API_KEY`), Base URL `https://opencode.ai/zen/go/v1`, custom header `x-opencode-session` = `n8n-«redacted:secret-source»` (header required by the relay; any stable value works — without it OpenCode answers 400 MissingSessionID, which n8n surfaces as a bare "Unauthorized"). Models go in **By ID** (`glm-5.3-flash`, `deepseek-v4.1-flash`, ...) — the dropdown populates with the full Go catalog through the credential. Verified 2026-12-18: credential test green + an AI Agent run returning a reply through `glm-5.3-flash`. Consumes the same Go usage windows as Hermes and SupoClip.
- UI gotcha: the credential form re-renders when "Add Custom Header" is toggled, and browser automation filling fields by input index silently writes values into the wrong fields — the first save stored mangled data and the connection test read as `ETIMEDOUT`. If a saved credential tests weird, re-enter values by field label and retry before debugging the network.

## Navidrome

Music server over the Subsonic API. Library lives in `~/Music` (6 GB, bind-mounted `:ro`). Clients (Tempo on my phone) hit it directly on the Tailscale IP. Deleted by mistake 2026-12-13 and restored the same night from the same compose file — fresh database, so it rescanned from scratch; playlists/ratings from the old DB are gone.

## Retired 2026-12-13: Jellyfin, the *arr stack, qBittorrent, Glance

Deleted, never touched them: **Jellyfin** (8096, movies — `~/jellyfin` config dir and 2.5 GB image removed; `~/media` and `~/torrents` stay on disk), **Prowlarr** (9696), **Radarr** (7878), **qBittorrent** (8080, `~/torrents` stays on disk), **Glance** (8082, dashboard). Containers, images, and `~/<service>/` config dirs removed; media/download/library dirs kept. BookOrbit's Prowlarr indexer settings (`http://prowlarr:9696`) broke with this — disable them in the BookOrbit UI. On 2026-12-18 the remaining ~7.3 GB of movies in `~/media/movies` were deleted too (space for SupoClip).

## BookOrbit

Books + manga reader on host port **3001** — port 3000 is taken by the WhatsApp bridge. Postgres with the pgvector image as its database, plus a read-aloud worker (Kokoro TTS, CPU-only) on a private compose network. Its indexer/download-client credentials refuse to save without `BOOK_REQUEST_ENCRYPTION_KEY` set.

Manga lives in `~/manga`, books in `~/Books` / `~/Calibre Library`, all bind-mounted read-only into the container.

## Tor hidden service (.onion)

A static site served over a v3 `.onion` address — the only service on this box that's reachable from the public internet, and it's anonymous by construction: Tor rendezvous means no IP, no port, no cert, no domain registrar. Lives in `~/onion`:

- **tor** — custom build (`FROM alpine:3.25`, `apk add tor`), runs as uid 1000 with `DataDirectory /var/lib/tor` bind-mounted from `./keys` on the host, so the onion identity key (`hs_ed25519_secret_key`) survives container recreation and `docker compose down && up` yields the same address. `SocksPort` binds `0.0.0.0` inside the container but is published to the host on `127.0.0.1:9050` only — a localhost SOCKS port for curl verification, not the site itself.
- **nginx** — `nginx:alpine`, serves `~/Projects/Site-backup/out` (bind-mounted `:ro`, relative path `../Projects/Site-backup/out` from `~/onion`) with `server_tokens off`. That is the built output of the Site-backup repo (`python3 build.py` generates it). Update workflow is `cd ~/Projects/Site-backup && git pull && python3 build.py --check && docker restart onion-nginx`. The restart is required, not optional: build.py deletes and recreates `out/` (`shutil.rmtree`), which orphans the container's bind mount and nginx 403s until the mount re-resolves on restart. `Site-backup/keys/` (API keys) is never mounted.
- The hidden service points at `nginx:80` over the compose network (`HiddenServicePort 80 nginx:80`), so the web server is only reachable from inside the Tor network or the compose network — it publishes no host port.

The generated address lives in `~/onion/keys/hs/hostname`. Per the no-addresses rule of this repo it is not written anywhere public.

**First-boot gotcha:** the very first descriptor publish can silently fail (no error at notice log level) if it races keygen/first bootstrap — the site then 120-second-hangs instead of answering. `docker restart onion-tor` forces a republish and it comes up. Verify every boot with:

```
curl -s --socks5-hostname 127.0.0.1:9050 http://<onion>/
```

(known-onion control test: fetching DuckDuckGo's `.onion` through the same port proves the SOCKS/onion client side works before blaming the hidden service.)

## Retired 2026-12-18: Immich

Removed to free RAM (~0.65 GB) and the 29 GB disk for SupoClip. Data was archived first to `~/backups/immich-20261218-094021/` — `immich-data.tar.gz` (518 MB) + `immich-config.tar.gz` (190 MB), gzip-verified; the library was only a handful of photos. Containers, images (`immich-server`, `postgres:14-vectorchord`, `valkey:9`), `~/immich` and `/mnt/immich` contents are gone. No photo backup server remains on the box.

## Not containerized

- **WhatsApp bridge** — Node process on `localhost:3000`, self-chat mode, backed by a Hermes agent running as a user service (`hermes-gateway.service`). This is how the server talks to my phone: power-loss alerts, agent chat, anything I want pushed to me.
- **Hermes agent** — local LLM agent on the box itself. It maintains the vault, runs maintenance checks, and documented this very repo.

## Secrets handling

Every stack pulls credentials from a `.env` next to its compose file (chmod 600). Nothing is secret-baked into compose files, nothing is committed here. See `compose/*.env.example` for the variable names each stack expects.
