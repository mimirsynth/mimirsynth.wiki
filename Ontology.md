**English** · [Español](Ontolog%C3%ADa)

# Ontology

A brain's **ontology** defines which **entity types** and **relation types** the ingestor may extract when writing, and between which types each relation is allowed. **Without an ontology, the model invents types and relations freely**, and the graph fills with variants and noise. With it, extraction is much more consistent.

> Ontology changes **guide future ingestions** and do not modify what is already in the graph. To fix what is stored, use [[Entity types]], [[Relations and aliases]] and the [[Type corrector]].

The **Ontology** tab of [[Vocabulary]]. Only brain administrators edit it.

## What it contains
1. **Entity types** (edited in their own tab, [[Entity types]]).
2. **Relation types:** *PascalCase* name without spaces (`RunsOn`) and a **description** of when it is used.
3. **Map rules:** which relations are allowed between which pairs of types. For example, between *Service* and *Server*, `RunsOn` is allowed. A rule has a **Source**, a **Target** and the list of **allowed relations** between them.
4. **Extraction instructions:** free text (up to 4,000 characters) given to the LLM: what is important, how to classify, what to avoid.

## Applying a package
A **package** is a starter ontology. The installation includes:
- **generic:** 8 general entity types (Person, Organization, Location, Event, Document, Project, Decision, Topic) and 7 relations.
- **infrastructure:** 16 entity types for IT operations (Host, Guest, Service, Workflow, Network, Storage, Incident, Decision, Procedure, Location, Event, Organization, Document, Person, Topic, Object) and 12 relations, with classification instructions.

Pick one under **Apply package**. **Replacing the ontology overwrites** the current types, relations, map and instructions, **including changes made by hand**. Apply it at the start, not over an ontology you have worked on.

## Editing by hand
- **Relations:** add, edit the description or remove. Removing a relation also removes it from the map rules that use it (the notice tells you how many).
- **Map rules:** add or edit (choose source, target and tick the allowed relations) or remove.
- **Instructions:** edit the guidance text.

## Writing good descriptions
The LLM decides by looking at the descriptions. Good ones:
- Say **when yes** and **when no**, with real examples.
- Resolve your domain's typical confusions ("Proxmox nodes are *Host*, never *Location*").
- Are specific and short.

## What happens if an extraction goes outside the ontology
Ingestion does not block it: the **proposal report** ([[Proposals]]) says how many entities ended up *untyped* and which types fell outside. That is how you see what the ontology is missing.
