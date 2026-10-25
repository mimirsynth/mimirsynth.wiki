[English](Cypher-query) · **Español**

# Consulta Cypher

Consola para lanzar consultas **Cypher de solo lectura** directamente contra el grafo del brain. Es una herramienta para usuarios avanzados: cuando la interfaz no ofrece la vista que necesitas.

## Cómo se usa
1. Escribe la consulta en el área de texto (o elige una de **Ejemplos**).
2. Pulsa **Ejecutar** o `Ctrl+Enter`.
3. El resultado aparece en una tabla. Debajo ves el número de filas y los milisegundos.
4. **Historial** guarda tus consultas anteriores para repetirlas.

## Límites y seguridad
- **Solo lectura:** cualquier consulta que intente escribir (CREATE, DELETE, SET, MERGE…) se rechaza.
- **Máximo 500 filas:** si hay más, el resultado se recorta y se avisa.
- **Tiempo máximo de 15 segundos** por consulta.
- Solo ves el grafo del brain activo.

## Ejemplos incluidos
| Ejemplo | Para qué |
|---|---|
| Hechos invalidados recientes | Qué ha dejado de ser cierto últimamente |
| Vecindad de una entidad | Todos los hechos de una entidad por nombre |
| Entidades más conectadas | Ranking por número de hechos |
| Episodios más recientes | Qué se ha ingerido últimamente |
| Hechos por tipo de relación | Cuántos hechos hay por relación |

## Modelo de datos (para escribir tus consultas)
- Las entidades son nodos `:Entity` con propiedades como `uuid`, `name`, `summary`.
- Los episodios son nodos `:Episodic` con `name`, `content`, `created_at`.
- Los hechos son aristas `:RELATES_TO` entre entidades, con `name` (tipo de relación), `fact` (el texto), `valid_at`, `invalid_at`, `created_at`.
- Un hecho **vigente** tiene `invalid_at IS NULL`.

```cypher
// Hechos que dejaron de ser ciertos este año, con sus entidades
MATCH (a:Entity)-[r:RELATES_TO]->(b:Entity)
WHERE r.invalid_at IS NOT NULL AND r.invalid_at >= '2026-01-01'
RETURN a.name AS origen, r.name AS relacion, b.name AS destino, r.invalid_at
ORDER BY r.invalid_at DESC LIMIT 50
```
