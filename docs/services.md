# Services

Every service is a Docker container in its own `~/<service>/` directory with its own `docker-compose.yml`. Compose plugin, one stack per app, host bind-mounts for anything that must survive container recreation.

## Port map

| Port | Service |
|---|---|
| 2283 | Immich |
| 8096 | Jellyfin |
| 3001 | BookOrbit |
| 3000 | **not free** — WhatsApp bridge (localhost only) |
| 9050 | **not free** — onion-tor SOCKS, published on `127.0.0.1` only (curl verification of the hidden service) |

All WebUIs publish on `0.0.0.0` but the only routable path to them is Tailscale — no router port-forwards exist. The one public-facing thing is the Tor hidden service below, which needs no port forward at all.

## Immich

- Server + valkey + postgres (pinned `14-vectorchord` image) under compose, photos on `/mnt/immich`.
- **Machine learning is entirely disabled** via `IMMICH_MACHINE_LEARNING_ENABLED: 'false'` — 8 GB RAM can't carry smart search / face recognition / OCR, and half of Immich's value is the plain backup and timeline anyway. This is the deliberate trade.
- Update policy: **never blind-pull.** Immich has breaking changes between releases and its postgres sidecar is pinned per release. Copy tags out of the new release's compose file first. Other stacks are safe to pull-blind.
- The sidecar images are never bumped for fun — major Postgres upgrades are manual pg_upgrade work.

## Jellyfin

Movie/media server on **8096**, official `jellyfin/jellyfin` image run with `user: 1000:1000` (the official image manages its own uid, no PUID/PGID envs). Config and cache live in `~/jellyfin/{config,cache}`, both user-owned so the database survives container recreation.

Media is bind-mounted **read-only**: `~/media` (`/media`) and `~/torrents` (`/torrents`). Since the mounts are `:ro`, Jellyfin writes all metadata/NFO/trickplay to `/config` instead of next to the files, which is the behavior I want anyway. No hardware acceleration — transcoding is CPU-only ffmpeg, fine on the i5 for one stream.

Setup was done through the web wizard (v12 dropped the `/Startup/*` user-creation API): admin account `narla`, two libraries — **Movies** (`/media/movies`, type movies) and **Torrents** (`/torrents`, mixed). New files land in `~/torrents` or `~/media` manually (no automation — the *arr stack was deleted 2026-12-13).

No DLNA/host networking — published port only, everything reaches it over Tailscale with the raw IP.

## Retired 2026-12-13: Navidrome, the *arr stack, qBittorrent, Glance

Deleted, never touched them: **Navidrome** (4533, music — `~/Music` stays on disk), **Prowlarr** (9696), **Radarr** (7878), **qBittorrent** (8080, `~/torrents` stays on disk), **Glance** (8082, dashboard). Containers, images, and `~/<service>/` config dirs removed; media/download/library dirs kept. BookOrbit's Prowlarr indexer settings (`http://prowlarr:9696`) broke with this — disable them in the BookOrbit UI.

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

## Not containerized

- **WhatsApp bridge** — Node process on `localhost:3000`, self-chat mode, backed by a Hermes agent running as a user service (`hermes-gateway.service`). This is how the server talks to my phone: power-loss alerts, agent chat, anything I want pushed to me.
- **Hermes agent** — local LLM agent on the box itself. It maintains the vault, runs maintenance checks, and documented this very repo.

## Secrets handling

Every stack pulls credentials from a `.env` next to its compose file (chmod 600), generated from an even-more-private source file for Immich. Nothing is baked into compose files, nothing is committed here. See `compose/*.env.example` for the variable names each stack expects.
