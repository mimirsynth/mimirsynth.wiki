[English](Upgrade-and-backups) · **Español**

# Actualización y copias de seguridad

## Actualizar
```bash
cd mimirsynth
# 1. copia de seguridad (ver abajo)
docker compose pull        # o `git pull` + `--build` si construyes desde el código
docker compose --profile bundled up -d
```
Las **migraciones** de la base de datos se aplican solas al arrancar. Tu `.env` y tus volúmenes no se tocan. Revisa antes las [releases](https://github.com/MimirSynth/mimirsynth/releases) por si alguna requiere un paso manual.

Comprueba que sigue sano: `docker compose ps` y `curl -s http://localhost:8000/api/health`.

## Qué hay que guardar
Tres cosas, que deben ser coherentes entre sí (tómalas en el mismo momento):

| Qué | Contiene | Cómo |
|---|---|---|
| **PostgreSQL** | usuarios, brains, miembros, propuestas, auditoría, ajustes, índices de texto y de documentos | `docker compose exec -T postgres pg_dump -U mimirsynth mimirsynth > mimirsynth.sql` |
| **Volumen `docstore`** | los originales de los documentos subidos | copia del volumen (p. ej. `docker run --rm -v mimirsynth_docstore:/d -v $PWD:/b busybox tar czf /b/docstore.tgz -C /d .`) |
| **FalkorDB** (`graphdata`) | el conocimiento (episodios, entidades, hechos) | copia del volumen, o un volcado RDB con `redis-cli` |

Guarda además tu **`.env`**, y en particular `MIMIRSYNTH_SESSION_SECRET`: sin él no se pueden descifrar las claves de los proveedores, la contraseña SMTP ni el secreto OIDC guardados en la base de datos (tendrías que volver a introducirlos).

Los nombres de los volúmenes llevan el prefijo del proyecto de Compose (normalmente el nombre de la carpeta); míralos con `docker volume ls`.

## Qué se puede reconstruir
- El **índice de texto de los episodios** se regenera desde el grafo («Reindexar ahora» en [[Preguntar]]).
- El **índice de documentos** se regenera desde los originales del almacén (reindexar el documento).
- No se puede reconstruir: el grafo en sí, ni los usuarios y permisos, ni los ficheros subidos.

## Restaurar
1. Instala la misma versión (o una posterior) con el mismo `.env`.
2. Arranca solo la base de datos: `docker compose up -d postgres`.
3. Restaura el volcado: `docker compose exec -T postgres psql -U mimirsynth mimirsynth < mimirsynth.sql`.
4. Devuelve los volúmenes `docstore` y `graphdata`.
5. Arranca todo: `docker compose --profile bundled up -d`.

## Buenas prácticas
- Automatiza la copia (cron o el planificador de tu sistema) y **prueba una restauración** de vez en cuando.
- Guarda las copias fuera del servidor.
- Haz siempre una copia antes de actualizar.
