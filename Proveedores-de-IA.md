[English](AI-providers) · **Español**

# Proveedores de IA

Tres secciones de la administración: **Modelo LLM**, **Embeddings** y **Decisor**. Cada una es una tabla de **motores**: un motor es la combinación de un *endpoint*, una clave y un modelo. MimirSynth habla con cualquier servicio **compatible con la API de OpenAI** (Ollama, vLLM, LM Studio, OpenAI, OpenRouter, un gateway propio…).

En la parte superior de cada sección ves el **estado** de los tres proveedores («LLM: OK · nombre», «sin configurar», «caído · error…») y un botón **Comprobar**.

## Para qué sirve cada uno
| Motor | Obligatorio | Qué hace |
|---|---|---|
| **LLM** | Sí, para ingerir | Lee las propuestas aprobadas y **extrae entidades y hechos** (usa la librería Graphiti). Sin él, las propuestas aprobadas se quedan en «Aprobadas». |
| **Embeddings** | Sí, para buscar | Convierte textos en vectores para el **recall** y la búsqueda de documentos. |
| **Decisor** | No | Modelo de **decisión cerrada** (elige entre opciones con probabilidad): triaje automático de propuestas y [[Corrector de tipos]]. Sin él, todo pasa por un curador. |

## Añadir un motor
Botón **Añadir motor**. Campos:
- **Endpoint (base URL):** la dirección de la API, normalmente terminada en `/v1` (`http://ollama:11434/v1`, `https://api.openai.com/v1`…).
- **Clave de API:** se guarda **cifrada**. Para un servicio local sin autenticación suele valer cualquier texto. Al editar, vacío = conservar la actual.
- **Cargar modelos:** pide al endpoint la lista de modelos disponibles. Si el endpoint no la ofrece, escribe el nombre a mano.
- **Modelo:** el modelo a usar.
- **Modelo pequeño (solo LLM, opcional):** para tareas ligeras; por defecto el mismo.
- **Umbral de confianza (solo Decisor):** entre 0,50 y 0,99 (por defecto 0,80). Por debajo, la propuesta va a revisión humana.
- **Nombre** y **Activado**.
Pulsa **Guardar**. Después **Probar** hace una llamada real: el resultado («OK…» o el error) aparece bajo el motor.

## La tabla
Columnas: nombre, endpoint, modelo (con la dimensión en embeddings y el umbral en decisores) y **estado** (*por defecto*, *desactivado*, *sin clave*). Acciones por fila: **Probar**, **Por defecto**, **Editar**, **Borrar**.

Puede haber **varios motores** de cada tipo; el marcado como **Por defecto** es el que se usa. Al **borrar** un motor, los brains que lo usaban pasan al motor por defecto, o a las variables de entorno si no hay otro.

## Variables de entorno como respaldo
Si aún no hay ningún motor en la interfaz, MimirSynth usa `MIMIRSYNTH_LLM_*` y `MIMIRSYNTH_EMBEDDING_*` ([[Variables de entorno]]). Añade ahí tu motor para gestionarlo desde la interfaz.

## Embeddings: la decisión que no se puede deshacer
**El modelo y la dimensión de un motor de embeddings no se pueden cambiar** una vez creado: los vectores ya guardados dependen de él, y vectores de modelos distintos no son comparables. Si necesitas cambiar de modelo, hay que **reindexar todo** (episodios y documentos) con el nuevo.
- Elige un modelo de calidad desde el principio. `nomic-embed-text` (768 dimensiones) es una opción local y ligera.
- **Debe ser el mismo modelo** que use Graphiti sobre ese FalkorDB si ya tienes otro Graphiti escribiendo en él.
- El umbral de **similitud mínima** de los documentos ([[Recuerdo e ingesta]]) depende del modelo: recalíbralo si lo cambias.

## Consejos para el LLM
- Para extraer bien hechos conviene un modelo **capaz** (no el más pequeño).
- **Modelos «razonadores»:** algunos devuelven el razonamiento en lugar del JSON y la extracción falla con respuestas vacías. Si ocurre, usa un proxy que desactive el *thinking* o un modelo no razonador.
- **Límites de peticiones:** si tu proveedor limita, la ingesta reintenta varias veces (ver *Reintentos de la ingesta* en [[Recuerdo e ingesta]]) y reduce la concurrencia.
- Un proveedor en la nube recibe el **texto de tus propuestas y episodios**. Si es información sensible, usa un modelo local.

## Consejos para el decisor
- Funciona bien con modelos pequeños (responde pocas opciones).
- Empieza con un **umbral alto (0,9)** para que apruebe solo lo evidente; bájalo si ves que deriva demasiado a revisión.
- Nunca rechaza por su cuenta: lo dudoso va a un curador.
