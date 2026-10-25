**English** · [Español](Actualizaci%C3%B3n-y-copias-de-seguridad)

# Upgrade and backups

## Upgrading
```bash
cd mimirsynth
# 1. back up (see below)
docker compose pull        # or `git pull` + `--build` if you build from source
docker compose --profile bundled up -d
```
Database **migrations** are applied automatically on start. Your `.env` and your volumes are not touched. Check the [releases](https://github.com/MimirSynth/mimirsynth/releases) first in case one needs a manual step.

Check it is still healthy: `docker compose ps` and `curl -s http://localhost:8000/api/health`.

## What to save
Three things, which must be consistent with each other (take them at the same moment):

| What | Contains | How |
|---|---|---|
| **PostgreSQL** | users, brains, members, proposals, audit log, settings, text and document indexes | `docker compose exec -T postgres pg_dump -U mimirsynth mimirsynth > mimirsynth.sql` |
| **`docstore` volume** | originals of the uploaded documents | copy of the volume (e.g. `docker run --rm -v mimirsynth_docstore:/d -v $PWD:/b busybox tar czf /b/docstore.tgz -C /d .`) |
| **FalkorDB** (`graphdata`) | the knowledge (episodes, entities, facts) | copy of the volume, or an RDB dump with `redis-cli` |

Also save your **`.env`**, and in particular `MIMIRSYNTH_SESSION_SECRET`: without it the provider keys, the SMTP password and the OIDC secret stored in the database cannot be decrypted (you would have to enter them again).

Volume names carry the Compose project prefix (normally the folder name); see them with `docker volume ls`.

## What can be rebuilt
- The **episode text index** is regenerated from the graph ("Reindex now" in [[Ask]]).
- The **document index** is regenerated from the originals in the store (reindex the document).
- It cannot be rebuilt: the graph itself, users and permissions, or uploaded files.

## Restoring
1. Install the same version (or a later one) with the same `.env`.
2. Start only the database: `docker compose up -d postgres`.
3. Restore the dump: `docker compose exec -T postgres psql -U mimirsynth mimirsynth < mimirsynth.sql`.
4. Put the `docstore` and `graphdata` volumes back.
5. Start everything: `docker compose --profile bundled up -d`.

## Good practices
- Automate the backup (cron or your system's scheduler) and **test a restore** from time to time.
- Keep copies off the server.
- Always take a backup before upgrading.
