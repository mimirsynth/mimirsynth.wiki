[English](Administration-overview) · **Español**

# Visión general de la administración

El icono del engranaje de la barra lateral abre **Administración**. Las secciones están en una lista a la izquierda, agrupadas (en móvil, arriba), y cada una es una tarjeta con su título y su descripción. La sección activa va en la dirección (`?seccion=…`), así que puedes enlazarla.

## Qué ve cada persona
- **Cualquier persona con rol de administrador en un brain** ve solo **Acceso al brain**, de los brains donde administra.
- **El administrador de la instancia** ve todas las secciones.

## Mapa de secciones
| Grupo | Sección | Para qué | Página |
|---|---|---|---|
| **Brain** | Acceso al brain | Crear/editar/borrar brains, miembros y tokens | [[Administrar brains y miembros]] |
| **Cuentas** | Usuarios | Altas, invitaciones, roles, bloqueos | [[Administrar usuarios]] |
| | Seguridad | Contraseñas, bloqueo, doble factor obligatorio | [[Seguridad y doble factor]] |
| | Identidad | Inicio de sesión con uno o varios proveedores externos | [[Identidad OIDC]] |
| | Correo (SMTP) | Envío de invitaciones y recuperaciones | [[Correo SMTP]] |
| **Modelos de IA** | Modelo LLM, Embeddings, Decisor | Los tres motores | [[Proveedores de IA]] |
| **Documentos** | Carpetas | Raíces de las fuentes de carpetas | [[Carpetas y límites]] |
| | Límites | Tamaños máximos de ficheros | [[Carpetas y límites]] |
| **Sistema** | General | Idioma por defecto | [[Referencia de ajustes]] |
| | Recuerdo | Parámetros del recall documental e índice | [[Recuerdo e ingesta]] |
| | Ingesta y trabajos | Reintentos y retención | [[Recuerdo e ingesta]] |
| | Auditoría | Registro de acciones | [[Auditoría]] |

Todos los parámetros numéricos y de texto, con sus valores por defecto y rangos, están en [[Referencia de ajustes]].

## Cómo funcionan los ajustes
- Cada ajuste es una **fila** con su nombre, su ayuda y el control a la derecha.
- Los botones **Guardar** y **Cancelar** solo aparecen si cambias algo; **Restaurar** solo si el valor difiere del por defecto.
- Se aplican **sin reiniciar** (hay una caché de unos 5 segundos, así que puede tardar un momento en notarse).
- Cada campo valida su formato y su rango.
- Los **secretos** (contraseña SMTP, secreto OIDC, claves de los modelos) se guardan **cifrados** y **no se vuelven a mostrar**: para cambiarlos hay que escribir uno nuevo.
- Cada cambio queda en la [[Auditoría]] (los secretos, sin su valor).
- El **valor por defecto** de un ajuste es su variable de entorno equivalente, si existe, o el valor de fábrica. Ver [[Variables de entorno]].
