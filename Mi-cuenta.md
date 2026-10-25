[English](My-account) · **Español**

# Mi cuenta

Tu perfil, tu seguridad, tus tokens de API y tu actividad. Está en el icono de tu avatar de la barra lateral. Las secciones están en la lista de la izquierda (en móvil, arriba).

## Perfil
- **Avatar:** sube una imagen (PNG, JPEG o WebP, hasta **1 MB**) o **Quítala** para volver a la del proveedor de identidad o a tus iniciales.
- **Nombre visible:** cómo apareces en la aplicación. Si lo dejas vacío se usa el del proveedor de identidad.
- **Idioma:** el idioma de la interfaz (español o inglés); se guarda en tu cuenta y vale en cualquier dispositivo.
- **Cuenta:** tu correo, tu rol en la instancia (administrador o usuario), cuándo se creó la cuenta, tu último acceso y los **brains** a los que tienes acceso con tu rol en cada uno.

## Seguridad
### Contraseña
- Si ya tienes una, **cámbiala** (te pide la actual). La nueva debe cumplir la longitud mínima (12 caracteres por defecto) y no ser una contraseña común, una secuencia ni contener tu nombre o email.
- Si hasta ahora solo entrabas por tu proveedor de identidad (OIDC), puedes **definir una contraseña** para entrar también directamente, por si el proveedor no está disponible.
- Al cambiarla se **cierra la sesión en el resto de dispositivos**.

### Identidades vinculadas
Los proveedores externos (OIDC) con los que puedes entrar. **Vincula** otro para tener más de una forma de acceso, o **desvincula** uno que ya no uses. Vincular pasa por el proveedor y se añade a esta cuenta; una identidad que ya es de otra cuenta se rechaza, y no puedes desvincular tu única forma de entrar (pon antes una contraseña). Ver [[Identidad OIDC]].

### Verificación en dos pasos (doble factor)
Añade a la contraseña un código de 6 dígitos de una **app de autenticación** (Aegis, 2FAS, Google Authenticator, Bitwarden…). Solo está disponible si tienes contraseña propia.

**Activar:**
1. Pulsa **Activar doble factor** y confirma tu contraseña.
2. **Escanea el código QR** con la app (o escribe la clave a mano si no puedes escanear).
3. Escribe el código de 6 dígitos que muestra la app y pulsa **Activar**.
4. Se muestran **10 códigos de recuperación**. **Guárdalos** (gestor de contraseñas o papel): cada uno sirve una sola vez si pierdes el móvil y **no se vuelven a mostrar**.

**Después:** al iniciar sesión con contraseña se pide además el código de la app (o uno de recuperación). Los códigos de la app no se pueden reutilizar.

**Gestionar:** *Generar códigos nuevos* (los anteriores dejan de valer) o *Desactivar* (piden contraseña y un código). Si el administrador **exige** el doble factor, no se puede desactivar. Si pierdes el móvil **y** los códigos, un administrador puede quitártelo ([[Administrar usuarios]]).

> El doble factor protege el acceso **con contraseña**. Si entras por tu proveedor de identidad (OIDC), las reglas de verificación las aplica ese proveedor.

### Sesiones
**Cerrar sesión en otros dispositivos** (esta sesión sigue abierta) si crees que alguien más la tiene abierta, y **Salir**. También hay un enlace a la gestión de tu cuenta en el proveedor de identidad, si el administrador lo configuró.

## Tokens de API
Los tokens permiten a **plugins y agentes** acceder a un brain sin usar tu contraseña.
- Elige el **brain**, un **nombre** (por ejemplo «Claude Code portátil») y un **rol**.
- Cada token vale para **un solo brain** y **nunca tiene más rol que el tuyo** (máximo *curador*; ninguno administra la instancia).
- El token (`mst_…`) **se muestra una única vez** al crearlo. Cópialo en ese momento.
- Verás tus tokens con su prefijo y la fecha de último uso; **Revoca** los que ya no uses.
Uso en [[Conectar agentes]].

## Actividad reciente
Tu historial de acciones (inicios de sesión, propuestas, cambios de hechos y de vocabulario, tokens…) con la fecha y un resumen legible. Se puede ordenar y buscar.
