[English](Recall-and-ingestion) · **Español**

# Recuerdo e ingesta

Dos secciones del grupo **Sistema** de la administración (solo el administrador de la instancia).

## Recuerdo (recall)
Controla cómo se mezclan los **documentos** en el recall que reciben los agentes, y el índice de texto.

| Ajuste | Por defecto | Rango | Qué hace |
|---|---|---|---|
| **Similitud mínima de un pasaje** | 0,66 | 0–1 | Coseno mínimo para que un pasaje documental entre en el recall |
| **Pasajes documentales por recall** | 2 | 0–10 | Máximo de pasajes de documentos que acompañan a los hechos. **0 desactiva** los documentos en el recall |
| **Tiempo máximo de la búsqueda documental** | 0,6 s | 0,1–10 | Si tarda más, el recall responde **sin documentos** (los hechos no se retrasan) |
| **Sincronización del índice de texto** | 10 min | 0–1440 | Cada cuánto se copia el texto de los episodios al índice. **0 = desactivada** |

### Calibrar la similitud
La similitud depende del **modelo de embeddings**. Con `nomic-embed-text` funciona bien 0,66. Si cambias de modelo, recalíbrala:
- Muy baja → entran pasajes poco relacionados («ruido»).
- Muy alta → no entra casi ninguno.
Prueba con preguntas reales en [[Preguntar]] y mira si aparece la sección «Documentos» y si es pertinente.

### Presupuesto del recall documental
Los pasajes se limitan en **número** (2 por defecto), en **tamaño** (~600 tokens en total) y en **tiempo**. Un agente puede pedir `docs: 0` en una petición concreta para no recibirlos.

### El índice de texto de episodios
Copia el texto de los episodios de FalkorDB a PostgreSQL, troceado, con vectores y búsqueda de texto completo. Se mantiene al día solo con la sincronización periódica; los curadores pueden forzarlo con **Reindexar ahora** en [[Preguntar]]. Se puede **reconstruir** siempre desde el grafo.

## Ingesta y trabajos
| Ajuste | Por defecto | Rango | Qué hace |
|---|---|---|---|
| **Reintentos de la ingesta** | 4 | 1–20 | Intentos cuando el modelo responde con límite de tasa o un error transitorio |
| **Conservar trabajos terminados** | 60 días | 1–3650 | Pasado este plazo se borran los trabajos terminados, fallidos y cancelados |
| **Conservar reescaneos programados** | 7 días | 1–365 | Los reescaneos automáticos **sin incidencias** son ruido (uno cada pocos minutos): se borran antes |

La purga corre al arrancar y cada hora. Más sobre la cola en [[Trabajos]].

> La **concurrencia** de las llamadas al LLM durante una ingesta se fija con una variable de entorno al arrancar (no se cambia en caliente). Ver [[Variables de entorno]].
