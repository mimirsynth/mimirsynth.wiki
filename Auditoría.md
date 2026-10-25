[English](Audit-log) · **Español**

# Auditoría

Sección **Auditoría** de la administración (solo el administrador de la instancia): el **registro de acciones** de administración y de acceso. Sirve para saber **quién hizo qué y cuándo**.

## La tabla
Muestra las **200 acciones más recientes**, con tres columnas:
- **Fecha.**
- **Acción** (filtrable): el tipo de evento.
- **Detalle**: los datos de la acción (usuario afectado, brain, rol, etc.). Con búsqueda de texto.
Cada columna se puede ordenar y filtrar.

## Qué se registra
| Familia | Acciones |
|---|---|
| **Acceso** | `login`, `login.locked`, `setup` (primer arranque), `password.set`, `password.change`, `password.forgot` |
| **Doble factor** | `2fa.enable`, `2fa.disable`, `2fa.recovery`, `user.mfa_reset` |
| **Usuarios** | `user.create`, `user.status`, `user.role`, `user.link`, `user.logout`, `user.unlock`, `user.delete`, `user.autoprovision` |
| **Brains y miembros** | `brain.create`, `brain.update`, `brain.delete`, `member.set`, `member.remove` |
| **Tokens** | `token.create`, `token.revoke` |
| **Propuestas** | `proposal.submit` (y las revisiones, en el detalle de cada propuesta) |
| **Vocabulario** | `vocab.alias.add`, `vocab.alias.delete`, `vocab.revert`, `vocab.duplicates.ignore`, `ontology.update`, `retype.scan`, `retype.apply`, `retype.revert` |
| **Documentos** | `document.upload`, `document.delete`, `document.reindex`, `docsource.create/update/delete/scan`, `docroot.create/delete` |
| **Proveedores de IA** | `llm.*`, `embedding.*`, `decider.*` (crear, actualizar, borrar, por defecto) |
| **Ajustes** | `settings.set`, `settings.reset`, `settings.secret` (sin el valor del secreto) |
| **Sistema** | `index.sync`, `job.cancel`, `job.retry` |
| **Cuenta** | `account.profile`, `account.avatar`, `account.sessions.revoke` |

## Qué **no** se registra
- Los **valores de los secretos** (contraseñas, claves de API, secreto OIDC): solo que se cambiaron.
- La lectura de datos (consultas, recall).

## Tu propia actividad
Cada persona ve su actividad reciente en [[Mi cuenta]].

## Retención
El registro se conserva en la base de datos sin purga automática. Entra en las copias de seguridad de PostgreSQL ([[Actualización y copias de seguridad]]).
