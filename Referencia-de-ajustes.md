[English](Settings-reference) · **Español**

# Referencia de ajustes

Todos los ajustes que se cambian en **Administración** (solo el administrador de la instancia), agrupados por sección. Se aplican **sin reiniciar**. Si existe la variable de entorno equivalente (`MIMIRSYNTH_<CLAVE_EN_MAYÚSCULAS>`), hace de **valor por defecto**, y «Restaurar» vuelve a él. Los secretos (contraseña SMTP, secreto OIDC) se guardan cifrados y no se muestran.

Esta página se genera a partir del código; ver también [[Visión general de la administración]].

## General

Guía: [[Visión general de la administración]]

| Ajuste | Clave | Por defecto | Rango o valores | Descripción |
|---|---|---|---|---|
| Idioma por defecto | `default_language` | `es` | `es` (Español) / `en` (English) | Idioma de la interfaz y de los correos para quien no haya elegido uno propio en «Mi cuenta». Cada persona puede cambiarlo. |

## Seguridad de cuentas

Guía: [[Seguridad y doble factor]]

| Ajuste | Clave | Por defecto | Rango o valores | Descripción |
|---|---|---|---|---|
| Longitud mínima de contraseña | `password_min_length` | `12` caracteres | 8–64 caracteres | Se aplica al crear o cambiar contraseñas. |
| Intentos fallidos antes de bloquear | `login_max_attempts` | `5` | 3–20 | Tras este número de contraseñas incorrectas seguidas la cuenta se bloquea temporalmente. |
| Duración del bloqueo | `lockout_minutes` | `15` min | 1–1440 min | Tiempo que una cuenta queda bloqueada tras demasiados intentos fallidos. |
| Exigir doble factor | `require_2fa` | `no` | `no` (No) / `yes` (Sí, a todos) | Quien entre con contraseña deberá activar el doble factor (app de autenticación) antes de usar la aplicación. No afecta a quien entra por el proveedor de identidad, que aplica sus propias reglas. |
| Validez de invitaciones y enlaces de recuperación | `invite_days` | `7` días | 1–30 días | Pasado este plazo el enlace deja de funcionar y hay que generar otro. |

## Correo (SMTP)

Guía: [[Correo SMTP]]

| Ajuste | Clave | Por defecto | Rango o valores | Descripción |
|---|---|---|---|---|
| Servidor SMTP | `smtp_host` | — | texto | Necesario para enviar invitaciones y enlaces de recuperación por correo. Sin él, los enlaces se copian desde Administración. |
| Puerto | `smtp_port` | `587` | 1–65535 | Habitual: 587 (STARTTLS), 465 (SSL) o 25. |
| Cifrado | `smtp_security` | `starttls` | `starttls` (STARTTLS) / `ssl` (SSL/TLS) / `none` (Ninguno) | STARTTLS (587), SSL/TLS (465) o ninguno (solo redes de confianza). |
| Usuario | `smtp_user` | — | texto | Vacío si el servidor no pide autenticación. |
| Remitente | `smtp_from` | — | texto | Dirección que aparece como remitente, p. ej. mimirsynth@ejemplo.com. |

## Identidad (OIDC)

Guía: [[Identidad OIDC]]

