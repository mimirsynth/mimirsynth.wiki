**English** · [Español](Glosario)

# Glossary

| Term | Meaning |
|---|---|
| **Alias** | A rule saying "this relation reads as that other one". Applies on reading; does not change the graph. See [[Relations and aliases]] |
| **Brain** | An isolated knowledge domain: its graph, ontology, documents, members. See [[Concepts]] |
| **Bi-temporal** | Storing two dates per piece of data: when it happened and when it was recorded |
| **Contributor** | A role that can propose memory and upload documents, but whose contributions go through review |
| **CoALA** | A cognitive framework for agents (episodic, semantic, procedural memory…) that inspires the design |
| **Injected context** | The block of text recall returns, ready to put in an agent's prompt |
| **Quarantine** | The state of a proposal awaiting review, before entering the graph |
| **Curator** | A role that approves or rejects proposals and corrects facts |
| **Decider** | A closed-decision model that triages proposals and suggests types |
| **Embedding** | A numeric representation of a text, used to search by meaning |
| **Entity** | A "thing" in the graph: person, server, application, project… |
| **Episode** | A text as it was told; immutable, and the source of the facts |
| **FalkorDB** | The graph database where knowledge is stored |
| **Graphiti** | The library that extracts entities and facts from texts and maintains the temporal graph |
| **Fact** | A statement between two entities, with validity dates |
| **Ingestion** | The process by which an approved proposal becomes entities and facts |
| **Invalidate** | Mark a fact as no longer true, keeping its history |
| **Instance** | One full installation of MimirSynth, with all its brains |
| **LLM** | Large language model; here, the one that extracts the facts |
| **MCP** | A protocol for connecting tools to AI agents (on the roadmap) |
| **OIDC** | A standard for signing in with an external identity provider |
| **Ontology** | The list of entity and relation types (and rules between them) that guides extraction |
| **Proposal** | A memory contribution awaiting approval |
| **pgvector** | A PostgreSQL extension to store and search vectors |
| **Promote to memory** | Turn a passage of a document into a proposal |
| **Recall** | The search combining facts, episode texts and documents to give an agent context |
| **RRF** | "Reciprocal rank fusion": a way to mix several ranked lists |
| **Slug** | A short identifier of a brain, used in API addresses |
| **SMTP** | The email-sending protocol |
| **TOTP** | A 6-digit code that changes every 30 seconds (two-factor with an app) |
| **API token** | A credential for an agent to access a brain |
| **Current** | A fact that is still true (not invalidated) |
