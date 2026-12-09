# homelab-docker-compose

Docker Compose stacks for a homelab, organized by service category and intended to be deployed independently with Portainer or Docker Compose.

## Stacks and services

The repository currently defines **9 stacks and 53 services**. The inventory below lists active Compose service keys, not a live container-status report. Commented-out service definitions are excluded; image versions are maintained in the linked Compose files.

| Stack / Compose file | Services |
| --- | --- |
| [AI services](ai-services/docker-compose.yml) | `ollama`, `open-webui` |
| [Backup services](backup-services/docker-compose.yml) | `duplicacy` |
| [Crypto services](crypto-services/docker-compose.yml) | `mysterium-node` |
| [Media management](media-management-services/docker-compose.yml) | `sonarr`, `radarr`, `profilarr`, `autobrr`, `bazarr`, `prowlarr`, `plextraktsync`, `plex-auto-languages`, `tautulli`, `seerr`, `qbittorrent`, `wizarr`, `maintainerr`, `flaresolverr`, `pasta`, `agregarr`, `qui`, `watchstate` |
| [Media services](media-services/docker-compose.yml) | `plex`, `jellyfin`, `music-assistant` |
| [Monitoring services](monitoring-services/docker-compose.yml) | `loki`, `grafana` |
| [Network services](network-services/docker-compose.yml) | `authentik-postgresql`, `authentik-server`, `authentik-worker`, `traefik`, `crowdsec`, `crowdsec-web-ui`, `uptime-kuma`, `netronome` |
| [NVR](nvr/docker-compose.yml) | `frigate` |
| [Utility services](utility-services/docker-compose.yml) | `homepage`, `dockerproxy`, `speedtest-tracker`, `mariadb-speedtest-tracker`, `scrutiny-web`, `influxdb-scrutiny`, `filebrowser`, `pairdrop`, `netbootxyz`, `pgadmin`, `redis-paperless-ngx`, `postgres-paperless-ngx`, `paperless-ngx`, `changedetection.io`, `standalone-chromium`, `hermes-chromium`, `iperf3` |

`changedetection.io` uses the container name `changedetection`; the other listed services currently use matching container names. Overseerr, Deluge, and the extra PlexTraktSync instances remain commented out in the media-management file.

## Prerequisites

- A Linux Docker host with Docker Compose v2, or Portainer Community Edition connected to the target Docker environment.
- Persistent storage paths, permissions, environment variables, and external networks prepared for each selected stack.
- Service-specific configuration files where bind mounts expect them, such as Traefik configuration, CrowdSec acquisition/configuration, Loki configuration, Homepage configuration, and Frigate configuration. These configurations are not included in this repository.
- Host support for any requested devices, capabilities, and privileged containers. Plex and Jellyfin use `/dev/dri`; Frigate uses `/dev/dri/renderD128`. The media stack also requires the appropriate `LXC_VIDEO_GROUP` and `LXC_RENDER_GROUP` values.

These files are homelab-specific templates, not a single turnkey deployment. Review mounts, published ports, host networking, and privileged access before deployment. Several stacks publish the same host port (for example, `3000` and `8080`), so deploying all stacks on one Docker host unchanged can cause conflicts. Host-networked services use the host's network namespace; their `ports` entries do not provide isolation or remapping.

## Environment variables and storage

Use [`.env.example`](.env.example) as a starting point, then review every `${VARIABLE}` reference in the selected Compose file. **The example is not a complete list of current variables**, and some entries are left over from older configurations.

Common inputs include:

