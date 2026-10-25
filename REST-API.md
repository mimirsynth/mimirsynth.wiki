**English** · [Español](API-REST)

# REST API

All of the interface's functionality is available through a JSON REST API under `/api`. With the application running, the **interactive documentation (OpenAPI)** is at `https://your-server/docs`, with all parameters and schemas. This page is the map.

## Authentication
- **Agents and scripts:** header `Authorization: Bearer mst_…` with an [API token](Connect-agents). A token is scoped to **one brain** and a role (maximum curator); it cannot use the instance administration routes.
- **The web interface:** a signed session cookie after signing in.

Common errors: `401` (not authenticated or invalid token), `403` (insufficient role), `404` (does not exist or you have no access), `409` (conflict, e.g. duplicate), `422` (invalid data), `429` (too many attempts).

## Per-brain routes
All hang off `/api/brains/{slug}/…`. The role is the **minimum** needed.

| Area | Routes | Role |
|---|---|---|
| **Recall** | `POST /recall` | reader |
| **Text index** | `GET /index/status` · `POST /index/sync` | reader · curator |
| **Overview** | `GET /overview` · `GET /overview/activity` | reader |
| **Episodes** | `GET /episodes` · `GET /episodes/sources` · `GET /episodes/{uuid}` | reader |
| **Facts** | `GET /facts` · `GET /facts/relations` · `GET /timeline` | reader |
| | `PATCH /facts/{uuid}` · `POST …/invalidate` · `POST …/reactivate` · `DELETE …` | curator |
| **Graph and query** | `GET /graph` · `POST /query` (read-only Cypher) | reader |
| **Proposals** | `GET /proposals` · `GET /proposals/counts` · `GET /proposals/{id}` | contributor |
| | `POST /proposals` | contributor |
| | `POST /proposals/{id}/approve` · `…/reject` · `…/ingest` | curator |
| **Documents** | `GET /docs` · `GET /docs/search` · `GET /docs/{id}` · `…/text` · `…/file` · `…/context` · `GET /docs/sources` | reader |
| | `POST /docs/uploads` (+ parts and `complete`) | contributor |
| | `DELETE /docs/{id}` · `POST /docs/{id}/reindex` · sources (`/docs/sources`, scan, wikis) | administrator |
| **Vocabulary** | `GET /vocabulary` · `GET /vocab/aliases` · `GET /vocab/types` · `GET /ontology` | reader |
| | aliases, types, move/merge, duplicates, ontology, corrector (`/retype`) | administrator |
| | `POST /vocab/ops/{id}/revert` | curator |
| **Jobs** | `GET /jobs` · `GET /jobs/summary` · `GET /jobs/{id}` · `POST …/cancel` · `…/retry` | depends on the job |
| **Members** | `GET/PUT /members` · `DELETE /members/{user_id}` | administrator |
| **Tokens** | `GET/POST /tokens` · `DELETE /tokens/{id}` | reader (from your own role down) |
| **Edit or delete the brain** | `PATCH /brains/{slug}` · `POST /brains/{slug}/delete` | administrator · owner |

## Account and instance routes
| Area | Routes |
|---|---|
| **Access** | `GET /auth/options` · `POST /auth/login` · `POST /auth/mfa` · `POST /auth/logout` · `POST /auth/forgot` · `GET /auth/token/{code}` · `POST /auth/accept` · `POST /auth/setup` |
| **My account** | `GET /me` · `GET/PATCH /me/profile` · `POST/DELETE /me/avatar` · `POST /me/password` · `GET /me/tokens` · `GET /me/activity` · `POST /me/sessions/revoke-others` · `GET /me/2fa` and the two-factor enable/disable ones |
| **Brains** | `GET /brains` · `POST /brains` (instance administrator) |
| **Administration** (instance administrator) | `GET/POST /admin/users` and the per-user actions · `GET /settings` · `PUT/DELETE /settings/{key}` · `POST /settings/smtp/test` · `POST /settings/oidc/test` · `GET/POST /llm-engines`, `/embedding-engines`, `/decision-engines` (+ test, default) · `GET/POST /doc-roots` · `GET /audit` · `GET /ai-status` |
| **Public** | `GET /health` · `GET /config` |

## Conventions
- Dates in ISO 8601 with time zone.
- Paginated lists: `limit` and `offset`, and they return `total`.
- Error texts are in Spanish in the `detail` field (the interface translates them).
- The API **may change between 0.x versions**: pin the MimirSynth version you use.

## Examples
See [[Connect agents]] (recall and proposals) and [[Document memory]] (document search).
