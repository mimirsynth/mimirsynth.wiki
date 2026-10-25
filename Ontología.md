[English](Ontology) · **Español**

# Ontología

La **ontología** de un brain define qué **tipos de entidad** y **tipos de relación** puede extraer el ingestor al escribir, y entre qué tipos se permite cada relación. **Sin ontología, el modelo inventa tipos y relaciones libremente**, y el grafo se llena de variantes y ruido. Con ella, la extracción es mucho más consistente.

> Los cambios de ontología **guían las ingestas futuras** y no modifican lo que ya está en el grafo. Para arreglar lo ya guardado usa [[Tipos de entidad]], [[Relaciones y alias]] y el [[Corrector de tipos]].

Pestaña **Ontología** de [[Vocabulario]]. Solo la editan los administradores del brain.

## Qué contiene
1. **Tipos de entidad** (se editan en su propia pestaña, [[Tipos de entidad]]).
2. **Tipos de relación:** nombre en *PascalCase* sin espacios (`RunsOn`) y una **descripción** de cuándo se usa.
3. **Reglas del mapa:** qué relaciones están permitidas entre qué pares de tipos. Por ejemplo, entre *Servicio* y *Servidor* se permite `RunsOn`. Una regla tiene **Origen**, **Destino** y la lista de **relaciones permitidas** entre ambos.
4. **Instrucciones de extracción:** texto libre (hasta 4.000 caracteres) que se entrega al LLM: qué es importante, cómo clasificar, qué evitar.

## Aplicar un paquete
Un **paquete** es una ontología de partida. La instalación incluye:
- **generic:** 8 tipos de entidad generales (Person, Organization, Location, Event, Document, Project, Decision, Topic) y 7 relaciones.
- **infrastructure:** 16 tipos de entidad para operaciones TI (Host, Guest, Service, Workflow, Network, Storage, Incident, Decision, Procedure, Location, Event, Organization, Document, Person, Topic, Object) y 12 relaciones, con instrucciones de clasificación.

Selecciona uno en **Aplicar paquete**. **Sustituir la ontología reemplaza** los tipos, las relaciones, el mapa y las instrucciones actuales, **incluidos los cambios hechos a mano**. Aplícalo al principio, no sobre una ontología que has trabajado.

## Editar a mano
- **Relaciones:** añadir, editar la descripción o quitar. Al quitar una relación se quita también de las reglas del mapa que la usan (el aviso indica cuántas).
- **Reglas del mapa:** añadir o editar (elige origen, destino y marca las relaciones permitidas) o quitar.
- **Instrucciones:** edita el texto de guía.

## Escribir buenas descripciones
El LLM decide mirando las descripciones. Las buenas:
- Dicen **cuándo sí** y **cuándo no**, con ejemplos reales.
- Resuelven las confusiones típicas de tu dominio («los nodos Proxmox son *Host*, nunca *Location*»).
- Son específicas y cortas.

## Qué pasa si una extracción se sale de la ontología
La ingesta no la bloquea: el **informe de la propuesta** ([[Propuestas]]) indica cuántas entidades quedaron *sin tipo* y qué tipos se salieron. Así puedes ver qué le falta a la ontología.
