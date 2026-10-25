[English](Security-and-two-factor) · **Español**

# Seguridad y doble factor

Sección **Seguridad** de la administración: la política de las cuentas propias. Todos los valores se aplican sin reiniciar.

## Ajustes
| Ajuste | Por defecto | Qué hace |
|---|---|---|
| **Longitud mínima de contraseña** | 12 (8–64) | Se aplica al crear o cambiar contraseñas |
| **Intentos fallidos antes de bloquear** | 5 (3–20) | Tras ese número de errores seguidos, la cuenta se bloquea temporalmente |
| **Duración del bloqueo** | 15 min (1–1440) | Cuánto dura el bloqueo |
| **Exigir doble factor** | No | «Sí, a todos» obliga a activar el segundo factor a quien entre con contraseña |
| **Validez de invitaciones y enlaces de recuperación** | 7 días (1–30) | Pasado el plazo el enlace deja de funcionar |

## Política de contraseñas
Además de la longitud, una contraseña se rechaza si:
- es una **contraseña común** (`password`, `contraseña`, `qwerty…`, el nombre de la aplicación…);
- está formada por **un solo carácter repetido** o es una **secuencia** (`abcdefghijkl`, `987654321098`);
- usa **menos de 5 caracteres distintos**;
- **contiene tu email o tu nombre**.
Las contraseñas se guardan con **argon2id**.

## Bloqueo e intentos
- Los intentos fallidos de contraseña **y** de segundo factor cuentan para el mismo bloqueo.
- Además hay un **límite de peticiones** por dirección IP y por cuenta (respuestas «demasiados intentos»), y la pantalla de entrada **no revela qué cuentas existen**: el mensaje de error es siempre el mismo y el tiempo de respuesta también.
- Un administrador puede **desbloquear** una cuenta antes de tiempo desde su ficha ([[Administrar usuarios]]).

## Doble factor (TOTP)
Cada persona puede activarlo en [[Mi cuenta]] con una app de autenticación; se le dan **10 códigos de recuperación** de un solo uso.

**Cómo es el inicio de sesión con doble factor:** contraseña → pantalla de «Verificación en dos pasos» (código de 6 dígitos de la app, o un código de recuperación) → dentro. El permiso para enviar el código dura 5 minutos. Un código de la app **no se puede reutilizar**.

### Exigirlo a todos
Pon **Exigir doble factor** en «Sí». A partir de entonces, quien inicie sesión **con contraseña** y no lo tenga activado **solo ve la pantalla para activarlo** (y la opción de salir) hasta que lo haga; la propia API también lo bloquea. Mientras esté exigido, nadie puede desactivarlo.
- **No afecta a quien entra por OIDC**: ahí manda el segundo factor que aplique tu proveedor de identidad.
- Activa tú primero tu propio doble factor y guarda tus códigos de recuperación **antes** de exigirlo.

### Si alguien lo pierde
Si pierde el móvil y los códigos de recuperación, el administrador usa **Quitar doble factor** en su ficha. Se cierran sus sesiones y podrá activarlo de nuevo.

## Sesiones
Las sesiones son una cookie firmada. Se cierran todas las de una cuenta cuando: cambia su contraseña, un administrador la deshabilita, la persona acepta un enlace de restablecimiento, o pulsa «Cerrar sesión en otros dispositivos».
