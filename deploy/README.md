# deploy

How the pieces of bonbon run together. Each deployable repo keeps its own `Dockerfile`; this folder only
wires them up.

| File | Purpose |
|---|---|
| `compose.dev.yaml` | Local PostgreSQL 17, Redis 7.4, Mailpit (catches outgoing email, inbox http://localhost:8025) and S3Mock (S3-compatible object storage on http://localhost:9090, buckets `bonbon-private` and `bonbon-public`, standing in for Cloudflare R2) |
| `.env.example` | Every variable used by compose and the backend, with dev-only values |
| `compose.prod.yaml` | Production on one VPS: Caddy (plain `caddy:2-alpine`, HTTPS for `api.*`, `/api` and `/ws` proxied), backend, insight, Ollama (the language model behind "Hỏi AI"), PostgreSQL, Redis; only Caddy publishes ports. The web app is on Cloudflare Pages |
| `Caddyfile` | The edge: automatic HTTPS for `api.BONBON_DOMAIN`, proxied to the backend, `/actuator` closed |
| `.env.prod.example` | Every production setting, with placeholders; copy to `.env.prod` on the server (never committed) |
| `backup.sh` / `restore.sh` | Nightly `pg_dump` with retention and an optional copy to an R2 bucket; full restore from a dump |
| `compose.rehearsal.yaml` | Runs the production stack locally (HTTP on :8088, S3Mock, Mailpit) to rehearse deploys and restores |

## Local development

```bash
cp deploy/.env.example deploy/.env          # then set BONBON_JWT_SECRET
docker compose -f deploy/compose.dev.yaml --env-file deploy/.env up -d
docker compose -f deploy/compose.dev.yaml ps   # every service should be up (postgres and redis "healthy")
```

Run the backend against it (Git Bash):

```bash
cd backend
set -a && source ../deploy/.env && set +a
./mvnw spring-boot:run
```

Flyway migrates the schema on startup. Health: http://localhost:8080/actuator/health,
API docs (dev profile only): http://localhost:8080/swagger-ui.html

Stop with `docker compose -f deploy/compose.dev.yaml down` (add `-v` to also delete the database volume).

## Production (one VPS)

Images are built from the backend repo's `Dockerfile`s (core: JRE, non-root, readiness healthcheck; insight: Python). The web app
is built and served by Cloudflare Pages (bonbon-web `pages.yml`), not by this stack. On the server, from a checkout of this repo with the submodules:

```bash
docker build -t bonbon-backend:sprint-10 backend/core
docker build -t bonbon-insight:sprint-10 backend/insight
cp deploy/.env.prod.example deploy/.env.prod && chmod 600 deploy/.env.prod   # fill in; set the *_IMAGE tags
docker compose -f deploy/compose.prod.yaml --env-file deploy/.env.prod up -d
docker compose -f deploy/compose.prod.yaml --env-file deploy/.env.prod ps   # backend "healthy", caddy up
```

DNS for `BONBON_DOMAIN` must point at the server and ports 80/443 must be open: Caddy gets the certificate itself.
Flyway migrates the database on the backend's first start, and the first admin comes from `ADMIN_SEED_*`.

**Update**: back up first (`deploy/backup.sh`), build the new tags, change `BONBON_BACKEND_IMAGE` / `BONBON_INSIGHT_IMAGE`
in `.env.prod`, then `up -d` again (only changed services restart; the backend drains requests on stop).

**Roll back**: put the previous image tags back and `up -d`. Migrations only go forward, so if the new version
migrated the schema, also restore the backup taken just before the update (`deploy/restore.sh <file>`).

**Backups**: cron `30 2 * * * /opt/bonbon/deploy/backup.sh >> /var/log/bonbon-backup.log 2>&1`. Dumps stay
`BACKUP_KEEP_DAYS` days in `BACKUP_DIR` and are copied to `BACKUP_S3_BUCKET` (give that bucket a lifecycle rule to
expire old copies). Uploaded files live in R2 and are not part of the dump.

**Restore**: `deploy/restore.sh /var/backups/bonbon/bonbon-<time>.dump` (asks for the database name to confirm).

**Logs**: `docker compose -f deploy/compose.prod.yaml logs -f backend`; every service rotates at 10 MB × 5 files.

### Rehearse locally

```bash
docker build -t bonbon-backend:rehearsal backend/core && docker build -t bonbon-insight:rehearsal backend/insight
cp deploy/.env.prod.example deploy/.env.prod   # BONBON_DOMAIN=:80, the *_IMAGE tags :rehearsal, real secrets
docker compose -f deploy/compose.prod.yaml -f deploy/compose.rehearsal.yaml --env-file deploy/.env.prod up -d
# http://localhost:8088 ; mail at http://localhost:18025
COMPOSE_FILES="-f compose.prod.yaml -f compose.rehearsal.yaml" deploy/backup.sh
COMPOSE_FILES="-f compose.prod.yaml -f compose.rehearsal.yaml" deploy/restore.sh <dump>
```

## Demo server and continuous deployment

The demo runs this production stack on one VPS (Ubuntu 24.04, 4 GB) at https://bonbon.pro.vn, with `compose.demo.yaml` on
top: the backend uses the `demo` profile (production settings, but bank transfers confirmed by posting to the SePay webhook, and no reCAPTCHA), email goes to a
Mailpit container, and memory is capped per service.

Every merge to `develop` of `bonbon-backend` runs CI (the demo follows `develop` for now; switch the `branches` of its
`Deploy` workflow back to `main` once the server is for real users); when it passes, `Deploy` builds the core image and
`bonbon-insight` (the Python service behind it), pushes them to `ghcr.io/jzangtran/`, and logs in to the VPS as `deploy`, whose key can only
run `/opt/bonbon/deploy.sh`. The script fetches this folder's compose files, Caddyfile and backup scripts from `main`, pulls
the new image and restarts that service. A change to those files on `main` here runs `Deploy config`.

| File | Purpose |
|---|---|
| `compose.demo.yaml` | The demo overlay on `compose.prod.yaml` |
| `.env.demo.example` | The demo's settings; the real file is `/opt/bonbon/.env.prod` and never leaves the server |
| `vps/bootstrap.sh` | One-time setup of the VPS: Docker, 2 GB swap, firewall (22, 80, 443), the `deploy` user |
| `vps/deploy.sh` | The rollout GitHub Actions runs over SSH |

### One-time setup

1. On the VPS as root: `curl -fsSL https://raw.githubusercontent.com/JzangTran/bonbon/main/deploy/vps/bootstrap.sh | bash`
2. Fill `/opt/bonbon/.env.prod` from `.env.demo.example`, then `chown deploy:deploy` and `chmod 600` it.
3. On your machine: `ssh-keygen -t ed25519 -f bonbon-deploy -N ""`. Add the public key to `/home/deploy/.ssh/authorized_keys`
   as one line: `command="/opt/bonbon/deploy.sh",no-port-forwarding,no-agent-forwarding,no-X11-forwarding,no-pty ssh-ed25519 AAAA… bonbon-deploy`
4. In `bonbon-backend` and `bonbon`, add the repository secrets `VPS_HOST` (103.90.225.254), `VPS_USER`
   (`deploy`), `VPS_SSH_KEY` (the private key file) and `VPS_KNOWN_HOSTS` (the output of `ssh-keyscan 103.90.225.254`).
5. Run `Deploy` by hand once in `bonbon-backend` (Actions tab). Then make the packages (`bonbon-backend`,
   `bonbon-insight`) public in their
   GitHub package settings, so the server pulls them without a token.
6. Run `Deploy config` in this repo once: it starts the whole stack.

The demo's inbox: `ssh -L 8025:127.0.0.1:8025 root@103.90.225.254`, then http://localhost:8025.
Backups: add the cron line from "Backups" above, with `/opt/bonbon/backup.sh`.
