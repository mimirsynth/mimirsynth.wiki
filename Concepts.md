**English** · [Español](Conceptos)

# Concepts

A few ideas are worth having clear before using MimirSynth. Everything else builds on them.

## Memory with history
A normal database stores the current value and forgets the previous one. MimirSynth stores **what was known and when**. If one day you say "the database runs on server 1" and weeks later "it now runs on server 2", the first fact is not deleted: it is **invalidated** (it stops being true from a date) and the second becomes the current one. You can ask for the current state or for how it was at any moment in the past.

## The four levels of information
| Level | What it is | Where you see it |
|---|---|---|
| **Episode** | A text exactly as it was told: a note, a message, an approved proposal. It is immutable. | [[Journal]] |
| **Entity** | A "thing" the texts refer to: a person, a server, an application, a project. | [[Graph]], [[Vocabulary]] |
| **Fact** | A statement between two entities, with a start date and, if it stops being true, an end date. ("Service X runs on server Y.") | [[Facts]] |
| **Document** | A file or a wiki page: the original is kept and searched by its content, but it is not turned into facts. | [[Knowledge]] |

Facts and entities are **extracted automatically from episodes** with a language model (LLM). Documents, on the other hand, are indexed and always cited with their provenance.

## Brain
A **brain** is an isolated knowledge domain: it has its own graph, ontology, documents, members and tokens. It is used to separate, for example, a team's technical memory from each member's personal one. Nothing in one brain is visible from another. You switch brain with the selector in the side bar.

## Proposals and quarantine
What a **contributor** (or an agent with a contributor token) writes **does not go straight into the graph**: it is stored as a pending **proposal**. A **curator** (or a "decider" model, if configured) reviews it and only when approved is it ingested. That way an agent that makes a mistake does not pollute the memory. A curator's proposals are approved on submission. See [[Proposals]].

## Ontology and vocabulary
The **ontology** is the list of entity types (Service, Person, Server…) and relation types (RunsOn, DependsOn…) the ingestor may use. Without it the model invents types and relations freely, with a lot of noise. The **vocabulary** is the screen where you maintain it: unify similar relations, merge duplicate entities, fix types. See [[Vocabulary]].

## Recall
**Recall** is the search an agent does before answering. It combines, without calling an LLM and in a fraction of a second: current and historical facts, fragments of the original texts and (if any) document passages. The result is a block of context ready to paste into the prompt. You try it by hand in [[Ask]] and agents use it through the [[REST API]].

## Roles
Each person has a **role per brain** (reader, contributor, curator, administrator, owner) and may also be an **instance administrator**. See [[Roles and permissions]].

## Jobs
Everything slow (ingesting a proposal, indexing a document, rescanning a folder) is done in the background and appears in [[Jobs]] with its progress.

## The three AI models
MimirSynth needs, at most, three OpenAI-compatible endpoints (configured in [[AI providers]]):
- **LLM:** extracts entities and facts from approved proposals.
- **Embeddings:** turns texts into vectors to search by meaning.
- **Decider** (optional): a closed-decision model that automatically approves what is clearly factual and suggests type corrections.
