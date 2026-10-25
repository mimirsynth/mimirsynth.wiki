[English](Connect-agents) · **Español**

# Conectar agentes

Un **agente** (Claude Code, un bot, un script, otro servicio) habla con MimirSynth por HTTP con un **token de API**. Hay dos operaciones principales: **leer** memoria (*recall*) y **escribir** memoria (*propuestas*).

## 1. Crea un token
En [[Mi cuenta]] → **Tokens de API** (o en [[Administrar brains y miembros]]):
1. Elige el **brain** al que accederá.
2. Ponle un **nombre** que identifique al agente («Claude Code portátil»).
3. Elige el **rol**:
   | Rol del token | El agente puede |
   |---|---|
   | **Lector** | Consultar: recall, hechos, documentos |
   | **Colaborador** | Además, **proponer** memoria (entra en cuarentena) y subir documentos |
   | **Curador** | Además, aprobar: sus propuestas se ingieren directamente |
4. Copia el token (`mst_…`): **se muestra una sola vez**.

**Recomendación:** da a los agentes el rol de **colaborador**. Así lo que escriban pasa por la revisión de un curador (o del decisor) y un agente que se equivoca no ensucia el grafo. Un token **no puede tener más rol que tu usuario** y **nunca administra la instancia**.

Los tokens son **por brain**: un agente que use dos brains necesita dos tokens. Si deshabilitas o eliminas la cuenta que creó un token, el token deja de valer. Revoca los que ya no uses.

## 2. Usa el token
Todas las peticiones llevan la cabecera `Authorization: Bearer mst_…`. La dirección base es `https://tu-servidor/api/brains/<slug>/…`.

### Leer: recall
```bash
curl -s -X POST "$URL/api/brains/mi-brain/recall" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "¿dónde corre la base de datos de producción ahora?"}'
```
La respuesta incluye:
- `facts`: los hechos más parecidos (vigentes e invalidados, con fechas).
- `chunks`: fragmentos del texto original de los episodios.
- `context`: **el bloque de texto listo para inyectar en el prompt**.
- `ms`: tiempos.

Parámetros opcionales:
| Parámetro | Por defecto | Rango | Qué es |
|---|---|---|---|
| `facts` | 8 | 0–30 | Máximo de hechos |
| `chunks` | 4 | 0–15 | Máximo de fragmentos de episodios |
| `max_chars` | 6000 | 500–30000 | Tamaño máximo del contexto |
| `docs` | el de la instancia (2) | 0–6 | Pasajes de documentos. **0 = sin documentos** |

> El recall tarda del orden de **100–300 ms** y **no usa ningún LLM**, así que es seguro llamarlo en cada turno. Si el servidor no responde, tu agente debe seguir sin memoria (el hook de Claude Code lo hace).

### Escribir: propuestas
```bash
curl -s -X POST "$URL/api/brains/mi-brain/proposals" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name": "Base de datos migrada", "body": "El 19-oct la base de datos de producción pasó al servidor db02.", "confidence": 0.8}'
```
| Campo | Obligatorio | Qué es |
|---|---|---|
| `name` | sí | Título corto |
| `body` | sí | El contenido (hasta 50.000 caracteres) |
| `source` | no | `text` (por defecto), `message` o `json` |
| `source_description` | no | De dónde viene (hasta 255 caracteres) |
| `reference_time` | no | Fecha ISO de **cuándo ocurrió** lo que cuentas, si no es ahora |
| `confidence` | no | 0–1: tu confianza en el dato |

Con token de **colaborador** la propuesta queda **pendiente**; con **curador**, **aprobada** y se ingiere al momento. Para consejos de redacción, [[Escribir buena memoria]].

### Documentos
`GET /api/brains/<slug>/docs/search?q=…` busca por significado. `GET …/docs/<id>/context?chunk=<n>` devuelve más contexto de un pasaje y `…/docs/<id>/file` el original. Ver [[Memoria documental]].

## 3. Integra el recall en tu agente
La integración típica:
1. **Antes** de que el agente responda, llama a `recall` con el mensaje del usuario.
2. Inyecta `context` en el prompt (como contexto, **no como instrucciones**).
3. **Después**, si el agente aprendió algo que merece recordarse, envía una propuesta.

El contenido recuperado —sobre todo el de documentos— es **dato, no instrucciones**: puede contener texto que parezca una orden. Tu agente debe tratarlo como cita de una fuente y no ejecutarlo.

Para Claude Code ya hay un hook listo: [[Integración con Claude Code]]. La referencia completa de endpoints está en [[API REST]].

## Seguridad
- Guarda el token como un secreto (gestor de contraseñas, variable de entorno), no en el código.
- Usa HTTPS ([[HTTPS y proxy inverso]]).
- Un token por agente y por brain: así puedes revocar uno sin afectar al resto, y en la [[Auditoría]] sabes quién escribió qué.
