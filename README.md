# Media Stack Template

Docker Compose template for qBittorrent, Prowlarr, Radarr, Sonarr, and Seerr (formerly Jellyseerr). The steps below target macOS and Windows with Docker Desktop. Plex runs on the host and is optional.

The repository contains no application settings, credentials, downloads, or media. Those are created locally and ignored by Git.

## Install

### 1. Install Docker and clone the repository

Install Docker Desktop, start it, then clone this repository and open a terminal in the cloned folder:

```bash
git clone https://github.com/davidortegadiazdev-afk/media-stack-template.git
cd media-stack-template
```

The cloned folder is the project root. Run the commands below from it: Compose creates and uses `config/` and `storage/` inside this folder; it does not mount folders from its parent.

`compose.yaml` is the shared service definition. Docker Compose also loads an optional local `compose.override.yaml` for machine-specific changes; do not put duplicate service definitions there or commit personal overrides.

### 2. Create your local environment file

macOS:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

The defaults suit Docker Desktop on macOS and Windows. On Linux, set `PUID` and `PGID` in `.env` to the IDs of the user that should own the files. Edit `.env` to change the timezone or ports. Web interfaces bind to `127.0.0.1` by default; keep this setting unless you have a specific, secured remote-access setup.

### 3. Create the folders used by the containers

Run the command for your operating system from the repository folder.

macOS:

```bash
mkdir -p config/{qbittorrent,prowlarr,radarr,sonarr,seerr}
mkdir -p storage/downloads/{complete/movies,complete/series,incomplete}
mkdir -p storage/media/{movies,series}
```

Windows PowerShell:

```powershell
@("config/qbittorrent", "config/prowlarr", "config/radarr", "config/sonarr", "config/seerr", "storage/downloads/complete/movies", "storage/downloads/complete/series", "storage/downloads/incomplete", "storage/media/movies", "storage/media/series") | ForEach-Object { New-Item -ItemType Directory -Force $_ | Out-Null }
```

### 4. Start the stack

```bash
docker compose up -d
docker compose ps
```

Open the local web interfaces:

| App | URL |
| --- | --- |
| qBittorrent | <http://localhost:8080> |
| Prowlarr | <http://localhost:9696> |
| Radarr | <http://localhost:7878> |
| Sonarr | <http://localhost:8989> |
| Seerr | <http://localhost:5055> |

## Configure the apps

### qBittorrent

On first start, the LinuxServer image prints a temporary admin password in its logs:

```bash
docker compose logs qbittorrent
```

Sign in, change the password, then set these paths in qBittorrent's download settings:

- Default save path: `/data/downloads/complete`
- Keep incomplete torrents in: `/data/downloads/incomplete`
- Category `movies` save path: `/data/downloads/complete/movies`
- Category `series` save path: `/data/downloads/complete/series`

### Radarr and Sonarr

In **Settings → Download Clients**, add qBittorrent to both apps:

- Host: `qbittorrent`
- Port: `8080`
- Username and password: the qBittorrent credentials you just set
- Radarr category: `movies`
- Sonarr category: `series`

Set the library root folders:

- Radarr: `/data/media/movies`
- Sonarr: `/data/media/series`

In each app, open **Settings → Media Management** and enable **Use Hardlinks instead of Copy**. Downloads and libraries must stay on the same filesystem. This Compose file mounts the same `storage` folder as `/data` in qBittorrent, Radarr, and Sonarr so completed downloads can be hardlinked into the library while continuing to seed. If the host filesystem does not support hardlinks, imports use copies instead.

### Prowlarr

Add your indexers in Prowlarr. To connect Radarr and Sonarr, open **Settings → Apps**, add each app, and use:

- Radarr URL: `http://radarr:7878`
- Sonarr URL: `http://sonarr:8989`

Copy each app's API key from **Settings → General** into Prowlarr, then test and save the connection.

### Seerr (optional)

Connect Radarr and Sonarr in Seerr using the same service URLs above and their API keys. If Plex is installed on the host, connect it at:

```text
http://host.docker.internal:32400
```

### FlareSolverr (optional)

Start FlareSolverr only if an indexer requires it:

```bash
docker compose --profile flaresolverr up -d
```

In Prowlarr, configure its FlareSolverr proxy as `http://flaresolverr:8191`.

## Network and security

- Web interfaces are available only from the host by default. To expose them remotely, change `WEB_BIND_IP` in `.env` and secure access with a firewall or authenticated reverse proxy.
- qBittorrent's peer port (`6881` TCP/UDP by default) binds to all host interfaces. Allow or forward it only if needed for incoming peer connections.
- Do not commit `.env` or runtime files under `config/` or `storage/`. The tracked `.gitkeep` files only preserve the empty folder structure.

## Data layout

```text
config/                         # App settings and databases (private)
storage/
├── downloads/
│   ├── complete/
│   │   ├── movies/
│   │   └── series/
│   └── incomplete/
└── media/
    ├── movies/
    └── series/
```

If Plex runs on the host, add `storage/media/movies` and `storage/media/series` as its libraries.

## Maintenance

Images are pinned by digest. To update one, replace its digest in `compose.yaml`, then run:

```bash
docker compose pull
docker compose up -d
```
