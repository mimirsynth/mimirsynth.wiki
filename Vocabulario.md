[English](Vocabulary) · **Español**

# Vocabulario

El **vocabulario** es el conjunto de tipos de relación y de entidad que existen en el grafo. Con el tiempo, el LLM crea cientos de variantes («CorreEn», «EstáEn», «AlojadoEn»…) y entidades duplicadas («Servidor 1», «servidor-1»). Esta pantalla sirve para **ver ese desorden y arreglarlo** sin tocar el grafo a mano.

## Tarjetas de resumen
| Tarjeta | Qué cuenta |
|---|---|
| **Tipos de relación** | Cuántos hay «crudos» y cuántos tras normalizar el formato |
| **Hechos genéricos** | Hechos en relaciones poco informativas (`RELATES_TO`, `MENTIONED_IN`…) |
| **Cola larga** | Relaciones usadas por muy pocos hechos (≤ 2), que suelen ser ruido |
| **Entidades** | Total y por tipo |
| **Posibles duplicados** | Entidades con el mismo nombre salvo versión o mayúsculas |

## Pestañas
| Pestaña | Para qué | Quién |
|---|---|---|
| [[Relaciones y alias]] | Ver todas las relaciones y unificar las parecidas con alias | Lectura: todos · Alias: administrador |
| [[Tipos de entidad]] | Ver, renombrar, fusionar y definir los tipos de entidad | Administrador |
| [[Corrector de tipos]] | Reclasificar entidades que quedaron con un tipo genérico | Administrador |
| [[Ontología]] | Definir qué tipos y relaciones puede extraer el ingestor | Administrador |
| **Alias** | Lista de los alias activos, con opción de quitarlos | Administrador |
| [[Fusionar duplicados]] | Unir entidades que son la misma cosa | Administrador |

## Un buen orden de trabajo
1. Aplica un **paquete de ontología** o define tus tipos ([[Ontología]]): evita que el desorden crezca.
2. Tras unas semanas de uso, revisa **Relaciones**: unifica con alias las variantes.
3. Revisa **Duplicados** y fusiona.
4. Ejecuta el **Corrector de tipos** para reclasificar entidades genéricas.
5. Vuelve a mirar las tarjetas: deberían bajar la cola larga y los duplicados.

## Reversibilidad
Los **alias** no modifican el grafo (se aplican al leer) y se quitan cuando quieras. Las operaciones que sí cambian datos (renombrar o fusionar tipos, fusionar entidades, aplicar correcciones de tipo) muestran una **vista previa**, guardan una copia y se pueden **deshacer** mientras no hagas otro cambio de vocabulario después. Los cambios quedan en la [[Auditoría]].
