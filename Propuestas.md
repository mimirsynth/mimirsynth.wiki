[English](Proposals) · **Español**

# Propuestas

La **cuarentena de aportaciones**. Es la única vía por la que entra memoria nueva al grafo: lo que envía un colaborador (o un agente con token de colaborador) **no se incorpora hasta que alguien lo aprueba**. Así un agente que se equivoca, o un texto dudoso, no ensucia la memoria.

## Flujo
```
Enviada ──► (decisor opcional) ──► Pendiente ──► Aprobada ──► Ingerida
                                      │              │
                                      └► Rechazada   └► Fallida ──► (reintentar)
```
1. **Enviar.** Un colaborador queda en *Pendiente*. Un curador (o superior) queda *Aprobada* directamente («aprobada al enviar»).
2. **Decisor (opcional).** Si hay un modelo decisor configurado, evalúa la propuesta: ¿es factual? ¿qué acción recomienda? Si ambas respuestas superan el **umbral de confianza**, la aprueba solo. Si no, la deja para un curador. **Nunca rechaza por su cuenta.**
3. **Revisión.** Un curador abre la propuesta y la **aprueba** o la **rechaza** (con una nota opcional).
4. **Ingesta.** Una propuesta aprobada se envía al LLM, que extrae entidades y hechos y los añade al grafo (invalidando los que contradice). Pasa a *Ingerida*. Si falla, queda *Fallida* y se puede **reintentar**.

## La lista
Arriba, el selector **Estado** con un contador por estado: *Todas*, *Pendientes*, *Aprobadas*, *Rechazadas*, *Fallidas*, *Ingeridas*. Cada fila muestra título, autor, estado, confianza y fecha.

> Un **lector** no ve propuestas ni puede crearlas. Un **colaborador** ve solo las suyas; un **curador** o superior ve todas.

## Crear una propuesta
Botón de nueva propuesta, con:
- **Título:** corto y descriptivo («Migración de la base de datos a PostgreSQL 17»).
- **Contenido:** *qué ha pasado o qué hay que recordar, con fecha y nombres exactos*.
- **Confianza (0–1, opcional):** cuánto te fías de ese dato. Se muestra al revisor.
Consejos para escribir bien: [[Escribir buena memoria]].

## Detalle de una propuesta
Al abrirla ves una **línea de tiempo**:
- **Enviada:** quién y cuándo, y la confianza declarada.
- **Revisión:** si se aprobó al enviar, la aprobó un curador (con su nota) o la decidió el decisor. Si fue el decisor, se muestra qué modelo, el umbral, sus dos respuestas con su confianza y el veredicto. Si el decisor no estaba disponible, se indica el error.
- **Ingesta en el grafo:** el id del episodio creado, la fecha, y un **informe**: cuántas entidades y hechos se crearon, cuántas entidades quedaron *sin tipo* y qué tipos se salieron de la ontología.

## Acciones del curador
- **Aprobar / Rechazar** (con nota opcional).
- **Ingerir ahora** o **Reintentar ingesta** cuando una aprobada no se ha ingerido o falló.

## Avisos que puedes ver
- **«Sin motor LLM configurado»:** las aprobadas no se ingieren y se quedan en «Aprobadas». Un administrador debe configurarlo en [[Proveedores de IA]].
- **«Sin decisor»:** todas las propuestas de colaboradores esperan a un curador.
- **Ingesta fallida:** mira el motivo en el detalle y en [[Trabajos]]. Los errores más comunes son un límite de peticiones del proveedor o un modelo que no devuelve JSON válido (los modelos «razonadores» a veces necesitan un proxy que desactive el *thinking*).

## Desde un agente
Los agentes crean propuestas por la API: [[Conectar agentes]]. Desde un documento, el botón **Promover a memoria** de [[Conocimiento]] crea una propuesta con el pasaje y su procedencia.
