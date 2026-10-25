[English](Troubleshooting) · **Español**

# Solución de problemas

Primero, mira el estado: `docker compose ps`, `docker compose logs mimirsynth --tail 100` y `curl http://localhost:8000/api/health`. Después busca tu síntoma.

## Arranque e instalación
| Síntoma | Causa y solución |
|---|---|
| `define POSTGRES_PASSWORD` / `define MIMIRSYNTH_SESSION_SECRET` | Faltan en `.env`. Defínelas |
| La aplicación se detiene al arrancar con un error sobre `MIMIRSYNTH_SESSION_SECRET` | Con login activo no se admite el secreto por defecto: pon uno aleatorio |
| Aparecen brains con nombres raros en el primer arranque | Un comentario al final de línea en `MIMIRSYNTH_BOOTSTRAP_GRAPHS` en `.env`. Quita comentarios de línea ([[Variables de entorno]]) |
| `bind: address already in use` | El puerto 8000 está ocupado: cambia `MIMIRSYNTH_PORT` |
| Un servicio en «unhealthy» | `docker compose logs <servicio>`. PostgreSQL/FalkorDB tardan unos segundos; si persiste, revisa memoria y espacio en disco |
| No encuentro el código de instalación | Solo aparece mientras no haya administradores; reinicia el contenedor para generar uno nuevo |
| He perdido el acceso del único administrador | En la base de datos, pon `is_admin = false` a ese usuario y reinicia: vuelve el asistente de primer arranque |

## Inicio de sesión
| Síntoma | Causa y solución |
|---|---|
| «Email o contraseña incorrectos, o cuenta bloqueada» | Contraseña mal, cuenta deshabilitada o bloqueada tras varios intentos. Espera el tiempo de bloqueo o pide a un administrador que la desbloquee |
| «Demasiados intentos» | Límite por IP/cuenta; espera unos minutos |
| La sesión se pierde al recargar (con HTTPS) | Usa `MIMIRSYNTH_COOKIE_SECURE=true` solo si sirves por HTTPS; y `MIMIRSYNTH_PUBLIC_URL` correcta |
| No llega el correo de recuperación | SMTP sin configurar, o límite de peticiones. Ver [[Correo SMTP]] |
| El enlace de invitación «no es válido o ha caducado» | Usado, caducado (7 días) o anulado por uno nuevo: genera otro ([[Administrar usuarios]]) |
| Pide un código de 6 dígitos y no puedo | Usa un código de recuperación, o que un administrador te quite el doble factor |
| El botón de OIDC falla | Ver la tabla de [[Identidad OIDC]] |

## Memoria
| Síntoma | Causa y solución |
|---|---|
| Propuestas aprobadas que no se ingieren («Aprobadas») | No hay LLM configurado: [[Proveedores de IA]] |
| Ingestas **fallidas** con «límite de tasa» | Tu proveedor limita las peticiones. Baja la concurrencia (`MIMIRSYNTH_INGEST_CONCURRENCY`) y/o sube los reintentos ([[Recuerdo e ingesta]]); reintenta desde [[Propuestas]] |
| Ingestas fallidas con JSON inválido o respuestas vacías | Modelo «razonador» que no devuelve JSON. Usa otro modelo o un proxy que desactive el *thinking* |
| La propuesta se ingiere pero genera 0 hechos | Texto sin información concreta, o extracción fallida: revisa el [[Diario]] y [[Escribir buena memoria]] |
| El recall no devuelve nada | Brain vacío, embeddings caídos o índice sin sincronizar. [[Preguntar]]: mira el estado del índice y «Reindexar ahora» |
| Errores de dimensión de embeddings | El modelo de embeddings cambió respecto a los vectores guardados. No se puede cambiar el modelo sin reindexar |
| «índice de texto desactivado» | La instancia no tiene PostgreSQL con pgvector (p. ej. SQLite de desarrollo) |

## Documentos
| Síntoma | Causa y solución |
|---|---|
| Un documento queda «con error» | Pasa el ratón por el estado o abre el detalle para ver el motivo. Causas: tamaño excesivo, PDF sin texto, embeddings caídos |
| La subida falla con ficheros grandes | Tu proxy limita el tamaño de petición: baja «Tamaño de cada parte» ([[Carpetas y límites]]) |
| «No hay carpetas autorizadas» | El administrador de la instancia debe registrar raíces en [[Carpetas y límites]] |
| Un escaneo programado falla con la carpeta vacía | Protección: probablemente el volumen se desmontó. Revisa el montaje. Un escaneo manual sí vacía el índice |
| Una wiki «corta» el escaneo a mitad | Clave caducada, caída o límite de tasa de la wiki. No se borra nada; revisa la clave y reescanea |

## Rendimiento
- **Ingesta lenta:** depende del LLM. Un modelo más rápido o más concurrencia (si tu proveedor lo permite) la acelera.
- **Interfaz lenta con muchos datos:** usa filtros y fechas en [[Hechos]] y reduce las «semillas» del [[Grafo]].
- **Disco que crece:** revisa el volumen de documentos y la retención de [[Trabajos]].

## Cómo pedir ayuda
Abre un [issue](https://github.com/MimirSynth/mimirsynth/issues) con: versión de MimirSynth, qué esperabas y qué pasó, y los pasos para reproducirlo. **Revisa que los registros no contengan secretos** antes de pegarlos. Para vulnerabilidades, usa el [aviso privado de seguridad](https://github.com/MimirSynth/mimirsynth/security/advisories/new), no un issue público.
