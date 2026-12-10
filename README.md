---
subtitle:   Poll application
author:     Victor TRENCIC
version:    0.2.0
---

A small web poll application: users vote on one page and watch the results update live on another. It is made of three services, backed by Redis and PostgreSQL.

## Architecture

```
poll --(RPUSH votes)--> Redis --(BLPOP votes)--> worker --(UPSERT)--> PostgreSQL <--(SELECT)-- result
```

Each service is described in its own README: [poll](poll/README.md), [worker](worker/README.md), [result](result/README.md).

`schema.sql`, at the root of this directory, must be applied to the PostgreSQL database before the worker or the result service can do anything useful: it creates the `votes` table they both depend on.

## Environment variables

### poll

| Env var | Required | Default |
|---|---|---|
| `REDIS_HOST` | yes | - |
| `REDIS_PASSWORD` | no | none (no auth) |
| `OPTION_A` | no | `Ansible` |
| `OPTION_B` | no | `Chef` |
| `OPTION_C` | no | `Puppet` |
| `OPTION_D` | no | `SaltStack` |

### worker

| Env var | Required | Default |
|---|---|---|
| `REDIS_HOST` | yes | - |
| `REDIS_PASSWORD` | no | none (no auth) |
| `POSTGRES_HOST` | yes | - |
| `POSTGRES_PORT` | yes | - |
| `POSTGRES_DB` | yes | - |
| `POSTGRES_USER` | yes | - |
| `POSTGRES_PASSWORD` | yes | - |

### result

| Env var | Required | Default |
|---|---|---|
| `POSTGRES_HOST` | yes | - |
| `POSTGRES_PORT` | yes | - |
| `POSTGRES_DB` | yes | - |
| `POSTGRES_USER` | yes | - |
| `POSTGRES_PASSWORD` | yes | - |

## Backing services

This application expects:

- **Redis 8.x**, listening on port 6379. It may be protected with a password (`requirepass`); if so, set `REDIS_PASSWORD` above.
- **PostgreSQL 18**, with `schema.sql` applied to the target database beforehand.

## Running with Docker Compose

Requirements: Docker with Docker Compose.

### 1. Provide the secrets

No password is stored in this repository. Secrets are passed through a local `.env` file, which is ignored by Git (see `.gitignore`).

1. Copy the template:
   - Linux/macOS: `cp .env.example .env`
   - PowerShell: `Copy-Item .env.example .env`
2. Open `.env` and replace every `change_me` with a strong password of your choice.

`compose.yaml` reads these values through `${VARIABLE}` interpolation and injects them into the containers as environment variables.

### 2. Build and start

    docker compose up --build

To test a build from scratch: `docker compose build --no-cache`.

### 3. Use the application

- Vote on the poll page: http://localhost:8081
- See the results: http://localhost:8082

### 4. Stop

    docker compose down

PostgreSQL data is kept in the named volume `postgres-data`. To also delete the data: `docker compose down -v`.

## Technical choices

- **Pinned base images** (`python:3.14-slim`, `node:24-slim`, `redis:8-alpine`, `postgres:18-alpine`, Maven/Temurin 25): reproducible builds and small images, never `latest`.
- **Layer caching**: dependency manifests (`requirements.txt`, `package*.json`, `pom.xml`) are copied and installed before the source code, so code changes do not reinstall dependencies.
- **Multi-stage build for the worker**: Maven and the JDK only exist in the build stage; the final image only contains the JRE and the jar.
- **Non-root users** in all three images (`appuser`, `node`), to limit the impact of a compromise.
- **Production servers**: gunicorn for `poll`, `npm ci --omit=dev` for `result` (exact locked versions, no dev dependencies).
- **Healthchecks and `depends_on: service_healthy`**: `poll`, `worker` and `result` only start once Redis and PostgreSQL are ready.
- **Persistent storage**: PostgreSQL data lives in the named volume `postgres-data`; `schema.sql` is applied on first initialization through `/docker-entrypoint-initdb.d/`.
- **Minimal exposure**: only `poll` (8081) and `result` (8082) publish a port; Redis and PostgreSQL are reachable only on the internal Compose network.
- **Secrets**: kept out of the repository (`.env` ignored by Git, `.env.example` as a template) and injected as environment variables by Compose.
