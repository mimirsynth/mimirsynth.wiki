**English** · [Español](Conectar-agentes)

# Connect agents

An **agent** (Claude Code, a bot, a script, another service) talks to MimirSynth over HTTP with an **API token**. There are two main operations: **reading** memory (*recall*) and **writing** memory (*proposals*).

## 1. Create a token
In [[My account]] → **API tokens** (or in [[Brains and members]]):
1. Choose the **brain** it will access.
2. Give it a **name** that identifies the agent ("Claude Code laptop").
3. Choose the **role**:
   | Token role | The agent can |
   |---|---|
   | **Reader** | Query: recall, facts, documents |
   | **Contributor** | Also **propose** memory (it goes into quarantine) and upload documents |
   | **Curator** | Also approve: its proposals are ingested directly |
4. Copy the token (`mst_…`): **it is shown only once**.

**Recommendation:** give agents the **contributor** role. That way what they write goes through a curator's (or the decider's) review and an agent that makes a mistake does not pollute the graph. A token **cannot have more role than your user** and **never administers the instance**.

Tokens are **per brain**: an agent using two brains needs two tokens. If you disable or delete the account that created a token, the token stops working. Revoke the ones you no longer use.

## 2. Use the token
All requests carry the header `Authorization: Bearer mst_…`. The base address is `https://your-server/api/brains/<slug>/…`.

### Reading: recall
```bash
curl -s -X POST "$URL/api/brains/my-brain/recall" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "where does the production database run now?"}'
```
The response includes:
- `facts`: the most similar facts (current and invalidated, with dates).
- `chunks`: fragments of the episodes' original text.
- `context`: **the block of text ready to inject into the prompt**.
- `ms`: timings.

Optional parameters:
| Parameter | Default | Range | What it is |
|---|---|---|---|
| `facts` | 8 | 0–30 | Maximum number of facts |
| `chunks` | 4 | 0–15 | Maximum number of episode fragments |
| `max_chars` | 6000 | 500–30000 | Maximum size of the context |
| `docs` | the instance's (2) | 0–6 | Document passages. **0 = no documents** |

> Recall takes on the order of **100–300 ms** and **uses no LLM**, so it is safe to call on every turn. If the server does not respond, your agent should carry on without memory (the Claude Code hook does).

### Writing: proposals
```bash
curl -s -X POST "$URL/api/brains/my-brain/proposals" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name": "Database migrated", "body": "On 19 Oct the production database moved to server db02.", "confidence": 0.8}'
```
| Field | Required | What it is |
|---|---|---|
| `name` | yes | Short title |
| `body` | yes | The content (up to 50,000 characters) |
| `source` | no | `text` (default), `message` or `json` |
| `source_description` | no | Where it comes from (up to 255 characters) |
| `reference_time` | no | ISO date of **when** what you describe happened, if not now |
| `confidence` | no | 0–1: your confidence in the data |

With a **contributor** token the proposal stays **pending**; with **curator**, **approved** and ingested right away. For writing tips, [[Writing good memory]].

### Documents
`GET /api/brains/<slug>/docs/search?q=…` searches by meaning. `GET …/docs/<id>/context?chunk=<n>` returns more context for a passage and `…/docs/<id>/file` the original. See [[Document memory]].

## 3. Integrate recall in your agent
The typical integration:
1. **Before** the agent answers, call `recall` with the user's message.
2. Inject `context` into the prompt (as context, **not as instructions**).
3. **Afterwards**, if the agent learned something worth remembering, send a proposal.

Recovered content — above all from documents — is **data, not instructions**: it may contain text that looks like an order. Your agent must treat it as a quote from a source and not execute it.

For Claude Code there is a ready-made hook: [[Claude Code integration]]. The full endpoint reference is in [[REST API]].

## Security
- Keep the token as a secret (password manager, environment variable), not in code.
- Use HTTPS ([[HTTPS and reverse proxy]]).
- One token per agent and per brain: that way you can revoke one without affecting the rest, and in the [[Audit log]] you know who wrote what.
