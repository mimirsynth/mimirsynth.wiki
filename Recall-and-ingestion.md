**English** · [Español](Recuerdo-e-ingesta)

# Recall and ingestion

Two sections of the **System** group of administration (instance administrator only).

## Recall
It controls how **documents** are mixed into the recall agents receive, and the text index.

| Setting | Default | Range | What it does |
|---|---|---|---|
| **Minimum similarity of a passage** | 0.66 | 0–1 | Minimum cosine for a document passage to enter recall |
| **Document passages per recall** | 2 | 0–10 | Maximum number of document passages accompanying the facts. **0 disables** documents in recall |
| **Maximum time of the document search** | 0.6 s | 0.1–10 | If it takes longer, recall answers **without documents** (facts are not delayed) |
| **Text index synchronisation** | 10 min | 0–1440 | How often the episode text is copied to the index. **0 = disabled** |

### Calibrating similarity
Similarity depends on the **embedding model**. With `nomic-embed-text`, 0.66 works well. If you change model, recalibrate:
- Too low → loosely related passages get in ("noise").
- Too high → almost none gets in.
Try with real questions in [[Ask]] and see whether the "Documents" section appears and is relevant.

### Document recall budget
Passages are limited in **number** (2 by default), **size** (~600 tokens in total) and **time**. An agent can ask for `docs: 0` in a particular request to not receive them.

### The episode text index
It copies the text of the episodes from FalkorDB to PostgreSQL, chunked, with vectors and full-text search. It is kept up to date only by the periodic synchronisation; curators can force it with **Reindex now** in [[Ask]]. It can always be **rebuilt** from the graph.

## Ingestion and jobs
| Setting | Default | Range | What it does |
|---|---|---|---|
| **Ingestion retries** | 4 | 1–20 | Attempts when the model answers with a rate limit or a transient error |
| **Keep finished jobs** | 60 days | 1–3650 | After this period finished, failed and cancelled jobs are deleted |
| **Keep scheduled rescans** | 7 days | 1–365 | Automatic rescans with no issues are noise (one every few minutes): they are deleted sooner |

Purging runs on start and every hour. More on the queue in [[Jobs]].

> The **concurrency** of LLM calls during an ingestion is set with an environment variable at startup (it is not changed live). See [[Environment variables]].
