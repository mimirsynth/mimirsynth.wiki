[English](REST-API) · **Español**

# API REST

Toda la funcionalidad de la interfaz está disponible por una API REST JSON bajo `/api`. Con la aplicación en marcha, la **documentación interactiva (OpenAPI)** está en `https://tu-servidor/docs`, con todos los parámetros y esquemas. Esta página es el mapa.

## Autenticación
- **Agentes y scripts:** cabecera `Authorization: Bearer mst_…` con un [token de API](Conectar-agentes). Un token está acotado a **un brain** y a un rol (máximo curador); no puede usar las rutas de administración de la instancia.
- **La interfaz web:** cookie de sesión firmada tras iniciar sesión.

Errores habituales: `401` (no autenticado o token inválido), `403` (rol insuficiente), `404` (no existe o no tienes acceso), `409` (conflicto, p. ej. duplicado), `422` (datos no válidos), `429` (demasiados intentos).

## Rutas por brain
Todas cuelgan de `/api/brains/{slug}/…`. El rol es el **mínimo** necesario.

| Área | Rutas | Rol |
|---|---|---|
| **Recall** | `POST /recall` | lector |
| **Índice de texto** | `GET /index/status` · `POST /index/sync` | lector · curador |
| **Resumen** | `GET /overview` · `GET /overview/activity` | lector |
| **Episodios** | `GET /episodes` · `GET /episodes/sources` · `GET /episodes/{uuid}` | lector |
| **Hechos** | `GET /facts` · `GET /facts/relations` · `GET /timeline` | lector |
| | `PATCH /facts/{uuid}` · `POST …/invalidate` · `POST …/reactivate` · `DELETE …` | curador |
| **Grafo y consulta** | `GET /graph` · `POST /query` (Cypher de solo lectura) | lector |
| **Propuestas** | `GET /proposals` · `GET /proposals/counts` · `GET /proposals/{id}` | colaborador |
| | `POST /proposals` | colaborador |
| | `POST /proposals/{id}/approve` · `…/reject` · `…/ingest` | curador |
| **Documentos** | `GET /docs` · `GET /docs/search` · `GET /docs/{id}` · `…/text` · `…/file` · `…/context` · `GET /docs/sources` | lector |
| | `POST /docs/uploads` (+ partes y `complete`) | colaborador |
| | `DELETE /docs/{id}` · `POST /docs/{id}/reindex` · fuentes (`/docs/sources`, escanear, wikis) | administrador |
| **Vocabulario** | `GET /vocabulary` · `GET /vocab/aliases` · `GET /vocab/types` · `GET /ontology` | lector |
| | alias, tipos, mover/fusionar, duplicados, ontología, corrector (`/retype`) | administrador |
| | `POST /vocab/ops/{id}/revert` | curador |
| **Trabajos** | `GET /jobs` · `GET /jobs/summary` · `GET /jobs/{id}` · `POST …/cancel` · `…/retry` | según el trabajo |
| **Miembros** | `GET/PUT /members` · `DELETE /members/{user_id}` | administrador |
| **Tokens** | `GET/POST /tokens` · `DELETE /tokens/{id}` | lector (de tu propio rol hacia abajo) |
| **Editar o borrar el brain** | `PATCH /brains/{slug}` · `POST /brains/{slug}/delete` | administrador · propietario |

## Rutas de cuenta y de instancia
| Área | Rutas |
|---|---|
| **Acceso** | `GET /auth/options` · `POST /auth/login` · `POST /auth/mfa` · `POST /auth/logout` · `POST /auth/forgot` · `GET /auth/token/{código}` · `POST /auth/accept` · `POST /auth/setup` |
| **Mi cuenta** | `GET /me` · `GET/PATCH /me/profile` · `POST/DELETE /me/avatar` · `POST /me/password` · `GET /me/tokens` · `GET /me/activity` · `POST /me/sessions/revoke-others` · `GET /me/2fa` y las de alta/baja del doble factor |
| **Brains** | `GET /brains` · `POST /brains` (administrador de la instancia) |
| **Administración** (administrador de la instancia) | `GET/POST /admin/users` y las acciones por usuario · `GET /settings` · `PUT/DELETE /settings/{clave}` · `POST /settings/smtp/test` · `POST /settings/oidc/test` · `GET/POST /llm-engines`, `/embedding-engines`, `/decision-engines` (+ probar, por defecto) · `GET/POST /doc-roots` · `GET /audit` · `GET /ai-status` |
| **Públicas** | `GET /health` · `GET /config` |

## Convenciones
- Fechas en ISO 8601 con zona horaria.
- Listas paginadas: `limit` y `offset`, y devuelven `total`.
- Los textos de error vienen en español en el campo `detail`.
- La API **puede cambiar entre versiones 0.x**: fija la versión de MimirSynth que usas.

## Ejemplos
Ver [[Conectar agentes]] (recall y propuestas) y [[Memoria documental]] (búsqueda de documentos).
