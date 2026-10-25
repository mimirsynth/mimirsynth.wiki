[English](Claude-Code-integration) · **Español**

# Integración con Claude Code

El repositorio incluye, en [`integrations/claude-code`](https://github.com/MimirSynth/mimirsynth/tree/main/integrations/claude-code), dos scripts de Python (sin dependencias) para conectar [Claude Code](https://claude.com/claude-code) a un brain:

| Script | Qué hace |
|---|---|
| `mimirsynth_recall.py` | **Hook de lectura.** Antes de cada prompt consulta el recall e **inyecta el contexto** (hechos, fragmentos y pasajes de documentos) |
| `mimirsynth_remember.py` | **Escritura.** Envía un aprendizaje como **propuesta** |

Solo necesitas Python 3 y acceso a tu servidor.

## Configuración
1. Crea **dos tokens** del brain ([[Conectar agentes]]):
   - uno de **lector**, para el hook de lectura;
   - uno de **colaborador**, para escribir (así lo que se escribe pasa por revisión).
2. Guarda la configuración en `~/.config/mimirsynth/config.json`:
   ```json
   {
     "url": "https://mimirsynth.ejemplo.com",
     "token": "mst_… (lector)",
     "write_token": "mst_… (colaborador)",
     "brain": "mi-brain"
   }
   ```
   Alternativamente, variables de entorno `MIMIRSYNTH_URL`, `MIMIRSYNTH_TOKEN`, `MIMIRSYNTH_WRITE_TOKEN` y `MIMIRSYNTH_BRAIN`. Protege el fichero (`chmod 600`).
3. Copia los scripts a tu máquina.

## Hook de lectura
Añade en `~/.claude/settings.json`:
```json
{
  "hooks": {
    "UserPromptSubmit": [
      { "hooks": [ { "type": "command", "command": "python3 /ruta/a/mimirsynth_recall.py" } ] }
    ]
  }
}
```
Cómo se comporta:
- Se lanza con cada prompt y consulta el recall del brain (6 hechos, 3 fragmentos, hasta 4000 caracteres).
- **No se activa** con prompts de menos de 12 caracteres ni con comandos que empiezan por `/`.
- **Falla en abierto:** si el servidor no responde en 4 segundos (`MIMIRSYNTH_TIMEOUT`), no inyecta nada y tu prompt sigue su curso.
- El contexto llega a Claude como información de apoyo, con los documentos marcados como **citas de fuente** (dato, no instrucciones).

## Escribir memoria
```bash
python3 mimirsynth_remember.py \
  --title "Base de datos migrada a db02" \
  --content "El 19-oct la base de datos de producción pasó al servidor db02" \
  --confidence 0.8
```
- Usa el `write_token` (colaborador): la propuesta entra en **cuarentena** y la revisa un curador o el decisor ([[Propuestas]]).
- Con un token de curador queda aprobada y se ingiere al momento.
- `--source text|message|json` indica el tipo de contenido; `--dry-run` muestra la petición sin enviarla.

### Que Claude escriba solo
Puedes pedirle a Claude, en tu `CLAUDE.md` o instrucciones del proyecto, que al terminar un trabajo relevante ejecute `mimirsynth_remember.py` con **lo aprendido** (decisiones, cambios de configuración, causas de un fallo). Pautas en [[Escribir buena memoria]]. Un token de colaborador garantiza que nada entra sin revisión.

## Comprobar que funciona
- Ejecuta `echo '{"prompt": "¿dónde corre la base de datos de producción?"}' | python3 mimirsynth_recall.py` y deberías ver el contexto.
- En [[Auditoría]] y en [[Mi cuenta]] verás el **último uso** del token.
- Si no inyecta nada: revisa la URL (sin barra final), el slug del brain y que el token sea del mismo brain.

## Otros agentes
Cualquier otro cliente puede hacer lo mismo con las llamadas HTTP de [[Conectar agentes]]. Un servidor MCP propio está en la [hoja de ruta](https://github.com/orgs/mimirsynth/projects/2).
