[English](Roles-and-permissions) · **Español**

# Roles y permisos

Hay dos niveles: el **rol dentro de cada brain** y el **rol de instancia**.

## Rol en un brain
Cada rol incluye todo lo del anterior.

| Rol | Puede |
|---|---|
| **Lector** | Ver todo el brain: [[Resumen]], [[Diario]], [[Hechos]], [[Grafo]], [[Consulta Cypher]], [[Conocimiento]] (buscar y abrir documentos), [[Preguntar]] y [[Vocabulario]] (solo lectura). Crear tokens de API de rol lector. |
| **Colaborador** | Además, **proponer** memoria ([[Propuestas]]; entra en cuarentena) y **subir documentos**. Ve sus propias propuestas. |
| **Curador** | Además, **aprobar o rechazar** propuestas (las suyas se aprueban al enviarlas), **editar, invalidar, reactivar y borrar hechos**, deshacer operaciones de vocabulario y reindexar el texto de los episodios. |
| **Administrador** | Además, gestionar el **vocabulario** (alias, tipos de entidad, ontología, duplicados, corrector de tipos), las **fuentes de documentos** (carpetas y wikis), los **miembros** del brain y sus tokens, y renombrar el brain. |
| **Propietario** | Además, **borrar el brain**. |
| **Denegado** | Sin acceso. Prevalece sobre cualquier otro rol. |

## Rol de instancia
La **administración de la instancia** es independiente de los brains. Quien la tiene:
- crea brains y es **propietario implícito de todos**;
- gestiona **usuarios**, la seguridad de las cuentas, el correo, el OIDC, los proveedores de IA, las carpetas autorizadas, los límites y ve la auditoría (ver [[Visión general de la administración]]).

Una persona sin ese rol solo ve en Administración la sección «Acceso al brain», y solo de los brains donde es administradora.

## Tokens de API
Un token pertenece a un usuario y a **un solo brain**, y nunca puede tener más rol que quien lo creó. El máximo es **curador**: ningún token administra la instancia. Un token se anula solo si su cuenta se deshabilita o se elimina. Ver [[Conectar agentes]].

## Reglas de protección
- No puedes deshabilitarte, eliminarte ni quitarte el rol de administrador a ti mismo.
- No se puede eliminar ni degradar al **último administrador activo**.
- Los roles que concede el proveedor de identidad (grupos) solo se *conceden*; nunca rebajan ni retiran, y nunca dan «propietario». Ver [[Identidad OIDC]].