| Area | Variables / requirements |
| --- | --- |
| Storage and timezone | `VOLUMES_PATH`, `MEDIA_HDD_PATH`, `BACKUP_VOLUMES_PATH`, `TIMEZONE` |
| Host addresses and domain | `SERVER_IP`, `DOMAIN_URL`, `TRAEFIK_SUBDOMAIN`, plus stack-specific integration addresses |
| AI | `OLLAMA_BACKEND_URL` and the `OAUTH_*` / `OPENID_PROVIDER_URL` settings used by Open WebUI |
| Media | `LXC_VIDEO_GROUP`, `LXC_RENDER_GROUP`, `PLEX_URL`, `PLEX_TOKEN`, and relevant application API keys |
| Authentik and Traefik | `PG_USER`, `PG_DB`, `PG_PASS`, `AUTHENTIK_SECRET_KEY`, `CF_EMAIL`, `CF_DNS_API_TOKEN`, `BASIC_AUTH` |
| Monitoring | `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD`; optional `GRAFANA_ROOT_URL`, `PUID`, and `PGID` defaults are defined in the Compose file |
| NVR | `FRIGATE_RTSP_PASSWORD`, `FRIGATE_JWT_SECRET` |
| Utilities | Homepage integration variables, Speedtest Tracker database/application settings, Paperless database/secret settings, pgAdmin credentials, and `HERMES_CHROMIUM_USERNAME` / `HERMES_CHROMIUM_PASSWORD` |

This table highlights configuration areas; the Compose files are the authoritative variable lists. For example, Duplicacy uses `BACKUP_VOLUMES_PATH`, not the example's `BACKUP_PATH`, for its configuration/log/cache mounts; Traefik uses `CF_DNS_API_TOKEN`, not `CLOUDFLARE_TOKEN`; Homepage uses `SEERR_API_KEY`, not `OVERSEERR_API_KEY`.

Do not commit real credentials or populated environment files. Prepare bind-mounted directories with ownership appropriate to each image, and create configuration files before starting services that mount individual files. Back up persistent data before upgrades, especially database major-version changes.

## Docker networks

The following networks are declared as external and must already exist on each Docker host where a stack uses them:

| Network | Used by stacks |
| --- | --- |
| `ai-services` | AI services |
| `backup-services` | Backup services |
| `media-management-services` | Media management |
| `media-services` | Media services, media management |
| `logging-services` | Monitoring services |
| `network-services` | Network services |
| `utility-services` | Utility services |

Create only the networks needed on the target host, using:

```sh
docker network create <network_name>
```

The monitoring stack deliberately declares `logging-services`, not `monitoring-services`. The crypto and NVR stacks use host networking and declare no external Docker networks. Plex and Music Assistant also use host networking; Jellyfin uses `media-services`.

## Deploy with Portainer

1. Install Portainer Community Edition and select the target Docker environment.
2. Prepare the required networks, persistent paths, device access, and service configuration files on that host.
3. Add a separate Git-backed stack for each desired module, using this repository and the `main` branch.
4. Set the Compose path to the appropriate file from the stack table, such as `media-management-services/docker-compose.yml`.
5. Populate that stack's environment variables using `.env.example` as a starting point and the selected Compose file as the complete reference. Variables are configured per stack; do not assume another stack's values are inherited.
6. Deploy the stack and inspect its containers, logs, and available health checks.

Portainer UI-managed environment values are deployment inputs; an empty cached `stack.env` does not mean they are absent. When running Compose manually, supply those values explicitly rather than assuming the CLI can read Portainer's settings.

## Deploy with Docker Compose

Clone the repository and prepare a private environment file for the selected stack:

```sh
git clone https://github.com/sherbibv/homelab-docker-compose.git
cd homelab-docker-compose
cp .env.example media-management-services/.env
```

Edit `media-management-services/.env` to provide all inputs used by that stack, and prepare its networks and bind mounts. Validate before starting it:

```sh
docker compose --env-file media-management-services/.env \
  -f media-management-services/docker-compose.yml config --quiet

docker compose --env-file media-management-services/.env \
  -f media-management-services/docker-compose.yml up -d

docker compose --env-file media-management-services/.env \
  -f media-management-services/docker-compose.yml ps
```

Substitute another stack's paths as needed. Configuration validation checks the Compose model and interpolation; it does not prove that mounts, devices, external services, credentials, or application configuration are correct. Resolve unset-variable warnings before deploying. Keep the populated `.env` file untracked; this repository does not currently include a `.gitignore`.

## Dependency updates

[Renovate](renovate.json5) manages dependency-update proposals for the repository. Consult the Compose files for current image tags and review release notes, migrations, and persistent-data compatibility before deploying updates. A repository update alone does not establish that a Portainer stack has synchronized or that its running services are healthy.
