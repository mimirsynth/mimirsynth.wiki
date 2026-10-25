[English](Graph) · **Español**

# Grafo

Una vista de **mapa** del conocimiento: las entidades son nodos y los hechos son las aristas que los unen. Ideal para descubrir cómo se relaciona todo y detectar cosas raras (entidades aisladas, nodos duplicados, relaciones inesperadas).

## Controles de carga
- **Semillas:** cuántas entidades de partida se cargan (las más conectadas), de 5 a 100.
- **Saltos:** hasta cuántos «saltos» de vecindad se traen alrededor de cada semilla.
- **Grado mín.:** oculta los nodos con menos conexiones que ese número (afina la vista cuando hay mucho ruido).
- **Buscar nodo:** localiza una entidad por nombre y la centra.
- **Invalidados:** incluye los hechos que dejaron de ser ciertos (se dibujan con **línea discontinua**).
- **Viajar en el tiempo:** elige una fecha y el mapa muestra cómo era el conocimiento **en ese momento**.

El indicador inferior cuenta los nodos y hechos visibles, y avisa si la carga se **recortó** por el tope de nodos.

## Interacción
- **Clic en un nodo:** abre su ficha lateral con su resumen, su **grado**, sus **hechos** (los invalidados tachados) y los **documentos que lo mencionan** (con enlace a [[Conocimiento]]).
- **Clic en una arista:** muestra el hecho, entre qué entidades, desde cuándo es válido y, si procede, cuándo dejó de serlo.
- **Clic derecho en un nodo:** **expande su vecindad** (carga sus vecinos). Hay un botón para **deshacer la última expansión**.
- **Rueda** para zoom, **arrastrar** para mover; **Ajustar a la vista** recoloca todo.
- **Pausar / reanudar simulación:** el diseño se calcula con una simulación de fuerzas; pausarla fija las posiciones.
- Hay diseños alternativos y vista 2D/3D.

## Leyenda
Los colores corresponden a los **tipos de entidad**, y las aristas a los tipos de relación. Pulsa un elemento de la leyenda para **ocultar o mostrar** ese tipo.

## Exportar
- **Exportar JSON:** los nodos y hechos visibles.
- **Exportar imagen:** una captura del mapa.

## Consejos
- Empieza con pocas semillas y expande lo que te interese.
- Nodos muy grandes y conectados a todo suelen ser entidades genéricas («servidor»): candidatos a revisar en [[Vocabulario]].
- Dos nodos casi iguales (mismo nombre con distinta versión o mayúsculas) son **posibles duplicados**: fusiónalos en *Vocabulario → Duplicados*.
