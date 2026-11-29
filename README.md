# Docker homelab

Compose configuration for a media stack, FreshRSS, and Kavita. The maintained branch is `master`.

## Access and networks

- Public through Traefik: Seerr (`request`), Plex (`plex`), FreshRSS (`rss`), Kavita (`books`). Each application must require its own authentication.
- Other routed services use the LAN allowlist: `127.0.0.1/32,192.168.86.0/24`.
- Autoscan Adapter uses `init: true` so termination signals reach Flask without waiting for the shutdown timeout.
- All remaining media applications share the `media` network. Gluetun, qBittorrent, and its forwarding helper have been removed; their data directories are preserved.
- FreshRSS and Kavita have separate networks, each shared with Traefik.
- Portainer has a separate management network. It retains full Docker management privileges.
- Traefik uses a restricted socket proxy on a separate internal network. Container inspection remains available and can expose environment variables; Docker write requests are blocked.
- Traefik logs at `INFO` to container stdout; Docker rotates its JSON logs at 10 MB per file with three files retained. View them with `docker compose logs traefik`.
- Traefik and the socket proxy are pinned by digest. Other image tags continue to follow the configured upstream versions during updates.

Direct published service ports remain available on the host. Router/firewall rules must restrict external access to the intended services. Traefik's allowlist only protects requests passing through those routers.

## Health checks and monitoring

Critical services define Docker `healthcheck` entries so `docker compose up -d --wait` (used by the backup script) can confirm they are ready. Traefik uses its built-in `traefik healthcheck --ping` command with `--ping=true`; other services use cheap local HTTP requests. Both Authentik server and worker use the image's built-in `ak healthcheck` command, so no extra HTTP client is required. Uptime Kuma uses its bundled `curl`, FreshRSS uses PHP `fsockopen`, and Tautulli uses Python `urllib` because those images do not provide a suitable `wget`. Portainer's image has neither a shell nor an HTTP client, so it intentionally has no Docker healthcheck; monitor it with Uptime Kuma instead. Services without a health check are still started and backed up, but `--wait` cannot validate them.

Traefik filters Docker containers whose health is `starting` or `unhealthy` out of its dynamic configuration. A failed healthcheck therefore removes the router entirely and returns `404`, not `502`. Check container health first when a newly added route 404s.

Uptime Kuma runs at `https://status.${BASE_DOMAIN_NAME}` on the LAN allowlist. It uses the read-only Docker socket proxy at `tcp://docker-socket-proxy:2375` for container monitors and stores its state in `./uptime-kuma`. Explicit `extra_hosts` entries point monitored hostnames at `DNS_BIND_IP` so Kuma tests Traefik on the LAN instead of relying on Pi-hole resolution from inside Docker, Cloudflare proxying, or NAT hairpin. The IP allowlist includes the RFC1918 Docker bridge range `172.16.0.0/12` (and the known `192.168.64.0/24` proxy range) so requests from Kuma's container IP are accepted; public WAN/Cloudflare sources remain blocked. Recommended monitors: Docker container state for the core services, HTTP/keyword checks such as `https://jelly.${BASE_DOMAIN_NAME}/System/Info/Public`, and TLS certificate expiry for public hostnames. These checks run inside the LAN; public WAN/DNS path validation is out of scope.

Discord alerting is optional. Create a webhook in Discord, then store its URL in `secrets/discord_webhook_url` with mode `600`. If the file exists and is non-empty, `docker-backup.sh` posts start, success, and failure notices to it. Failure notices include the last 20 lines of `LOG_FILE` (default `/var/log/docker-update-backup.log`) with common token/key/password/secret/webhook values redacted. Notification failures never abort a backup.

Set the Discord URL inside Uptime Kuma separately via **Settings → Notification → Discord**; it is stored in Uptime Kuma's own database and covered by the project backup.

## Deploying an existing installation

Do not run this checkout against production until its paths and project name match the existing deployment:

1. Preserve the existing Compose project name (set `COMPOSE_PROJECT_NAME` in `.env` when needed). Moving the Compose file can change the inferred name.
2. Preserve the existing application directories. Relative bind mounts resolve beneath the Compose project directory; cloning into a new location does not migrate application state. Copy/migrate existing directories deliberately, or adjust the bind sources before deployment.
3. Bring your existing `.env` to the deployment directory. Never commit it or generated secrets.
4. Prepare the two wired secret files as described below.
5. Validate with `docker compose config --quiet`, deploy, and check application connectivity and certificate issuance. Recheck private hostnames from outside the LAN.

