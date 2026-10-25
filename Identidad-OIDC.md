[English](OIDC-identity) · **Español**

# Identidad OIDC

Sección **Identidad (OIDC)** de la administración. Permite que las personas inicien sesión con un **proveedor de identidad externo** (PocketID, Keycloak, Authentik, Entra ID, Google…) además de con su cuenta propia. Es **opcional**: MimirSynth funciona sin él.

> El inicio de sesión por OIDC **no sustituye** al sistema de cuentas: cada persona sigue teniendo su cuenta, y el proveedor se **vincula** a ella. Por defecto solo entra quien ya tiene cuenta o invitación.

## Configuración básica
1. En tu proveedor, registra una **aplicación (cliente OIDC)**. La pantalla muestra la **URL de retorno** (`…/api/auth/callback`) que debes registrar, con un botón de copiar.
2. Rellena los campos:
   | Campo | Qué poner |
   |---|---|
   | **URL pública** | La dirección con la que se accede a MimirSynth (`https://mimirsynth.ejemplo.com`). Se usa para construir la URL de retorno |
   | **Emisor OIDC (issuer)** | URL base del proveedor; debe publicar `/.well-known/openid-configuration` |
   | **Client ID** | El identificador de la aplicación registrada |
   | **Secreto de cliente** | Se guarda **cifrado** y no se vuelve a mostrar |
   | **Scopes** | Permisos que se piden (por defecto `openid profile email`) |
3. Pulsa **Probar conexión**: lee el documento de descubrimiento del proveedor. **Un emisor que no responde no se puede guardar**, para no dejar a nadie fuera por un error.
4. Guarda. El cliente se recrea sin reiniciar y aparece el botón «Entrar con tu proveedor de identidad» en la pantalla de acceso.

## Quién puede entrar
Entra por OIDC quien cumpla **una** de estas condiciones, siempre con un **email verificado** por el proveedor:
1. Su identidad ya está **vinculada** a una cuenta.
2. Tiene una cuenta **activa o invitada** con **el mismo email**: entonces se vincula automáticamente.
3. Su email está en **Administradores de la instancia**: se da de alta como administrador.
4. Está activada el **alta automática** y su email es de un **dominio permitido**.
En cualquier otro caso verá «Tu cuenta no está dada de alta en esta instancia». Una cuenta **deshabilitada** no entra.

### Ajustes de acceso
| Ajuste | Por defecto | Notas |
|---|---|---|
| **Administradores de la instancia** | vacío | Emails (coma) que son administradores al iniciar sesión |
| **Aceptar emails sin verificar** | No | Algunos proveedores no envían `email_verified`. Con «Sí» se aceptan, pero quien pueda registrar un email ajeno en el proveedor podría entrar como esa persona. **No lo actives salvo que confíes plenamente en tu proveedor** |
| **Alta automática** | No (solo invitados) | «Sí, para los dominios permitidos»: se crea la cuenta sin invitación |
| **Dominios permitidos** | vacío | Dominios (coma, p. ej. `ejemplo.com`) a los que se aplica el alta automática. Vacío = ninguno |
| **Gestión de la cuenta** | vacío | URL de la página de tu proveedor donde se gestionan contraseña y doble factor; se enlaza desde [[Mi cuenta]] |

**Alta automática:** la cuenta nueva es de **usuario** (no administrador), **sin acceso a ningún brain** salvo lo que le den sus grupos. **Nunca** se aplica a emails sin verificar, aunque actives «Aceptar emails sin verificar».

## Grupos y roles
Si tu proveedor envía los **grupos** de cada persona en un campo de su identidad, puedes darles roles automáticamente.

| Ajuste | Por defecto | Qué hace |
|---|---|---|
| **Claim de grupos** | `groups` | Nombre del campo con los grupos (el proveedor debe incluirlo, con el *scope* adecuado) |
| **Grupo de administradores** | vacío | Los miembros de este grupo son **administradores de la instancia** |
| **Roles por grupo** | vacío | Reglas `grupo=brain:rol` separadas por comas. Roles: `reader`, `contributor`, `curator`, `admin` |

Ejemplo de **Roles por grupo**: `curadores=docs:curator, lectores=docs:reader`.

Reglas de funcionamiento:
- Se aplican **en cada inicio de sesión**.
- Solo **conceden**: dan el rol si la persona no tiene ya uno **igual o mayor**; **nunca rebajan ni retiran** (quitar a alguien de un grupo no le quita el acceso: hazlo en [[Administrar usuarios]]).
- Por grupo **nunca se concede «propietario»**.
- Las reglas con un brain que no existe o un rol inválido se ignoran.

## El administrador local y el modo mixto
Con OIDC activo, las **cuentas con contraseña siguen funcionando**: sirven de acceso de emergencia si el proveedor cae. Mantén al menos una cuenta de administrador con contraseña (y doble factor).

## Solución de problemas
| Síntoma | Causa probable |
|---|---|
| No guarda la configuración | El emisor no responde o no publica el documento de descubrimiento (usa «Probar conexión») |
| «redirect_uri no válida» en el proveedor | La URL de retorno registrada no coincide con la mostrada (esquema, dominio, ruta) |
| «Tu cuenta no está dada de alta» | No hay cuenta/invitación con ese email, el email no está verificado, o el dominio no está permitido |
| Entra sin los roles esperados | El proveedor no envía el campo de grupos, o el nombre del *claim* no coincide |
