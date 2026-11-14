# Media Stack Template

Portable Docker template for `qBittorrent`, `Prowlarr`, `Radarr`, `Sonarr`, and `Jellyseerr` on macOS and Windows.

`Plex` is intentionally not part of this Compose stack. The recommended setup is:

- `Plex` installed natively on the host machine.
- The rest of the media stack running in Docker Desktop.

This repository is a clean template. It does not include application state, databases, credentials, downloads, or media files.

## Services

- `qBittorrent`: torrent client
- `Prowlarr`: indexer manager
- `Radarr`: movie automation
- `Sonarr`: TV automation
- `Jellyseerr`: request management UI
- `FlareSolverr`: optional, disabled by default

## Why Plex Stays Outside Docker

- Better host integration on macOS and Windows
- Fewer issues with local libraries and network discovery
- Simpler Smart TV playback path
- Easier hardware transcoding setup

## Prerequisites

- Docker Desktop for macOS or Windows
- Plex Media Server installed on the host if you want local streaming

## Project Layout

```text
.
├── compose.yaml
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── config/
└── storage/
    ├── downloads/
    │   ├── complete/
    │   └── incomplete/
    └── media/
        ├── movies/
        └── series/
```

## Quick Start

1. Clone the repository.
2. Create `.env` from `.env.example`.
3. Adjust ports, timezone, or network binding in `.env` if needed.
4. Create the runtime directories:

macOS:

```bash
mkdir -p config/{qbittorrent,prowlarr,radarr,sonarr,jellyseerr}
mkdir -p storage/downloads/{complete,incomplete} storage/media/{movies,series}
```

Windows PowerShell:

```powershell
@("config/qbittorrent", "config/prowlarr", "config/radarr", "config/sonarr", "config/jellyseerr", "storage/downloads/complete", "storage/downloads/incomplete", "storage/media/movies", "storage/media/series") | ForEach-Object { New-Item -ItemType Directory -Force $_ | Out-Null }
```

5. Start the stack:

macOS:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

```bash
docker compose up -d
```

6. Open the web UIs (localhost by default):

- qBittorrent: `http://localhost:8080`
- Prowlarr: `http://localhost:9696`
- Radarr: `http://localhost:7878`
- Sonarr: `http://localhost:8989`
- Jellyseerr: `http://localhost:5055`

## Optional FlareSolverr

FlareSolverr is disabled by default. Start it only if you explicitly need it.

```bash
docker compose --profile flaresolverr up -d
```

It will be available on `http://localhost:8191`.

## First-Time Configuration

1. Open qBittorrent and finish the initial login.

On first boot, LinuxServer's qBittorrent image generates a temporary admin password. Retrieve it with:

```bash
docker compose logs qbittorrent
```

2. In qBittorrent, set:

- default save path: `/data/downloads/complete`
- temp path: `/data/downloads/incomplete`
- category `movies`: `/data/downloads/complete/movies`
- category `series`: `/data/downloads/complete/series`

3. In Radarr:

- root folder: `/data/media/movies`
- download client host: `qbittorrent`
- download client port: `8080`
- completed downloads are visible at `/data/downloads`

4. In Sonarr:

- root folder: `/data/media/series`
- download client host: `qbittorrent`
- download client port: `8080`
- completed downloads are visible at `/data/downloads`

5. In Radarr and Sonarr, enable **Use Hardlinks instead of Copy** in Media Management. Keep downloads and media on the same filesystem. The three containers share one `/data` mount so imports can hardlink completed files into the library while the torrent continues seeding. If hardlinks are unsupported by the host filesystem, the apps fall back to copying.

6. In Prowlarr, connect applications using Docker service names:

- Radarr URL: `http://radarr:7878`
- Sonarr URL: `http://sonarr:8989`

7. In Jellyseerr, connect:

- Radarr URL: `http://radarr:7878`
- Sonarr URL: `http://sonarr:8989`
- Plex base URL: `http://host.docker.internal:32400`

If `host.docker.internal` does not work in your environment, use the host machine LAN IP instead.

## Plex on the Host

Recommended Plex library locations if you keep everything inside this repository:

- movies: `storage/media/movies`
- series: `storage/media/series`

On macOS or Windows, point Plex to the host paths for those folders.

For Smart TV playback:

- keep the TV and host on the same network
- sign in to the same Plex account
- allow Plex through the host firewall if needed

## Notes

- This template uses relative bind mounts so the stack can be cloned anywhere.
- `PUID` and `PGID` are intentionally omitted for better portability across Docker Desktop.
- Web interfaces bind to `127.0.0.1` by default. Set `WEB_BIND_IP` in `.env` only if you intentionally need remote access; protect exposed interfaces with a firewall or authenticated reverse proxy.
- qBittorrent's peer port binds to all host interfaces by default so peers can connect. Restrict it in `.env` or your host firewall if needed.
- Keep the shared `/data` mount intact. Mounting downloads and media as separate container paths can prevent hardlinks.
- Images are pinned by digest for reproducibility.

## Updating Images

Image digests are pinned on purpose. To update later:

1. Choose the new image versions you want.
2. Replace the digests in `compose.yaml`.
3. Run `docker compose pull`.
4. Restart the stack.

## What This Repo Does Not Store

- Plex configuration
- app databases
- API keys
- passwords
- downloads
- media libraries

That keeps the repository safe to publish and easy to reuse.
