**English** · [Español](Trabajos)

# Jobs

The **job queue**: everything the application does **in the background** for the active brain. It is used to see whether something is slow, failing or waiting, and to retry or cancel.

## What a job is
Any task that takes long enough not to be done in the request itself:
- **Ingestion** of an approved proposal (the LLM extracts entities and facts).
- **Indexing** of a document (chunking, embeddings).
- **Scanning** a folder or syncing a wiki.
- **Analysis** by the type corrector.
- System maintenance tasks (for example, purging old jobs).

## The list
Each job shows its **type**, **title**, **state**, **progress** (done / total, with a bar), who launched it (or "system" if automatic) and the dates.

| State | Meaning |
|---|---|
| Queued | Waiting its turn |
| Running | Executing, with its progress |
| Finished | Ended well |
| Failed | Ended with an error (the reason is visible) |
| Cancelled | You stopped it |

Filters: **State** (with counters) and **Type**. Each column can be sorted and filtered.

## Grouped rescans
Scheduled folder rescans repeat endlessly and almost never find anything. To avoid filling the list with noise, **consecutive, identical** runs that ended well and were launched by the system are **folded into a single row**: "Scheduled folder scan · 20 consecutive runs with no issues", with the date range. Press **Show N** to expand them and **Hide** to fold them. Failed jobs, retries and anything launched by a person are **always shown separately**.

## A job's detail
Opening it shows a panel with:
- Creation, start and end dates, and **duration**.
- Who launched it and, if it is a retry, of which.
- The **parameters** it was launched with.
- The step-by-step **log** with the time of each line.
- The **error** if it failed.

## Actions
- **Cancel:** stops a queued or running job (it stops at the next safe point).
- **Retry:** launches a new job with the same parameters. It appears as "retry of #N".
You need enough role for the original action (for example, administrator for document ones).

## Retention
To avoid filling the database:
- Finished scheduled rescans **with no issues** are deleted after **7 days**.
- The rest of finished, failed and cancelled jobs are kept for **60 days**.
Purging runs on start and every hour. Both periods are changed in [[Recall and ingestion]].

## If something gets stuck
- A job "Running" for a long time is usually waiting on the LLM (provider rate limit): it retries by itself several times before failing. Check [[AI providers]].
- If the service restarts with jobs half-done, on start they are marked **failed ("interrupted by a service restart")** and idempotent ones (such as scans) are relaunched automatically; the others you can retry by hand.
- Many failures in a row with the same error: look at the job's log and at [[Troubleshooting]].
