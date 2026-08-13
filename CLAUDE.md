# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Production deployment infrastructure for GLPI, defined entirely as a single `docker-compose.yml`. It runs the official [`glpi/glpi`](https://hub.docker.com/r/glpi/glpi) image — there is no GLPI application source code in this repository, and no custom Dockerfile. This repo was previously coupled to a separate `glpi` source repo (via bind mounts) and a custom PHP Dockerfile; that setup was removed in favor of the official image to decouple the two repos.

## Commands

```bash
cp .env.example .env        # first-time setup, then fill in values
docker compose up -d        # start all services
docker compose ps           # check container status
docker compose logs -f glpi-web   # tail GLPI logs (installer/updater output shows here)
docker compose down         # stop all services (does not remove bind-mounted data)
```

There is no build step, lint, or test suite — this is infra config only.

## Architecture

Four services, all on the external Docker network `nginx-proxy` (must already exist — not created by this compose file):

- **`glpi-web`** (`glpi/glpi:<version>`) — the GLPI application. Runs as non-root `www-data` (uid 33) inside the container.
- **`glpi-db`** (`mysql:8.0`) — database.
- **`redis`** / **`memcached`** — available on the network but not currently wired into GLPI via env vars; GLPI's cache backend (if used) is configured through its own admin UI, not through container env vars.

### Environment variables (`.env`, see `.env.example`)

`DB_ROOT_PASSWORD`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` feed both the `glpi-db` service and the `GLPI_DB_*` vars passed to `glpi-web`. `VIRTUAL_HOST` / `LETSENCRYPT_HOST` / `LETSENCRYPT_EMAIL` are consumed by an external `nginx-proxy` + Let's Encrypt companion (not part of this compose) for automatic reverse proxy and TLS.

**All five `GLPI_DB_*` vars are required** (`GLPI_DB_HOST`, `GLPI_DB_PORT`, `GLPI_DB_NAME`, `GLPI_DB_USER`, `GLPI_DB_PASSWORD`) for the image's auto-install/auto-update to run. If even one is missing, GLPI silently skips install/update and serves the manual setup wizard instead — check `docker compose logs glpi-web` for `"Database ENV configuration incomplete"` if that happens.

### Volumes

- `/home/volumes/glpi/mysql` → MySQL data.
- `/home/volumes/glpi/data` → `/var/glpi` in the container — holds GLPI's `config`, `files`, `marketplace`, and `logs` all together (the official image's convention, replacing the old split `glpi/` + `files/` bind mounts). **Must be owned by uid/gid 33 (`www-data`) on the host**, or the container fails to start (`mkdir: cannot create directory '/var/glpi/config': Permission denied`, restart loop). Since Docker creates missing bind-mount directories as root, this needs a manual `chown -R 33:33` after first creation.

### Networking / access

No host port is published by default — `glpi-web` is only reachable through the external `nginx-proxy` container via `VIRTUAL_HOST`-based routing, which is expected to already be running on the host. If testing locally without that proxy running, temporarily publish a port (e.g. `ports: ["8080:80"]`) and remove it before deploying — there's a `# TODO` comment marking this in the compose file when present.

### Version upgrades

The image auto-runs GLPI's schema migrations on start when the mounted version is older than the image (visible as `migration_to_X.Y.Z.log` files under the data volume's `logs/` dir). A major version bump (e.g. GLPI 10.x → 11.x) is a real, one-way schema migration — do this against a copy of the database first, not the live one. Also confirm any installed marketplace plugins (check `/var/glpi/marketplace`) have builds compatible with the target GLPI version before upgrading, since incompatible plugins can break boot.
