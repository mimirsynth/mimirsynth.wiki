**English** · [Español](Instalaci%C3%B3n)

# Installation

## Requirements
- **Docker** with Compose v2 and about **2 GB of RAM** free for the application, PostgreSQL and FalkorDB.
- An **OpenAI-compatible** endpoint for **embeddings** and another for the extraction **LLM**. They can be local (Ollama, vLLM…) or from a cloud provider. They are configured afterwards, in the interface.
- A free port (8000 by default).

## What gets installed
The `docker-compose.yml` defines:
- **mimirsynth**: the API and the interface in a single container (unprivileged, read-only file system).
- **postgres**: PostgreSQL with the pgvector extension (users, brains, proposals, text and document indexes).
- **falkordb** (`bundled` profile, optional): the graph engine. If you already have a FalkorDB, do not enable the profile and point `MIMIRSYNTH_FALKOR_HOST` at it.

PostgreSQL and FalkorDB **do not publish ports** outside the Compose network.

## Steps
```bash
mkdir mimirsynth && cd mimirsynth
curl -fsSLO https://github.com/MimirSynth/mimirsynth/releases/latest/download/docker-compose.yml
curl -fsSL https://github.com/MimirSynth/mimirsynth/releases/latest/download/env.example -o .env
```
Edit `.env`. The essentials:

| Variable | What to put |
|---|---|
| `POSTGRES_PASSWORD` | A password (`openssl rand -hex 32`) |
| `MIMIRSYNTH_SESSION_SECRET` | Another long random secret. **Keep it**: it signs sessions and encrypts the database secrets |

Frequent options: `MIMIRSYNTH_PORT`, `MIMIRSYNTH_PUBLIC_URL`, `MIMIRSYNTH_COOKIE_SECURE`, `MIMIRSYNTH_EMBEDDING_BASE_URL`, `MIMIRSYNTH_FALKOR_HOST`. Full list in [[Environment variables]].

> **Do not put comments at the end of a value line** in `.env` (`KEY=value  # comment`): Docker Compose would read them as part of the value.

Start it:
```bash
docker compose --profile bundled up -d
```
The first time it downloads the published image (`ghcr.io/mimirsynth/mimirsynth`, for amd64 and arm64). To pin a version, set `MIMIRSYNTH_VERSION=0.5.0` in `.env`. Check that it is healthy:
```bash
docker compose ps                          # the three services "healthy"
curl -s http://localhost:8000/api/health   # {"ok":true,...}
```

## First start
An instance with no administrators prints an **installation code** in its log and shows a wizard on the web:
```bash
docker compose logs mimirsynth | grep -A3 "FIRST START"
```
The code only exists while there is no administrator (if you lose it, restart the container to generate another). Open the application, paste it and create the administrator account.

## After installing
1. Configure the models: [[AI providers]].
2. Create a brain: [[Brains and members]].
3. If you are going to expose it, put it behind HTTPS: [[HTTPS and reverse proxy]].
4. Configure email and users: [[SMTP email]], [[Administer users]].
5. Plan backups: [[Upgrade and backups]].

## Installing without the bundled FalkorDB
If you already have a FalkorDB (for example, the one of an existing Graphiti), do not use `--profile bundled`:
```bash
# in .env
MIMIRSYNTH_FALKOR_HOST=my-falkordb
MIMIRSYNTH_FALKOR_PORT=6379
# optional: adopt its graphs as brains on first start
MIMIRSYNTH_BOOTSTRAP_GRAPHS=docs:Documentation,team:Team
docker compose up -d
```
The format is `slug:Name`. It only applies on first start (when there are no brains yet). Slugs must be lowercase letters, digits and hyphens.

## Development mode (no sign-in)
`MIMIRSYNTH_AUTH_MODE=off` disables sign-in and makes everyone a local administrator. **Only for development on your own machine**; never use it on a reachable server.
