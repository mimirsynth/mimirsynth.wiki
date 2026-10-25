[English](Jobs) · **Español**

# Trabajos

La **cola de trabajos**: todo lo que la aplicación hace **en segundo plano** en el brain activo. Sirve para ver si algo va lento, fallar o esperar, y para reintentar o cancelar.

## Qué es un trabajo
Cualquier tarea que tarda lo suficiente como para no hacerse en la propia petición:
- **Ingesta** de una propuesta aprobada (el LLM extrae entidades y hechos).
- **Indexación** de un documento (trocear, calcular embeddings).
- **Escaneo** de una carpeta o sincronización de una wiki.
- **Análisis** del corrector de tipos.
- Tareas de mantenimiento del sistema (por ejemplo, la purga de trabajos antiguos).

## La lista
Cada trabajo muestra su **tipo**, su **título**, su **estado**, su **progreso** (hecho / total, con barra), quién lo lanzó (o «sistema» si fue automático) y las fechas.

| Estado | Significado |
|---|---|
| En cola | Esperando turno («esperando turno») |
| En curso | Ejecutándose, con su progreso |
| Terminado | Acabó bien |
| Fallido | Acabó con error (se ve el motivo) |
| Cancelado | Lo paraste tú |

Filtros: **Estado** (con contadores) y **Tipo**. Cada columna se puede ordenar y filtrar.

## Reescaneos agrupados
Los reescaneos programados de las carpetas se repiten sin cesar y casi nunca encuentran nada. Para no llenar la lista de ruido, las ejecuciones **seguidas e idénticas** que acabaron bien, lanzadas por el sistema, se **pliegan en una sola fila**: «Escaneo programado de carpeta · 20 ejecuciones seguidas sin incidencias», con el rango de fechas. Pulsa **Mostrar N** para desplegarlas y **Ocultar** para plegarlas. Los trabajos fallidos, los reintentos y lo que lanza una persona **siempre se muestran sueltos**.

## Detalle de un trabajo
Al pulsarlo se abre un panel con:
- Fechas de creación, inicio y fin, y **duración**.
- Quién lo lanzó y, si es un reintento, de cuál.
- Los **parámetros** con los que se lanzó.
- El **registro** paso a paso con la hora de cada línea.
- El **error** si falló.

## Acciones
- **Cancelar:** para un trabajo en cola o en curso (se detiene en el siguiente punto seguro).
- **Reintentar:** lanza un trabajo nuevo con los mismos parámetros. Aparece como «reintento de #N».
Necesitas rol suficiente para la acción original (por ejemplo, administrador para las de documentos).

## Retención
Para no llenar la base de datos:
- Los reescaneos programados terminados **sin incidencias** se borran a los **7 días**.
- El resto de trabajos terminados, fallidos y cancelados se conservan **60 días**.
La purga corre al arrancar y cada hora. Ambos plazos se cambian en [[Recuerdo e ingesta]].

## Si algo se atasca
- Un trabajo «En curso» durante mucho tiempo suele estar esperando al LLM (límite de peticiones del proveedor): se reintenta solo varias veces antes de fallar. Revisa [[Proveedores de IA]].
- Si el servicio se reinicia con trabajos a medias, al arrancar se marcan como **fallidos («interrumpido por un reinicio del servicio»)** y los de tipo idempotente (como los escaneos) se relanzan solos; los demás puedes reintentarlos a mano.
- Muchos fallos seguidos con el mismo error: mira el registro del trabajo y [[Solución de problemas]].
