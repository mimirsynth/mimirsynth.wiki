**English** · [Español](Vocabulario)

# Vocabulary

The **vocabulary** is the set of relation and entity types that exist in the graph. Over time the LLM creates hundreds of variants ("RunsOn", "IsHostedOn", "HostedOn"…) and duplicate entities ("Server 1", "server-1"). This screen is for **seeing that mess and fixing it** without touching the graph by hand.

## Summary cards
| Card | What it counts |
|---|---|
| **Relation types** | How many there are "raw" and how many after normalising the format |
| **Generic facts** | Facts in uninformative relations (`RELATES_TO`, `MENTIONED_IN`…) |
| **Long tail** | Relations used by very few facts (≤ 2), which are usually noise |
| **Entities** | Total and by type |
| **Possible duplicates** | Entities with the same name except for version or capitalisation |

## Tabs
| Tab | Purpose | Who |
|---|---|---|
| [[Relations and aliases]] | See all relations and unify similar ones with aliases | Reading: everyone · Aliases: administrator |
| [[Entity types]] | See, rename, merge and define entity types | Administrator |
| [[Type corrector]] | Reclassify entities left with a generic type | Administrator |
| [[Ontology]] | Define which types and relations the ingestor may extract | Administrator |
| **Aliases** | List of active aliases, with the option to remove them | Administrator |
| [[Merge duplicates]] | Join entities that are the same thing | Administrator |

## A good order of work
1. Apply an **ontology package** or define your types ([[Ontology]]): it keeps the mess from growing.
2. After a few weeks of use, review **Relations**: unify variants with aliases.
3. Review **Duplicates** and merge.
4. Run the **Type corrector** to reclassify generic entities.
5. Look at the cards again: the long tail and the duplicates should go down.

## Reversibility
**Aliases** do not modify the graph (they apply on reading) and can be removed whenever you like. Operations that do change data (renaming or merging types, merging entities, applying type corrections) show a **preview**, keep a copy and can be **undone** as long as you have not made another vocabulary change afterwards. Changes are recorded in the [[Audit log]].
