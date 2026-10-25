**English** · [Español](Resumen)

# Overview

The home screen. It shows the state of the **active brain** at a glance: how much knowledge it holds, how it has evolved and what matters most in it. It is read-only.

## Figures
| Figure | Meaning |
|---|---|
| **Episodes** | Texts stored as they were told (notes, messages, approved proposals). Below, how many were added this week. |
| **Entities** | Distinct things the graph knows (servers, people, applications…). |
| **Facts** | Statements between entities, current and invalidated. Below, those learned this week. |
| **Invalidated** | Facts that **stopped being true**: they are kept as history. |
| **Communities** | Groups of strongly related entities (only if computed). |

The header text also gives the **last episode** and when it arrived.

## Charts
- **Weekly activity (last 26 weeks):** facts learned, episodes and facts invalidated per week. It shows whether the brain is "alive" and whether there are peaks of change.
- **State of the facts:** current, invalidated and *future* (those with a start date later than today).
- **Entities by type:** the 8 classes with most entities. Many "untyped" or generic ones suggest working on the ontology ([[Vocabulary]]).
- **Most used relations:** the relation types with most facts. A huge tail of odd relations usually means the vocabulary is not normalised.
- **Most connected entities:** the nodes with most facts; they are usually the brain's central topics.

## Document knowledge
At the bottom, how many **documents** and **indexed chunks** there are and in what state: *indexed*, *indexing*, *queued* or *with error*. Documents are managed in [[Knowledge]].

## Tips
- If everything is zero, nothing has been ingested yet: create a proposal ([[Proposals]]).
- If episodes grow but facts do not, extraction is not working: check the LLM in [[AI providers]] and the failed [[Jobs]].
