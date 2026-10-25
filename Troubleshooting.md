**English** · [Español](Soluci%C3%B3n-de-problemas)

# Troubleshooting

First, look at the state: `docker compose ps`, `docker compose logs mimirsynth --tail 100` and `curl http://localhost:8000/api/health`. Then look for your symptom.

## Startup and installation
| Symptom | Cause and solution |
|---|---|
| `define POSTGRES_PASSWORD` / `define MIMIRSYNTH_SESSION_SECRET` | They are missing from `.env`. Set them |
| The application stops on start with an error about `MIMIRSYNTH_SESSION_SECRET` | With sign-in on, the default secret is not accepted: set a random one |
| Brains with odd names appear on first start | A trailing comment on the `MIMIRSYNTH_BOOTSTRAP_GRAPHS` line in `.env`. Remove line-end comments ([[Environment variables]]) |
| `bind: address already in use` | Port 8000 is taken: change `MIMIRSYNTH_PORT` |
| A service "unhealthy" | `docker compose logs <service>`. PostgreSQL/FalkorDB take a few seconds; if it persists, check memory and disk space |
| I cannot find the installation code | It only appears while there are no administrators; restart the container to generate a new one |
| The only administrator lost access | In the database, set `is_admin = false` for that user and restart: the first-start wizard returns |

## Signing in
| Symptom | Cause and solution |
|---|---|
| "Incorrect email or password, or account temporarily locked" | Wrong password, disabled account or locked after several attempts. Wait out the lockout time or ask an administrator to unlock it |
| "Too many attempts" | IP/account limit; wait a few minutes |
| The session is lost on reload (with HTTPS) | Use `MIMIRSYNTH_COOKIE_SECURE=true` only if you serve over HTTPS; and a correct `MIMIRSYNTH_PUBLIC_URL` |
| The recovery email does not arrive | SMTP not configured, or request limit. See [[SMTP email]] |
| The invitation link "is not valid or has expired" | Used, expired (7 days) or replaced by a newer one: generate another ([[Administer users]]) |
| It asks for a 6-digit code and I cannot | Use a recovery code, or have an administrator remove your two-factor |
| The OIDC button fails | See the table in [[OIDC identity]] |

## Memory
| Symptom | Cause and solution |
|---|---|
| Approved proposals not ingested ("Approved") | No LLM configured: [[AI providers]] |
| **Failed** ingestions with "rate limit" | Your provider limits requests. Lower concurrency (`MIMIRSYNTH_INGEST_CONCURRENCY`) and/or raise retries ([[Recall and ingestion]]); retry from [[Proposals]] |
| Failed ingestions with invalid JSON or empty answers | A "reasoning" model that does not return JSON. Use another model or a proxy that disables *thinking* |
| The proposal is ingested but produces 0 facts | Text with no concrete information, or failed extraction: check the [[Journal]] and [[Writing good memory]] |
| Recall returns nothing | Empty brain, embeddings down or index not synchronised. [[Ask]]: look at the index status and "Reindex now" |
| Embedding dimension errors | The embedding model changed relative to the stored vectors. The model cannot be changed without reindexing |
| "text index disabled" | The instance has no PostgreSQL with pgvector (e.g. development SQLite) |

## Documents
| Symptom | Cause and solution |
|---|---|
| A document stays "with error" | Hover the state or open the detail to see the reason. Causes: excessive size, PDF without text, embeddings down |
| Upload fails with large files | Your proxy limits request size: lower "Size of each part" ([[Folders and limits]]) |
| "No authorised folders" | The instance administrator must register roots in [[Folders and limits]] |
| A scheduled scan fails with an empty folder | Protection: the volume was probably unmounted. Check the mount. A manual scan does empty the index |
| A wiki "cuts" the scan halfway | Expired key, outage or the wiki's rate limit. Nothing is deleted; check the key and rescan |

## Performance
- **Slow ingestion:** depends on the LLM. A faster model or more concurrency (if your provider allows it) speeds it up.
- **Slow interface with lots of data:** use filters and dates in [[Facts]] and reduce the "seeds" of the [[Graph]].
- **Growing disk:** check the documents volume and the [[Jobs]] retention.

## How to ask for help
Open an [issue](https://github.com/MimirSynth/mimirsynth/issues) with: MimirSynth version, what you expected and what happened, and the steps to reproduce. **Check that logs contain no secrets** before pasting them. For vulnerabilities, use the [private security advisory](https://github.com/MimirSynth/mimirsynth/security/advisories/new), not a public issue.