Application and credential backups live on the Synology; protect access to that share.

For a new deployment, start with the tracked template:

```sh
cp .env.template .env
chmod 600 .env
```

Edit `.env` with your own domain, IDs, timezone, Plex/API credentials, and Cloudflare tokens before running `python3 migrate-compose-secrets.py`. The template defines every variable referenced by Compose and lists optional external-stack secrets separately. Blank credential fields must be filled where that integration is enabled. The stack still requires the application-specific configuration directories described above.

After pulling the removal, run `docker compose up -d --remove-orphans --wait` to remove the old VPN/torrent containers and start the remaining stack. This does not delete their bind-mounted configuration or download directories. Disable the old qBittorrent download client in Sonarr, Radarr, or Prowlarr if it is configured there.

## Migrating credentials to secret files

From the deployment directory:

```sh
python3 migrate-compose-secrets.py
```

Alternatively, pass `--env-file /absolute/path/to/.env`. Secret files are created beside that `.env`, so use the `.env` next to the deployed Compose file.

In `.env`, single-quote literal credentials that contain `$`, for example `BW_PASSWD='example$f5'`. Unquoted or double-quoted values are interpolated by Compose and can be silently altered. The scripts abort if Compose reports an unset-variable warning; they do not rewrite `.env`. If a secret was previously copied with an incorrect value, restore it from the trusted original rather than bypassing the conflict guard.

The script copies present values for all 15 configured secret names into `secrets/`, using Docker Compose's dotenv parser. Each filename is the lowercase variable name. It prints no credential values, sets the directory to mode `0700` and files to `0600`, and refuses to overwrite different values. It leaves `.env` unchanged.

| Variables | Consumer migration status |
| --- | --- |
| `CLOUDFLARE_DNS_API_TOKEN` | Wired to Traefik via `CLOUDFLARE_DNS_API_TOKEN_FILE` |
| `CLOUDFLARE_DDNS_API_KEY` | Wired to Cloudflare DDNS via `API_KEY_FILE` |
| `PLEX_TOKEN`, `TRAKT_CLIENT_SECRET`, `MDB_API_KEY`, `TMDB_API_KEY` | Copied when present; current Compose consumers still use `.env` |
| `WIREGUARD_PRIVATE_KEY`, `QBT_PASSWORD`, `TAILSCALE_AUTH_KEY`, `KOMODO_DB_PASSWORD`, `BW_PASSWD`, `YUBICO_SECRET_KEY`, `OPENVPN_PASSWORD`, `GLUETUN_PASS`, `GSP_GTN_API_KEY` | Copied when present; no consumers are configured in this Compose file |

After a successful deployment with this Compose version, only `CLOUDFLARE_DNS_API_TOKEN` and `CLOUDFLARE_DDNS_API_KEY` may be removed from `.env`, provided no other stack or script still uses them. Keep every other entry until all of its consumers read the corresponding secret file. Creating the file alone does not migrate an application.

Missing optional values are skipped; no empty placeholder files are created. The two wired credentials must exist either in `.env` or in their existing nonempty secret files. Rerunning works after removing previously migrated entries from `.env`. Both single dollar signs and literal `$$` are preserved. The corrected names are `TAILSCALE_AUTH_KEY` and `OPENVPN_PASSWORD`; the misspelled variants are not migrated.

This Compose file cannot start Traefik and Cloudflare DDNS until their secret files exist. Keep `.env` private (`chmod 600 .env`). Compose secrets are mounted files, not an encrypted secret store.

## Scheduled backup and update

Scripts now live at the repository root. Update any existing cron entry that still refers to `scripts/backup-update.sh` to use `docker-backup.sh`.

Run `docker-backup.sh` on the Linux Docker host. Requirements: Bash, Docker Compose v2, Python 3, Git, rsync, and standard Linux utilities including `findmnt`, `flock`, `timeout`, and `realpath`. The account must be able to control Docker, read all application data, and write to the NFS share while preserving permissions.

Defaults:

