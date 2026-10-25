**English** · [Español](Grafo)

# Graph

A **map** view of the knowledge: entities are nodes and facts are the edges joining them. Ideal for discovering how everything relates and spotting oddities (isolated entities, duplicate nodes, unexpected relations).

## Loading controls
- **Seeds:** how many starting entities are loaded (the most connected), from 5 to 100.
- **Hops:** how many neighbourhood "hops" are brought in around each seed.
- **Min. degree:** hides nodes with fewer connections than that number (refines the view when there is a lot of noise).
- **Find node:** locates an entity by name and centres it.
- **Invalidated:** includes the facts that stopped being true (drawn with a **dashed line**).
- **Travel in time:** pick a date and the map shows what the knowledge was **at that moment**.

The bottom indicator counts the visible nodes and facts, and warns if the load was **trimmed** by the node limit.

## Interaction
- **Click a node:** opens its side card with its summary, its **degree**, its **facts** (invalidated ones struck through) and the **documents that mention it** (linking to [[Knowledge]]).
- **Click an edge:** shows the fact, between which entities, since when it is valid and, if applicable, when it stopped being so.
- **Right-click a node:** **expands its neighbourhood** (loads its neighbours). There is a button to **undo the last expansion**.
- **Wheel** to zoom, **drag** to move; **Fit to view** repositions everything.
- **Pause / resume simulation:** the layout is computed with a force simulation; pausing it fixes the positions.
- There are alternative layouts and a 2D/3D view.

## Legend
Colours correspond to **entity types**, and edges to relation types. Click a legend item to **hide or show** that type.

## Exporting
- **Export JSON:** the visible nodes and facts.
- **Export image:** a capture of the map.

## Tips
- Start with few seeds and expand what interests you.
- Very large nodes connected to everything are usually generic entities ("server"): candidates to review in [[Vocabulary]].
- Two nearly identical nodes (same name with a different version or capitalisation) are **possible duplicates**: merge them under *Vocabulary → Duplicates*.
