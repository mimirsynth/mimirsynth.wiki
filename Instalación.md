[English](Installation) · **Español**

# Instalación

## Requisitos
- **Docker** con Compose v2 y unos **2 GB de RAM** libres para la aplicación, PostgreSQL y FalkorDB.
- Un endpoint **compatible con OpenAI** para **embeddings** y otro para el **LLM** de extracción. Pueden ser locales (Ollama, vLLM…) o de un proveedor en la nube. Se configuran después, en la interfaz.
- Un puerto libre (por defecto el 8000).

## Qué se instala
El `docker-compose.yml` define:
- **mimirsynth**: la API y la interfaz en un solo contenedor (sin privilegios, sistema de ficheros de solo lectura).
- **postgres**: PostgreSQL con la extensión pgvector (usuarios, brains, propuestas, índices de texto y de documentos).
- **falkordb** (perfil `bundled`, opcional): el motor de grafos. Si ya tienes un FalkorDB, no actives el perfil y apunta `MIMIRSYNTH_FALKOR_HOST` a él.

PostgreSQL y FalkorDB **no publican puertos** fuera de la red de Compose.

## Pasos
```bash
mkdir mimirsynth && cd mimirsynth
curl -fsSLO https://github.com/MimirSynth/mimirsynth/releases/latest/download/docker-compose.yml
curl -fsSL https://github.com/MimirSynth/mimirsynth/releases/latest/download/env.example -o .env
```
Edita `.env`. Lo imprescindible:

| Variable | Qué poner |
|---|---|
| `POSTGRES_PASSWORD` | Una contraseña (`openssl rand -hex 32`) |
| `MIMIRSYNTH_SESSION_SECRET` | Otro secreto largo y aleatorio. **Guárdalo**: firma las sesiones y cifra los secretos de la base de datos |

Opcionales frecuentes: `MIMIRSYNTH_PORT`, `MIMIRSYNTH_PUBLIC_URL`, `MIMIRSYNTH_COOKIE_SECURE`, `MIMIRSYNTH_EMBEDDING_BASE_URL`, `MIMIRSYNTH_FALKOR_HOST`. Lista completa en [[Variables de entorno]].

> **No pongas comentarios al final de una línea de valor** en `.env` (`CLAVE=valor  # comentario`): Docker Compose los leería como parte del valor.

Arranca:
```bash
docker compose --profile bundled up -d
```
La primera vez descarga la imagen publicada (`ghcr.io/mimirsynth/mimirsynth`, para amd64 y arm64). Para fijar una versión, pon `MIMIRSYNTH_VERSION=0.5.0` en `.env`. Comprueba que está sano:
```bash
docker compose ps                       # los tres servicios en "healthy"
curl -s http://localhost:8000/api/health   # {"ok":true,...}
```

## Primer arranque
Una instancia sin administradores imprime un **código de instalación** en su registro y muestra un asistente en la web:
```bash
docker compose logs mimirsynth | grep -A3 "PRIMER ARRANQUE"
```
El código solo existe mientras no haya ningún administrador (si lo pierdes, reinicia el contenedor para generar otro). Abre la aplicación, pégalo y crea la cuenta de administrador.

## Después de instalar
1. Configura los modelos: [[Proveedores de IA]].
2. Crea un brain: [[Administrar brains y miembros]].
3. Si vas a exponerlo, ponlo detrás de HTTPS: [[HTTPS y proxy inverso]].
4. Configura el correo y los usuarios: [[Correo SMTP]], [[Administrar usuarios]].
5. Planifica las copias de seguridad: [[Actualización y copias de seguridad]].

## Instalar sin FalkorDB incluido
Si ya tienes un FalkorDB (por ejemplo, el de un Graphiti existente), no uses `--profile bundled`:
```bash
# en .env
MIMIRSYNTH_FALKOR_HOST=mi-falkordb
MIMIRSYNTH_FALKOR_PORT=6379
# opcional: adoptar sus grafos como brains en el primer arranque
MIMIRSYNTH_BOOTSTRAP_GRAPHS=docs:Documentación,equipo:Equipo
docker compose up -d
```
El formato es `slug:Nombre`. Solo se aplica en el primer arranque (cuando aún no hay ningún brain). Los slugs deben ser minúsculas, números y guiones.

## Modo desarrollo (sin inicio de sesión)
`MIMIRSYNTH_AUTH_MODE=off` desactiva el inicio de sesión y convierte a todo el mundo en administrador local. **Solo para desarrollo en tu máquina**; nunca lo uses en un servidor accesible.
