**English** · [Español](Variables-de-entorno)

# Environment variables

The environment (`.env`) only carries **what is needed to start and connect**. Everything else is changed in [Administration](Administration-overview) and applies without a restart; if an equivalent variable exists, it only acts as the **default value** (see [[Settings reference]]).

Commented template: [`.env.example`](https://github.com/MimirSynth/mimirsynth/blob/main/.env.example). Copy it to `.env`, which is **not committed to the repository**.

> **No comments at the end of a line.** `KEY=value  # comment` makes Docker Compose read the comment as part of the value. Put comments on their own line.

## Required
| Variable | Description |
|---|---|
| `POSTGRES_PASSWORD` | PostgreSQL password. Generate it with `openssl rand -hex 32` |
| `MIMIRSYNTH_SESSION_SECRET` | Signs sessions and **encrypts** the secrets stored in the database. **Keep it**; if it changes you must re-enter those secrets. The application **does not start** with the default value when sign-in is on |

## Connection and startup
| Variable | Default | Description |
|---|---|---|
| `MIMIRSYNTH_PORT` | `8000` | Host port on which the application is published (Docker Compose only) |
| `MIMIRSYNTH_FALKOR_HOST` | `falkordb` (compose) / `localhost` | FalkorDB host |
| `MIMIRSYNTH_FALKOR_PORT` | `6379` | FalkorDB port |
| `MIMIRSYNTH_DATABASE_URL` | local SQLite (compose sets it to PostgreSQL) | Control-plane database. In production, PostgreSQL with pgvector (`postgresql+psycopg://…`) |
| `MIMIRSYNTH_BOOTSTRAP_GRAPHS` | empty | Existing graphs to adopt as brains **only on first start**: `slug:Name,other:Other`. Entries with an invalid format are ignored with a warning |
| `MIMIRSYNTH_DEFAULT_GRAPH` | `default` | Default graph |
| `MIMIRSYNTH_STATIC_DIR` | — | Folder of the built web (set by the Docker image) |
| `MIMIRSYNTH_CORS_ORIGINS` | `*` | Allowed CORS origins. With `*` only `http://localhost:5173` (development) is allowed. Only needed if you serve the web from another domain |

## Access and addresses
| Variable | Default | Description |
|---|---|---|
| `MIMIRSYNTH_AUTH_MODE` | `local` | `local`: own accounts (and OIDC if configured). `off`: **development only**, no sign-in, everyone is administrator |
| `MIMIRSYNTH_PUBLIC_URL` | empty | Public URL (OIDC and invitation links) |
| `MIMIRSYNTH_COOKIE_SECURE` | `false` | `true` if you serve over HTTPS |
| `MIMIRSYNTH_DEFAULT_LANGUAGE` | `en` | Default interface and email language (`en` or `es`) |
| `MIMIRSYNTH_ADMIN_EMAILS` | empty | Emails registered as administrator when signing in through OIDC |
| `MIMIRSYNTH_OIDC_*` | — | **Only read once**, on the first start after upgrading to 0.5, to import the provider you had as `oidc`. After that, providers are managed in Administration → Identity and these variables can be removed |

## Default engines
Used **only if no engine is configured in the interface yet** ([[AI providers]]).
| Variable | Default | Description |
|---|---|---|
| `MIMIRSYNTH_EMBEDDING_BASE_URL` | `http://host.docker.internal:11434/v1` (compose) | Embeddings endpoint. It must be the same one Graphiti uses on that FalkorDB |
| `MIMIRSYNTH_EMBEDDING_MODEL` | `nomic-embed-text` | Model |
| `MIMIRSYNTH_EMBEDDING_API_KEY` | empty | Key |
| `MIMIRSYNTH_EMBEDDING_DIM` | `768` | Model dimension |
| `MIMIRSYNTH_LLM_BASE_URL` | empty | LLM endpoint. **Empty = ingestion disabled** |
| `MIMIRSYNTH_LLM_API_KEY` | empty | Key |
| `MIMIRSYNTH_LLM_MODEL` | empty | Model |
| `MIMIRSYNTH_LLM_SMALL_MODEL` | empty | Optional small model (defaults to the same) |
| `MIMIRSYNTH_INGEST_CONCURRENCY` | `2` | Simultaneous LLM calls per ingestion. **Only read at startup**; lower it if your provider limits requests |

## Documents
| Variable | Default | Description |
|---|---|---|
| `MIMIRSYNTH_SOURCES_DIR` | `./sources` | **Host** folder mounted read-only at `/sources` (Compose only) |
| `MIMIRSYNTH_DOC_STORE` | `/data/documents` | Volume with the uploaded originals. **Include it in backups** |
| `MIMIRSYNTH_DOC_ROOTS_BASE` | `/sources` | Folder roots can only be under this path |

## Defaults of settings (optional)
These variables exist, but are **managed from the interface**: `MIMIRSYNTH_DOC_MAX_MB`, `…_DOC_PART_MB`, `…_DOC_TEXT_MAX_MB`, `…_DOC_MIN_SIMILARITY`, `…_DOC_PASSAGES`, `…_DOC_SEARCH_TIMEOUT`, `…_INDEX_SYNC_MINUTES`, `…_INGEST_RETRIES`, `…_JOBS_KEEP_DAYS`, `…_JOBS_KEEP_SCHEDULED_DAYS`, `…_PASSWORD_MIN_LENGTH`, `…_LOGIN_MAX_ATTEMPTS`, `…_LOCKOUT_MINUTES`, `…_INVITE_DAYS`, `…_REQUIRE_2FA`, and the OIDC and SMTP ones (`…_OIDC_*`, `…_SMTP_*`). Full table in [[Settings reference]].