| Ajuste | Clave | Por defecto | Rango o valores | Descripción |
|---|---|---|---|---|
| URL pública | `public_url` | — | URL | Dirección con la que se accede a la aplicación; se usa para construir la URL de retorno del inicio de sesión (p. ej. https://mimirsynth.ejemplo.com). |
| Emisor OIDC (issuer) | `oidc_issuer` | — | URL | URL base del proveedor de identidad; debe publicar /.well-known/openid-configuration. |
| Client ID | `oidc_client_id` | — | texto | Identificador de la aplicación registrada en el proveedor. |
| Scopes | `oidc_scopes` | `openid profile email` | texto | Permisos que se piden al proveedor, separados por espacios. |
| Administradores de la instancia | `admin_emails` | — | texto | Emails (separados por comas) que son administradores al iniciar sesión. |
| Aceptar emails sin verificar | `oidc_trust_unverified_email` | `no` | `no` (No (recomendado)) / `yes` (Sí) | Si el proveedor no marca el email como verificado (algunos no lo envían), solo se aceptará con «Sí». Más cómodo, pero quien pueda registrar un email ajeno en el proveedor podría entrar como esa persona. |
| Alta automática | `oidc_auto_provision` | `no` | `no` (No (solo invitados)) / `yes` (Sí, para los dominios permitidos) | Con «Sí», quien entre por el proveedor con un email verificado de uno de los dominios permitidos se da de alta solo, sin invitación, con rol de usuario y sin acceso a ningún brain (salvo el que le den sus grupos). Con «No», solo entra quien ya tiene cuenta o invitación. |
| Dominios permitidos | `oidc_allowed_domains` | — | texto | Dominios de email (separados por comas, p. ej. example.com) a los que se aplica el alta automática. Vacío = ninguno. |
| Claim de grupos | `oidc_groups_claim` | `groups` | texto | Nombre del campo con los grupos de la persona en la identidad del proveedor (suele ser «groups»; el proveedor debe incluirlo con el scope adecuado). |
| Grupo de administradores | `oidc_admin_group` | — | texto | Los miembros de este grupo son administradores de la instancia. Solo concede: quitar a alguien del grupo no le retira el rol; hazlo en Usuarios. |
| Roles por grupo | `oidc_group_roles` | — | texto | Una regla por grupo, separadas por comas, con el formato grupo=brain:rol (roles: reader, contributor, curator, admin). Al iniciar sesión se concede el rol si la persona no tiene ya uno igual o mayor; nunca se rebaja ni se retira. Ejemplo: curadores=docs:curator, lectores=docs:reader. |
| Gestión de la cuenta | `account_url` | — | URL | Página de tu proveedor donde se gestionan contraseña, llaves de acceso y doble factor; se enlaza desde «Mi cuenta». |

## Documentos

Guía: [[Carpetas y límites]]

| Ajuste | Clave | Por defecto | Rango o valores | Descripción |
|---|---|---|---|---|
| Tamaño máximo de un fichero | `doc_max_mb` | `2048` MB | 1–20480 MB | Los ficheros más grandes se rechazan al subirlos o al escanear carpetas. |
| Tamaño de cada parte de una subida | `doc_part_mb` | `64` MB | 1–64 MB | Las subidas se envían por partes de este tamaño (máximo 64). |
| Texto máximo extraído por documento | `doc_text_max_mb` | `100` MB | 1–2048 MB | Un documento cuyo texto supere este tamaño no se indexa. |

## Recuerdo (recall)

Guía: [[Recuerdo e ingesta]]

| Ajuste | Clave | Por defecto | Rango o valores | Descripción |
|---|---|---|---|---|
| Similitud mínima de un pasaje | `doc_min_similarity` | `0.66` | 0–1 | Coseno mínimo para que un pasaje documental entre en el recall. Depende del modelo de embeddings; con nomic-embed-text, 0,66. |
| Pasajes documentales por recall | `doc_passages` | `2` | 0–10 | Máximo de pasajes de documentos que acompañan a los hechos en cada recall. |
| Tiempo máximo de la búsqueda documental | `doc_search_timeout` | `0.6` s | 0.1–10 s | Si tarda más, el recall responde sin documentos. |
| Sincronización del índice de texto | `index_sync_minutes` | `10` min | 0–1440 min | Cada cuántos minutos se copia el texto de los episodios al índice. 0 = desactivada. |

## Ingesta y trabajos

Guía: [[Recuerdo e ingesta]]

| Ajuste | Clave | Por defecto | Rango o valores | Descripción |
|---|---|---|---|---|
| Reintentos de la ingesta | `ingest_retries` | `4` | 1–20 | Intentos cuando el modelo responde con límite de tasa o un error transitorio. |
| Conservar trabajos terminados | `jobs_keep_days` | `60` días | 1–3650 días | Pasado este plazo se borran los trabajos terminados, fallidos y cancelados. |
| Conservar reescaneos programados | `jobs_keep_scheduled_days` | `7` días | 1–365 días | Los reescaneos automáticos sin incidencias son ruido (uno cada pocos minutos): se borran antes. |

## Cómo se guardan
- Un ajuste solo se guarda si **difiere** de su valor por defecto.
- Los cambios de un ajuste quedan en la [[Auditoría]] (`settings.set`, `settings.reset`, `settings.secret`).
- Los secretos se cifran con una clave derivada de `MIMIRSYNTH_SESSION_SECRET`: si cambias ese secreto hay que volver a introducirlos.