| Setting | Default |
| --- | --- |
| `STACK_DIR` | Directory containing `docker-backup.sh` |
| `CONFIG_SOURCE` | `/docker-configs` |
| `SYNOLOGY_MOUNT` | `/docker` |
| `BACKUP_ROOT` | `/docker/backups` |
| `EXPECTED_SYNOLOGY_SOURCE` | Unset; optionally enforce the exact `findmnt` NFS source |
| `STOP_TIMEOUT` | 120 seconds |
| `WAIT_TIMEOUT` | 180 seconds |
| `LOG_FILE` | `/var/log/docker-update-backup.log` |
| `DISCORD_WEBHOOK_FILE` | `$STACK_DIR/secrets/discord_webhook_url` |

The script:

1. Locks out overlapping runs, validates Compose configuration and required secret files, verifies that `/docker` is an actual NFS mount, and performs a temporary write probe.
2. Stages all non-ignored Git changes, commits them, and pushes any unpushed commits to the current branch's configured upstream. A clean repository produces no commit. Git failures abort before container shutdown. It then records immutable image IDs for running services and pulls configured images while the stack stays running; a pull failure also aborts without downtime.
3. Rechecks the mount and stops the stack for backup with `down --remove-orphans`, including old containers for removed services such as Homepage, Gluetun, qBittorrent, and its forwarding helper.
4. Mirrors `/docker-configs/` to `/docker/backups/docker-configs/`, retaining `--delete` and excluding Plex's cache.
5. Mirrors the whole project directory (including `.git`, relative application state, `.env`, and secret files) to `/docker/backups/dockerhomelab/`, excluding the lock file, Plex's cache, and the entire backup root when it is nested inside the project.
6. Saves the previous image mapping at `/docker/backups/dockerhomelab-previous-images.json` and starts the updated stack with `--remove-orphans --wait`.

The project may be located directly at `/docker`. In that layout the project mirror copies `/docker/` to `/docker/backups/dockerhomelab/` with an anchored `/backups/` exclusion, preventing either backup mirror from being copied recursively. The backup destination must still be outside `/docker-configs`, and destinations must never equal or contain a source.

These are mirrors, not historical snapshots: source deletion is propagated deliberately. Existing destination-only files will be deleted. Do not use either destination for unrelated data.

If shutdown or backup fails, previously running services are restarted using their captured image IDs, without pulling or building. The script still exits nonzero. If upgraded startup fails, it exits nonzero and requires inspection; automatic rollback could be unsafe after an application's database migration. `--wait` checks running/healthy state, but services without health checks still require application verification.

The script never automatically builds FreshRSS from its optional `edge` build context. It pulls its configured image; startup uses `--no-build --pull never`.

Example cron entry (replace the checkout path and choose a writable log path):

```cron
0 5 * * * /absolute/path/to/dockerhomelab/docker-backup.sh >> /absolute/path/to/dockerhomelab-update.log 2>&1
```

The saved `crontab.txt` is tracked. To install it only if the current user has no crontab:

```sh
./install-crontab.sh
```

Run it as the intended cron user (for a root-owned deployment, run `sudo ./install-crontab.sh`). It does not merge entries or overwrite an existing crontab, including an empty one. Read/access failures abort without installing anything. The saved job expects the stack at `/docker` and writes `/var/log/docker-update-backup.log`; adjust `crontab.txt` before installing if your paths differ. Cron uses the host timezone, independently of the containers' `TZ`.

For scheduled Git sync, configure the cron user's Git `user.name`, `user.email`, SSH access, and branch upstream. Verify that `git push` works non-interactively as that user. Sync never pulls or merges remote changes automatically; resolve a rejected push manually. The ignore allowlist keeps `.env`, secrets, application state, and logs out of normal `git add --all` operations. Do not force-add sensitive files. The Git commit/push happens before shutdown, so the backup also contains its updated Git metadata.

Use an absolute path to Docker or set an appropriate cron `PATH` if it is not found. To enforce the exact Synology share, set `EXPECTED_SYNOLOGY_SOURCE` to the output of `findmnt -rn --mountpoint /docker -o SOURCE` in the job environment.

## Local checks

```sh
bash -n docker-backup.sh
docker compose config --no-interpolate --quiet
```

The local `tests/` directory is intentionally ignored and is not included in new clones. Where that local suite exists, run `python3 -m unittest discover -s tests -v`. Backup tests use fake Docker/NFS/rsync commands and temporary directories; secret migration tests use synthetic credentials and the installed Compose parser without requiring a Docker daemon.
