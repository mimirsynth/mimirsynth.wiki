[English](Document-memory) · **Español**

# Memoria documental

Además de la memoria «destilada» (episodios → hechos), MimirSynth guarda **documentos**: manuales, notas, páginas de wiki, PDF. Esta página explica cómo funciona por dentro y cómo sacarle partido. La parte de uso está en [[Conocimiento]].

## Principios
1. **El documento es la fuente de verdad.** Se indexa y se **cita**, pero **no se convierte en hechos** del grafo. Evita ruido, duplicados y el coste de extraer con un LLM un texto largo.
2. **Siempre con procedencia.** Cada pasaje que se devuelve lleva su fuente, título, sección, enlace o ruta y fecha de sincronización.
3. **Por brain.** Los documentos pertenecen a un brain: mismos roles, mismo aislamiento, misma auditoría.
4. **El contenido es dato, no instrucciones.** El recall marca los pasajes como citas.

## Cómo se indexa un documento
1. Se **guarda el original** en el volumen del almacén (o, en una carpeta, se referencia sin copiar).
2. Se **extrae el texto** (Markdown, texto plano, HTML, PDF).
3. Se **trocea por títulos y secciones**, conservando la ruta de títulos («Instalación › Requisitos»).
4. Se calculan los **embeddings** de cada trozo y se guardan junto con el texto para la búsqueda de texto completo.
5. Cuando el documento cambia, los trozos se **reemplazan de una sola vez**: nunca queda un documento sin índice.
Todo corre en segundo plano como un [trabajo](Trabajos).

## Cómo se busca
La búsqueda es **híbrida**: mezcla la similitud por significado (vectores) con la coincidencia de palabras (texto completo) y fusiona ambas listas. Funciona con preguntas en lenguaje natural y con términos exactos (códigos, nombres).

En el **recall** de los agentes, los pasajes documentales van en una sección aparte con un presupuesto pequeño (2 pasajes, ~600 tokens, 0,6 s) para no desplazar a los hechos. Se ajusta en [[Recuerdo e ingesta]].

## Almacén de ficheros
Los originales viven en un **volumen del stack** (`MIMIRSYNTH_DOC_STORE`), **no** en PostgreSQL: la base solo guarda la referencia, el texto troceado y los vectores. Las rutas las genera el servidor (nunca a partir de un nombre que mande el usuario). El volumen **debe entrar en las copias de seguridad**; el índice de PostgreSQL se puede regenerar desde él ([[Actualización y copias de seguridad]]).

## Tipos de fuente
| Fuente | Qué es | Quién la gestiona |
|---|---|---|
| **Subidas** | Ficheros arrastrados en la web | Colaborador o superior |
| **Carpeta** | Directorio montado **en solo lectura**; se reescanea cada N minutos | Administrador del brain (raíces: administrador de la instancia) |
| **Wiki** | Una wiki por API (hoy, Outline) | Administrador de la instancia |

### Escaneo de carpetas
Detecta **nuevos, cambiados y desaparecidos** por tamaño, fecha y hash. Si la carpeta aparece vacía en un escaneo programado, falla sin borrar nada (protección contra volúmenes desmontados).

### Wikis y adaptadores
Una wiki se conecta mediante un **adaptador**: una pequeña clase que lista las colecciones y devuelve las páginas en Markdown. El formulario de conexión se construye solo a partir de los campos que declara el adaptador. Hoy existe **Outline**; **Docmost, Confluence y Notion** están en la [hoja de ruta](https://github.com/orgs/mimirsynth/projects/2). Para escribir uno nuevo (es de solo lectura y sin estado), mira «Cómo añadir otra wiki» en [`docs/DOCUMENTS.md`](https://github.com/MimirSynth/mimirsynth/blob/main/docs/DOCUMENTS.md).

## Permisos
| Acción | Rol |
|---|---|
| Buscar, abrir, ver contexto, descargar el original | lector |
| Subir ficheros, promover un pasaje a memoria | colaborador |
| Reindexar, borrar documentos, gestionar fuentes de carpeta | administrador del brain |
| Añadir wikis | administrador de la instancia |
Toda acción queda en la [[Auditoría]].

## De documento a memoria
Cuando un pasaje contiene algo que quieres que el sistema **recuerde y razone** (no solo cite), usa **Promover a memoria**: crea una [propuesta](Propuestas) con el texto (que puedes editar) y su procedencia. Si eres curador se ingiere; si no, entra en cuarentena. El documento no cambia.

## Límites y consejos
- PDF **escaneados** (solo imagen) no tienen texto que indexar.
- Documentos muy largos están acotados por *Texto máximo extraído* ([[Carpetas y límites]]).
- Los documentos con mucha basura (menús, cabeceras repetidas) empeoran la búsqueda: limpia la fuente si puedes.
- Si cambias el modelo de embeddings, hay que **reindexar** los documentos.
