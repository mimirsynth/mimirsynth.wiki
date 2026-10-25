[English](Overview) · **Español**

# Resumen

Pantalla de inicio. Muestra el estado del **brain activo** de un vistazo: cuánto conocimiento tiene, cómo ha evolucionado y qué es lo más importante en él. Es de solo lectura.

## Tarjetas de cifras
| Cifra | Significado |
|---|---|
| **Episodios** | Textos guardados tal cual (notas, mensajes, propuestas aprobadas). Debajo, cuántos se añadieron esta semana. |
| **Entidades** | Cosas distintas que el grafo conoce (servidores, personas, aplicaciones…). |
| **Hechos** | Afirmaciones entre entidades, vigentes e invalidadas. Debajo, los aprendidos esta semana. |
| **Invalidados** | Hechos que **dejaron de ser ciertos**: se conservan como historia. |
| **Comunidades** | Grupos de entidades muy relacionadas entre sí (solo si se han calculado). |

El texto de cabecera indica además el **último episodio** y cuándo llegó.

## Gráficos
- **Actividad semanal (últimas 26 semanas):** hechos aprendidos, episodios y hechos invalidados por semana. Sirve para ver si el brain «está vivo» y si hay picos de cambios.
- **Estado de los hechos:** vigentes, invalidados y *futuros* (los que tienen una fecha de inicio posterior a hoy).
- **Entidades por tipo:** las 8 clases con más entidades. Muchas «sin tipo» o genéricas indican que conviene trabajar la ontología ([[Vocabulario]]).
- **Relaciones más usadas:** los tipos de relación con más hechos. Una cola enorme de relaciones raras suele indicar vocabulario sin normalizar.
- **Entidades más conectadas:** los nodos con más hechos; suelen ser los temas centrales del brain.

## Conocimiento documental
Al final, cuántos **documentos** y **trozos indexados** hay y en qué estado: *indexados*, *indexando*, *en cola* o *con error*. Los documentos se gestionan en [[Conocimiento]].

## Consejos
- Si todo está a cero, aún no se ha ingerido nada: crea una propuesta ([[Propuestas]]).
- Si los episodios suben pero los hechos no, la extracción no está funcionando: revisa el LLM en [[Proveedores de IA]] y los [[Trabajos]] fallidos.
