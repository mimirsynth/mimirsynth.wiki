**English** · [Español](Propuestas)

# Proposals

The **contribution quarantine**. It is the only way new memory enters the graph: what a contributor (or an agent with a contributor token) sends **is not incorporated until someone approves it**. That way an agent that makes a mistake, or a doubtful text, does not pollute the memory.

## Flow
```
Submitted ──► (optional decider) ──► Pending ──► Approved ──► Ingested
                                        │              │
                                        └► Rejected    └► Failed ──► (retry)
```
1. **Submit.** A contributor ends up *Pending*. A curator (or higher) ends up *Approved* directly ("approved on submission").
2. **Decider (optional).** If a decider model is configured, it evaluates the proposal: is it factual? What action does it recommend? If both answers exceed the **confidence threshold**, it approves it by itself. If not, it leaves it for a curator. **It never rejects on its own.**
3. **Review.** A curator opens the proposal and **approves** or **rejects** it (with an optional note).
4. **Ingestion.** An approved proposal is sent to the LLM, which extracts entities and facts and adds them to the graph (invalidating those it contradicts). It becomes *Ingested*. If it fails, it stays *Failed* and can be **retried**.

## The list
At the top, the **State** selector with a counter per state: *All*, *Pending*, *Approved*, *Rejected*, *Failed*, *Ingested*. Each row shows title, author, state, confidence and date.

> A **reader** neither sees proposals nor can create them. A **contributor** sees only their own; a **curator** or higher sees all.

## Creating a proposal
The new-proposal button, with:
- **Title:** short and descriptive ("Database migration to PostgreSQL 17").
- **Content:** *what happened or what needs remembering, with exact dates and names*.
- **Confidence (0–1, optional):** how much you trust that data. It is shown to the reviewer.
Writing tips: [[Writing good memory]].

## A proposal's detail
When you open it you see a **timeline**:
- **Submitted:** who and when, and the declared confidence.
- **Review:** whether it was approved on submission, approved by a curator (with their note) or decided by the decider. If it was the decider, it shows which model, the threshold, its two answers with their confidence and the verdict. If the decider was unavailable, the error is shown.
- **Ingestion into the graph:** the id of the created episode, the date, and a **report**: how many entities and facts were created, how many entities ended up *untyped* and which types fell outside the ontology.

## Curator actions
- **Approve / Reject** (with an optional note).
- **Ingest now** or **Retry ingestion** when an approved one has not been ingested or failed.

## Notices you may see
- **"No LLM engine configured":** approved proposals are not ingested and stay in "Approved". An administrator must configure it in [[AI providers]].
- **"No decider":** all contributors' proposals wait for a curator.
- **Ingestion failed:** see the reason in the detail and in [[Jobs]]. The most common errors are a provider rate limit or a model that does not return valid JSON ("reasoning" models sometimes need a proxy that disables *thinking*).

## From an agent
Agents create proposals through the API: [[Connect agents]]. From a document, the **Promote to memory** button in [[Knowledge]] creates a proposal with the passage and its provenance.
