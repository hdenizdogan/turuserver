# 🏠 Home Media Server Stack

A self-hosted media server stack running on Docker, with three independent access paths:

- **Caddy** (via the `caddy-cloudflare` image) — **local access only**. Acts as a reverse proxy using the Cloudflare DNS-01 challenge for wildcard TLS certificates, resolved through local DNS. Never exposes services to the internet on its own.
- **Cloudflared** — **public access only**. Runs the Cloudflare Tunnel independently of Caddy, routing traffic from the internet directly to services by host:port, configured entirely in the Cloudflare dashboard.
- **TSDProxy** — **both local and public access**. Exposes select services as Tailscale nodes, reachable on your private tailnet; for services with `tsdproxy.funnel: true` (currently only **Octo**, published as the `navidrome` node), it also publishes them to the public internet via Tailscale Funnel.

---

## 📦 Stack Overview

| Service | Description | Port |
|---|---|---|
| [Jellyfin](#jellyfin) | Media server (movies, shows, music) | `8096` (host network) |
| [Jellystat](#jellystat) | Jellyfin statistics dashboard | `3000` |
| [Jellystat DB](#jellystat) | PostgreSQL 15 backend for Jellystat | `5432` (internal) |
| [Sonarr](#sonarr--radarr--lidarr--bazarr--prowlarr) | TV show management | `8989` |
| [Radarr](#sonarr--radarr--lidarr--bazarr--prowlarr) | Movie management | `7878` |
| [Lidarr](#sonarr--radarr--lidarr--bazarr--prowlarr) | Music management | `8686` |
| [Bazarr](#sonarr--radarr--lidarr--bazarr--prowlarr) | Subtitle management | `6767` |
| [Prowlarr](#sonarr--radarr--lidarr--bazarr--prowlarr) | Indexer manager | `9696` (internal) |
| [qBittorrent](#qbittorrent) | Torrent client | `8080` (internal) |
| [Seerr](#seerr) | Media request manager | `5055` |
| [Navidrome](#navidrome) | Music streaming server | `4533` (internal) |
| [Octo](#octo--octo-sonic--yt-dlp-shim) | Subsonic proxy in front of Navidrome (streaming, discovery, Lidarr hearts) | `8080` (internal) |
| [Octo Sonic](#octo--octo-sonic--yt-dlp-shim) | Audio-similarity analysis for Octo's "sounds alike" radio | `8080` (internal) |
| [yt-dlp Shim](#octo--octo-sonic--yt-dlp-shim) | YouTube search/stream backend for Octo | `8080` (internal) |
| [Lidatube](#lidatube) | YouTube → Lidarr downloader | `5000` (internal) |
| [Metube](#metube) | YouTube downloader UI | `8081` (internal) |
| [Nextcloud](#nextcloud) | Self-hosted cloud storage | `80` (internal) |
| [Unmanic](#unmanic) | Media transcoding pipeline | `8888` (internal) |
| [BentoPDF](#bentopdf) | PDF tools | `8080` (internal) |
| [VERT](#vert) | File converter | `80` (internal) |
| [Immich](#immich) | Photo/video backup (server, ML, Postgres, Valkey) | `2283` (internal) |
| [Portainer](#portainer) | Docker management UI | `9000` (internal) |
| [Dashdot](#dashdot) | Server stats dashboard | `3001` (internal) |
| [Flaresolverr](#flaresolverr) | Cloudflare bypass for indexers | `8191` (internal) |
| [Watchtower](#watchtower) | Automatic container updates | — |
| [Cloudflared](#cloudflared) | Cloudflare Tunnel | — |
| [TSDProxy](#tsdproxy) | Tailscale reverse proxy | `8080` (internal) |
| [Caddy](#caddy) | Reverse proxy with TLS (`caddy-cloudflare`) | `80`, `443` |

Only Caddy (`80`/`443`), Jellystat, Sonarr, Radarr, Lidarr, Bazarr and Seerr publish host ports; Jellyfin is reachable on the host at `8096` because it uses host networking. Everything else is reachable only through Caddy, Cloudflared or TSDProxy.

> The following services are currently **commented out** in `docker-compose.yml`: AdGuard, Arcane, Beszel (+ agent), standalone Caddy, Feishin, Glances, Holyarrs, Home Assistant, Homepage, Homarr, Lingarr, LibreTranslate, Meilisearch, Navidrome Import, Nextcloud AIO, NextExplorer, Nginx, NPM, Octo Fiesta, Sharkord, Slskd, Soulsync, Speedtest, Stirling PDF, Subgen, Synapse, Tailscale, Tdarr, Tracearr (+ Timescale/Redis), Wizarr and the older `imagegenius/immich` image. Caddy still carries route definitions for many of them — see [Notes](#-notes).

---

## 🗂️ Directory Structure

```
.
├── docker-compose.yml
├── Caddyfile               # Caddy config
└── .env                    # Environment variables (see below)
```

Media and config are stored on the host:

```
/mnt/
├── docker/                 # Container config/data volumes
│   ├── jellyfin/
│   │   ├── jellyfin_config/
│   │   └── jellyfin_cache/
│   ├── jellystat/
│   │   ├── jellystat-backup-data/
│   │   └── jellystat-db/postgres-data/
│   ├── sonarr/
│   ├── radarr/
│   ├── lidarr/
│   ├── bazarr/
│   ├── prowlarr/
│   ├── qbittorrent/config/
│   ├── seerr/config/
│   ├── lidatube/
│   ├── navidrome/
│   ├── octo/config/
│   ├── yt-dlp-shim/
│   │   ├── ytdlp-cache/
│   │   ├── ytshim-cache/
│   │   └── ytdlp-bin/
│   ├── nextcloud/
│   ├── immich/
│   │   ├── postgres/
│   │   └── immich_machine_learning/cache/
│   ├── flaresolverr/
│   ├── portainer_data/
│   ├── unmanic/
│   ├── tsdproxy/
│   │   ├── config/
│   │   └── data/
│   └── caddy-cloudflare/
│       └── caddy_data/
├── media/                  # Media library
│   ├── Music/
│   ├── Shows/
│   ├── Movies/
│   ├── downloads/
│   ├── staging/
│   ├── Manual Download/
│   └── octo-prefetch/
├── immichdata/             # Immich media uploads
└── nextclouddata/          # Nextcloud user data
```

---

## ⚙️ Environment Variables

Create a `.env` file in the same directory as `docker-compose.yml`:

```env
# General
TZ=Europe/Istanbul
PUID=1000
PGID=1000
HOSTNAME=your-hostname

# Cloudflare
CLOUDFLARE_API_TOKEN=your_cloudflare_api_token
TUNNEL_TOKEN=your_cloudflare_tunnel_token
DOMAIN=yourdomain.com
OLDDOMAIN=youroldomain.com   # Legacy Tailscale domain (still passed to Caddy)

# Jellystat DB
JELLYSTATDB_POSTGRES_USER=jellystat
JELLYSTATDB_POSTGRES_PASSWORD=strongpassword
JELLYSTATDB_POSTGRES_IP=jellystat-db
JELLYSTATDB_POSTGRES_PORT=5432
JELLYSTAT_JWT_SECRET=your_jwt_secret

# Immich
DB_PASSWORD=strongpassword
DB_USERNAME=postgres
DB_DATABASE_NAME=immich

# Lidatube / Octo (link to your Lidarr instance)
LIDARR_ADDRESS=http://lidarr:8686
LIDARR_API_KEY=your_lidarr_api_key

# Navidrome (also reused by Octo for Last.fm discovery)
ND_LASTFM_APIKEY=your_lastfm_api_key
ND_LASTFM_SECRET=your_lastfm_secret

# Octo
SUBSONIC_ADMIN_USERNAME=your_navidrome_admin_user
SUBSONIC_ADMIN_PASSWORD=your_navidrome_admin_password
SLSKD_USERNAME=your_slskd_username          # only used if Slskd is re-enabled
SLSKD_SLSK_PASSWORD=your_slskd_password     # only used if Slskd is re-enabled

# Octo Sonic (optional: user the analyser runs as; defaults to 65534:65534)
# SONIC_USER=1000:1000

# Watchtower notifications (optional, e.g. ntfy/Gotify URL)
WATCHTOWER_NOTIFICATION_URL=
```

> Note: variables for services that are currently commented out (`BESZEL_*`, `SLSKD_API_KEY`, `SPOTIFY_CLIENT_*`, `CALLBACK_URI`, `SECRET_ENCRYPTION_KEY`, `MEILI_MASTER_KEY`, `ARCANE_ENCRYPTION_KEY`, `TIMESCALE_DB_PASSWORD`, `JWT_SECRET`, `COOKIE_SECRET`, `DEEZER_ARL`, `SUBSONIC_URL`, etc.) are not needed unless you re-enable the corresponding services. The Immich storage paths are hardcoded in the compose file, so `UPLOAD_LOCATION` and `DB_DATA_LOCATION` are no longer used.

---

## 🌐 Networking

Services communicate via Docker's default bridge network. A few exceptions:

- **Jellyfin** uses `network_mode: host`, so it's reachable directly on the host at port `8096` (Caddy proxies it via `172.17.0.1:8096`).
- **Cockpit** (host service, not Docker) is proxied via `172.17.0.1:9090` (Docker host gateway IP).
- **Cloudflared** is **public-access only** and runs independently of Caddy. It uses simple routing rules in the Cloudflare Tunnel dashboard to forward public internet traffic directly to individual services by port.
- **TSDProxy** provides **both local and public access** for selected services, identified via `tsdproxy.*` labels. Currently only **Octo** carries active labels (`tsdproxy.name: navidrome`, `tsdproxy.container_port: 8080`, `tsdproxy.funnel: true`), so the `navidrome` Tailscale node points at Octo rather than directly at Navidrome, and is also published to the public internet via Tailscale Funnel. The labels on Jellyfin and Navidrome are commented out. TSDProxy publishes no host port of its own; its admin UI is reachable through Caddy at `tsdproxy.yourdomain.com` (local access only).
- **Caddy** (`caddy-cloudflare`) is **local-access only** — it resolves subdomains via local DNS and is not connected to the Cloudflare Tunnel, so nothing routed through it is exposed to the public internet by Caddy itself.

---

## 🔒 TLS & Reverse Proxy (Caddy)

Caddy handles HTTPS for **local access only** using a **wildcard certificate** for `*.yourdomain.com` obtained via the Cloudflare DNS-01 ACME challenge. Your local DNS resolver (e.g. router or AdGuard) points `*.yourdomain.com` to the server's local IP, so all subdomain traffic is resolved and terminated locally by Caddy — this path is never exposed to the internet.

```
Local DNS (*.yourdomain.com → server LAN IP) → Caddy → Services   [local only]
```

The Cloudflare Tunnel runs **separately** and handles **public access only**. It's configured in the Cloudflare dashboard with simple routing rules pointing directly to services by port, and does not go through Caddy.

```
Cloudflare Tunnel → Cloudflared container → Service (by host:port)   [public only]
```

TSDProxy sits outside both of these paths and covers **both** local and public access for the services it's enabled on (currently Octo):

```
Tailscale tailnet → TSDProxy → Octo                            [local]
Tailscale Funnel (public) → TSDProxy → Octo                    [public, only where tsdproxy.funnel: true]
```

Caddy loads its config from **`./Caddyfile`**. There is no active global options block (the HTTP/3-disable and debug-logging test block is commented out). Certificate issuance is driven by a wildcard anchor block, which obtains and maintains `*.{$DOMAIN}` via Cloudflare DNS-01; the individual subdomain blocks below reuse that wildcard certificate:

```caddy
*.{$DOMAIN} {
    tls {
        dns cloudflare {$CLOUDFLARE_API_TOKEN}
    }
    respond 404
}
```

A reusable `(proxy)` snippet (`reverse_proxy {args[0]}`) is also defined, but it is currently only referenced by commented-out Tailscale-domain blocks.

### Local subdomains

All blocks use `reverse_proxy` directly. Any subdomain without a block falls through to the wildcard anchor and returns `404`.

| Subdomain | Proxied To | Status |
|---|---|---|
| `adguard.yourdomain.com` | `adguard:80` | service commented out |
| `arcane.yourdomain.com` | `arcane:3552` | service commented out |
| `bazarr.yourdomain.com` | `bazarr:6767` | active |
| `beszel.yourdomain.com` | `beszel:8090` | service commented out |
| `cockpit.yourdomain.com` | `172.17.0.1:9090` | host service |
| `convert.yourdomain.com` | `vert:80` | active |
| `dash.yourdomain.com` | `dash:3001` | active |
| `feishin.yourdomain.com` | `feishin:9180` | service commented out |
| `filebrowser.yourdomain.com` | `filebrowser:80` | no compose service |
| `holyarrs.yourdomain.com` | `holyarrs:6262` | service commented out |
| `immich.yourdomain.com` | `immich:2283` | active |
| `jellyfin.yourdomain.com` | `172.17.0.1:8096` | active |
| `jellystat.yourdomain.com` | `jellystat:3000` | active |
| `lidarr.yourdomain.com` | `lidarr:8686` | active |
| `lidatube.yourdomain.com` | `lidatube:5000` | active |
| `lingarr.yourdomain.com` | `lingarr:9876` | service commented out |
| `metube.yourdomain.com` | `metube:8081` | active |
| `navidrome.yourdomain.com` | `octo:8080` | active (via Octo) |
| `navidrome2.yourdomain.com` | `navidrome:4533` | active (direct to Navidrome) |
| `nextcloud.yourdomain.com` | `nextcloud:80` | active |
| `nextexplorer.yourdomain.com` | `nextexplorer:3000` | service commented out |
| `pdf.yourdomain.com` | `bentopdf:8080` | active |
| `portainer.yourdomain.com` | `portainer:9000` | active |
| `prowlarr.yourdomain.com` | `prowlarr:9696` | active |
| `qbittorrent.yourdomain.com` | `qbittorrent:8080` | active |
| `radarr.yourdomain.com` | `radarr:7878` | active |
| `seerr.yourdomain.com` | `seerr:5055` | active |
| `sharkord.yourdomain.com` | `sharkord:4991` (uses `encode gzip`) | service commented out |
| `slskd.yourdomain.com` | `slskd:5030` | service commented out |
| `sonarr.yourdomain.com` | `sonarr:8989` | active |
| `soulsync.yourdomain.com` | `soulsync:8008` | service commented out |
| `speedtest.yourdomain.com` | `speedtest:80` | service commented out |
| `stirling.yourdomain.com` | `stirling:8080` | service commented out |
| `synapse.yourdomain.com` | `synapse:8008` | service commented out |
| `tracearr.yourdomain.com` | `tracearr:3020` | service commented out |
| `tsdproxy.yourdomain.com` | `tsdproxy:8080` | active |
| `unmanic.yourdomain.com` | `unmanic:8888` | active |
| `wizarr.yourdomain.com` | `wizarr:5690` | service commented out |

`pdf.yourdomain.com` (BentoPDF) and `convert.yourdomain.com` (VERT) are routed through Caddy directly — neither exposes a host port, so these Caddy routes are the only way to reach them. Octo Sonic and the yt-dlp shim have no Caddy route; they're only used internally by Octo.

### Tailscale domain (`$OLDDOMAIN`)

The legacy Tailscale-domain setup is **currently disabled**. The `(tailscale_tls)` snippet and the `jellyfin.OLDDOMAIN` / `navidrome.OLDDOMAIN` blocks in the Caddyfile are all commented out. The only active rule is the HTTP → HTTPS redirect:

```caddy
http://*.{$OLDDOMAIN} {
    redir https://{host}{uri} permanent
}
```

The compose file still passes `OLDDOMAIN` to Caddy and mounts `/mnt/docker/tsdproxy/data/default` at `/certs:ro`, so re-enabling those blocks only requires uncommenting them in the Caddyfile. Tailscale access to Octo (as the `navidrome` node) now goes through TSDProxy directly.

---

## 🚀 Getting Started

### Prerequisites

- Docker & Docker Compose
- A domain managed by Cloudflare
- A Cloudflare API token with `Zone:DNS:Edit` permissions
- A Cloudflare Tunnel token
- An Intel iGPU exposed at `/dev/dri` (used by Jellyfin, Unmanic, Immich and Immich ML)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/hdenizdogan/turuserver.git
   cd turuserver/
   ```

2. **Create required directories**
   ```bash
   sudo mkdir -p /mnt/docker /mnt/immichdata /mnt/nextclouddata \
     /mnt/media/{Music,Shows,Movies,downloads,staging,octo-prefetch} \
     "/mnt/media/Manual Download"
   ```

3. **Create the `.env` file** (see [Environment Variables](#️-environment-variables) above)

4. **Create the Cloudflare Tunnel** in the Cloudflare dashboard and copy the tunnel token to `.env`

5. **Start the stack**
   ```bash
   docker compose up -d --remove-orphans
   ```

---

## 🔧 Service Details

### Jellyfin
Media server with hardware transcoding via `/dev/dri` (Intel QSV / VAAPI). Runs with `network_mode: host` so Caddy can proxy it at `172.17.0.1:8096`. The `/mnt/media` library is mounted at `/media`. The TSDProxy labels are currently commented out, so it is no longer exposed via Tailscale/Funnel.

### Jellystat
Statistics and history dashboard for Jellyfin, backed by a dedicated PostgreSQL 15.2 container (`jellystat-db`, data in `/mnt/docker/jellystat/jellystat-db/postgres-data`). Backups are stored in `/mnt/docker/jellystat/jellystat-backup-data`. It publishes host port `3000` and is also reachable via Caddy at `jellystat.yourdomain.com`.

### Sonarr / Radarr / Lidarr / Bazarr / Prowlarr
The standard *arr stack for automated media management. Sonarr, Radarr and Lidarr mount their library folders (`/mnt/media/Shows`, `/mnt/media/Movies`, `/mnt/media/Music`), plus `/mnt/media/downloads` and `/mnt/media/Manual Download`. Lidarr additionally mounts `/mnt/media/staging`. Bazarr mounts all of `/mnt/media`. Sonarr, Radarr, Lidarr and Bazarr publish their web UI ports to the host; Prowlarr is internal only.

### qBittorrent
Torrent client with its web UI on `WEBUI_PORT=8080`. No host port is published — access via Caddy (`qbittorrent.yourdomain.com`). Downloads go to `/mnt/media/downloads`, with `/mnt/media/Manual Download` also mounted.

### Seerr
Media request and discovery tool. Connects to Jellyfin and the *arr stack. Publishes host port `5055`.

### Navidrome
Self-hosted music streaming server with Last.fm scrobbling, extended lyrics support (embedded, `.lrc`, `.ttml`, etc.), 30-day sessions and `ND_BASEURL=https://navidrome.${DOMAIN}`. Publishes no host port; it's reachable directly at `navidrome2.yourdomain.com`, and via Octo at `navidrome.yourdomain.com`.

### Octo / Octo Sonic / yt-dlp Shim
A Subsonic-compatible layer that sits in front of Navidrome:

- **Octo** proxies Navidrome (`Subsonic__Url=http://navidrome:4533`) and adds streaming-only discovery (playing never downloads), "hearts" that request albums in Lidarr, Last.fm-powered discovery/radio, lyric fetching, and optional Soulseek integration. It is the service published through TSDProxy and Tailscale Funnel, and the target of `navidrome.yourdomain.com`.
- **Octo Sonic** analyses the music library (read-only mount, `ANALYSE_CONCURRENCY=1`, 1 CPU / 2 GB limit) to power the "sounds alike" radio. It runs hardened: read-only root filesystem, all capabilities dropped, `no-new-privileges`, and a non-root user (`SONIC_USER`, default `65534:65534`).
- **yt-dlp Shim** provides YouTube search/stream resolution to Octo (`YouTube__ShimUrl=http://yt-dlp-shim:8080`), with persistent yt-dlp binary and caches under `/mnt/docker/yt-dlp-shim`.

> Octo is configured with Soulseek settings pointing at `slskd:5030`, but Slskd is currently commented out, so Soulseek features will not work until it's re-enabled.

### Lidatube
Downloads music from YouTube and imports to Lidarr automatically (`attempt_lidarr_import=True`), using `LIDARR_ADDRESS` and `LIDARR_API_KEY` to talk to the Lidarr container. Syncs on a schedule (`sync_schedule=7,20`).

### Metube
Web UI for downloading videos/audio via yt-dlp. Uses a `tmpfs` mount for `/downloads`; no host port is published.

### Nextcloud
Self-hosted cloud storage using SQLite (no separate database container). Trusted domain is `nextcloud.${DOMAIN}`. User data is stored at `/mnt/nextclouddata`.

### Unmanic
File transcoding pipeline with hardware acceleration support via `/dev/dri`. Library is `/mnt/media`.

### BentoPDF
Self-hosted PDF toolkit (`bentopdf-simple` build). Publishes no host port; reachable via Caddy at `pdf.yourdomain.com → bentopdf:8080`.

### VERT
Self-hosted file converter. Publishes no host port; reachable via Caddy at `convert.yourdomain.com → vert:80`.

### Immich
Self-hosted photo and video backup. Uses:
- **Immich server** (`immich-server:v3`) with `/dev/dri` access and data in `/mnt/immichdata`
- **Immich machine learning** (`v3-openvino`) for Intel hardware-accelerated ML, with its model cache in `/mnt/docker/immich/immich_machine_learning/cache`
- **VectorChord** PostgreSQL image (`immich_postgres`) for efficient vector search
- **Valkey** (Redis fork, `immich_redis`) for caching

### Portainer
Docker management UI. Mounts the Docker socket for full container control.

### Dashdot
Real-time server stats dashboard. Runs privileged with the host filesystem mounted read-only for accurate disk/network metrics. Displays OS, CPU, storage, RAM, and network with temperatures and percentages enabled.

### Flaresolverr
Cloudflare bypass proxy used by Prowlarr to access protected torrent indexers.

### TSDProxy
Tailscale reverse proxy that automatically exposes labelled containers as Tailscale nodes. Currently only Octo is enabled (as the `navidrome` node, with Tailscale Funnel on). Publishes no host port; reachable via Caddy at `tsdproxy.yourdomain.com`. Its data directory also holds the certificates mounted into Caddy at `/certs`.

### Watchtower
Automatically updates all containers daily at 04:00. Configured with:
- `--cleanup` — removes old images after update
- `--no-startup-message` — suppresses the initial notification
- `--include-restarting` — also updates containers that are restarting

### Cloudflared
Runs the Cloudflare Tunnel client. Routing rules are configured in the Cloudflare dashboard and point directly to services by host and port — independent of Caddy.

### Caddy
Local reverse proxy with automatic wildcard TLS via Cloudflare DNS-01, using the `caddy-cloudflare` image (Caddy built with the Cloudflare DNS plugin). Config is loaded from `./Caddyfile`. Resolves subdomains via local DNS — not connected to the Cloudflare Tunnel. TSDProxy certificates are mounted read-only at `/certs`.

---

## 🛠️ Useful Commands

```bash
# Start all services
docker compose up -d

# Stop all services
docker compose down

# View logs for a specific service
docker compose logs -f sonarr

# Pull latest images and recreate containers
docker compose pull && docker compose up -d --remove-orphans

# Reload the Caddyfile without restarting the container
docker exec caddy-cloudflare caddy reload --config /etc/caddy/Caddyfile
```

---

## 📝 Notes

- **Commented-out services** are listed in the [Stack Overview](#-stack-overview). The Caddyfile still carries routes for many of them (adguard, arcane, beszel, feishin, filebrowser, holyarrs, lingarr, nextexplorer, sharkord, slskd, soulsync, speedtest, stirling, synapse, tracearr, wizarr), so those subdomains will fail to connect until the matching compose service is uncommented. `filebrowser` has no compose service at all. The `homepage` route has been removed from the Caddyfile.
- **Navidrome has two routes**: `navidrome.yourdomain.com` goes through Octo, while `navidrome2.yourdomain.com` goes straight to Navidrome — useful as a fallback if Octo is down.
- **Octo ↔ Slskd**: Octo's Soulseek environment variables reference a Slskd instance that is currently disabled.
- **Immich** now runs as separate `immich-server`, `immich-machine-learning`, Postgres and Valkey containers. The previous `imagegenius/immich` all-in-one block is commented out, and `hwaccel.ml.yml` is no longer used (devices are set directly in the compose file).
- **Cockpit** (Ubuntu server web UI) is proxied through Caddy at `cockpit.yourdomain.com → 172.17.0.1:9090`. Make sure Cockpit allows the proxied domain in `/etc/cockpit/cockpit.conf`.
- **Watchtower** is pinned to `nickfedor/watchtower` (a maintained fork of `containrrr/watchtower`).
- Caddy does not hot-reload the Caddyfile on its own — after editing it, run the reload command shown in [Useful Commands](#️-useful-commands) instead of restarting the container.