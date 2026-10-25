[English](Environment-variables) · **Español**

# Variables de entorno

El entorno (`.env`) lleva **solo lo necesario para arrancar y conectar**. Todo lo demás se cambia en [Administración](Visión-general-de-la-administración) y se aplica sin reiniciar; si una variable equivalente existe, solo hace de **valor por defecto** (ver [[Referencia de ajustes]]).

Plantilla comentada: [`.env.example`](https://github.com/MimirSynth/mimirsynth/blob/main/.env.example). Cópiala a `.env`, que **no se sube al repositorio**.

> **Sin comentarios al final de línea.** `CLAVE=valor  # comentario` hace que Docker Compose lea el comentario como parte del valor. Pon los comentarios en su propia línea.

## Obligatorias
| Variable | Descripción |
|---|---|
| `POSTGRES_PASSWORD` | Contraseña de PostgreSQL. Genérala con `openssl rand -hex 32` |
| `MIMIRSYNTH_SESSION_SECRET` | Firma las sesiones y **cifra** los secretos guardados en la base de datos. **Guárdala**; si cambia hay que reintroducir esos secretos. La aplicación **no arranca** con el valor por defecto en modo con login |

## Conexión y arranque
| Variable | Por defecto | Descripción |
|---|---|---|
| `MIMIRSYNTH_PORT` | `8000` | Puerto del host en el que se publica la aplicación (solo con Docker Compose) |
| `MIMIRSYNTH_FALKOR_HOST` | `falkordb` (compose) / `localhost` | Host de FalkorDB |
| `MIMIRSYNTH_FALKOR_PORT` | `6379` | Puerto de FalkorDB |
| `MIMIRSYNTH_DATABASE_URL` | SQLite local (compose lo fija a PostgreSQL) | Base de datos del plano de control. En producción, PostgreSQL con pgvector (`postgresql+psycopg://…`) |
| `MIMIRSYNTH_BOOTSTRAP_GRAPHS` | vacío | Grafos existentes a adoptar como brains **solo en el primer arranque**: `slug:Nombre,otro:Otro`. Las entradas con formato inválido se ignoran con un aviso |
| `MIMIRSYNTH_DEFAULT_GRAPH` | `default` | Grafo por defecto |
| `MIMIRSYNTH_STATIC_DIR` | — | Carpeta de la web compilada (la fija la imagen Docker) |
| `MIMIRSYNTH_CORS_ORIGINS` | `*` | Orígenes CORS permitidos. Con `*` solo se admite `http://localhost:5173` (desarrollo). Solo hace falta tocarlo si sirves la web desde otro dominio |

## Acceso y direcciones
| Variable | Por defecto | Descripción |
|---|---|---|
| `MIMIRSYNTH_AUTH_MODE` | `local` | `local`: cuentas propias (y OIDC si se configura). `off`: **solo desarrollo**, sin login, todos son administradores |
| `MIMIRSYNTH_PUBLIC_URL` | vacío | URL pública (OIDC y enlaces de invitación) |
| `MIMIRSYNTH_COOKIE_SECURE` | `false` | `true` si sirves por HTTPS |
| `MIMIRSYNTH_ADMIN_EMAILS` | vacío | Emails que se dan de alta como administrador al entrar por OIDC |
| `MIMIRSYNTH_OIDC_*` | — | **Solo se leen una vez**, en el primer arranque tras actualizar a la 0.5, para importar el proveedor que tuvieras como `oidc`. Después los proveedores se gestionan en Administración → Identidad y estas variables se pueden quitar |

## Motores por defecto
Se usan **solo si aún no hay un motor configurado en la interfaz** ([[Proveedores de IA]]).
| Variable | Por defecto | Descripción |
|---|---|---|
| `MIMIRSYNTH_EMBEDDING_BASE_URL` | `http://host.docker.internal:11434/v1` (compose) | Endpoint de embeddings. Debe ser el mismo que use Graphiti sobre ese FalkorDB |
| `MIMIRSYNTH_EMBEDDING_MODEL` | `nomic-embed-text` | Modelo |
| `MIMIRSYNTH_EMBEDDING_API_KEY` | vacío | Clave |
| `MIMIRSYNTH_EMBEDDING_DIM` | `768` | Dimensión del modelo |
| `MIMIRSYNTH_LLM_BASE_URL` | vacío | Endpoint del LLM. **Vacío = ingesta desactivada** |
| `MIMIRSYNTH_LLM_API_KEY` | vacío | Clave |
| `MIMIRSYNTH_LLM_MODEL` | vacío | Modelo |
| `MIMIRSYNTH_LLM_SMALL_MODEL` | vacío | Modelo pequeño opcional (por defecto el mismo) |
| `MIMIRSYNTH_INGEST_CONCURRENCY` | `2` | Llamadas simultáneas al LLM por ingesta. **Solo se lee al arrancar**; bájala si tu proveedor limita las peticiones |

## Documentos
| Variable | Por defecto | Descripción |
|---|---|---|
| `MIMIRSYNTH_SOURCES_DIR` | `./sources` | Carpeta del **host** montada en solo lectura en `/sources` (solo Compose) |
| `MIMIRSYNTH_DOC_STORE` | `/data/documents` | Volumen con los originales subidos. **Entra en las copias de seguridad** |
| `MIMIRSYNTH_DOC_ROOTS_BASE` | `/sources` | Las raíces de carpetas solo pueden estar bajo esta ruta |

## Valores por defecto de ajustes (opcionales)
Estas variables existen, pero **se gestionan desde la interfaz**: `MIMIRSYNTH_DOC_MAX_MB`, `…_DOC_PART_MB`, `…_DOC_TEXT_MAX_MB`, `…_DOC_MIN_SIMILARITY`, `…_DOC_PASSAGES`, `…_DOC_SEARCH_TIMEOUT`, `…_INDEX_SYNC_MINUTES`, `…_INGEST_RETRIES`, `…_JOBS_KEEP_DAYS`, `…_JOBS_KEEP_SCHEDULED_DAYS`, `…_PASSWORD_MIN_LENGTH`, `…_LOGIN_MAX_ATTEMPTS`, `…_LOCKOUT_MINUTES`, `…_INVITE_DAYS`, `…_REQUIRE_2FA`, y las de OIDC y SMTP (`…_OIDC_*`, `…_SMTP_*`). Tabla completa en [[Referencia de ajustes]].
