**English** · [Español](Proveedores-de-IA)

# AI providers

Three sections of administration: **LLM model**, **Embeddings** and **Decider**. Each is a table of **engines**: an engine is the combination of an *endpoint*, a key and a model. MimirSynth talks to any service **compatible with the OpenAI API** (Ollama, vLLM, LM Studio, OpenAI, OpenRouter, your own gateway…).

At the top of each section you see the **status** of the three providers ("LLM: OK · name", "not configured", "down · error…") and a **Check** button.

## What each one is for
| Engine | Required | What it does |
|---|---|---|
| **LLM** | Yes, to ingest | Reads approved proposals and **extracts entities and facts** (using the Graphiti library). Without it, approved proposals stay in "Approved". |
| **Embeddings** | Yes, to search | Turns texts into vectors for **recall** and document search. |
| **Decider** | No | **Closed-decision** model (chooses among options with a probability): automatic proposal triage and the [[Type corrector]]. Without it, everything goes through a curator. |

## Adding an engine
**Add engine** button. Fields:
- **Endpoint (base URL):** the API address, normally ending in `/v1` (`http://ollama:11434/v1`, `https://api.openai.com/v1`…).
- **API key:** stored **encrypted**. For a local service without authentication any text usually works. When editing, empty = keep the current one.
- **Load models:** asks the endpoint for the list of available models. If the endpoint does not offer it, type the name by hand.
- **Model:** the model to use.
- **Small model (LLM only, optional):** for lightweight tasks; defaults to the same one.
- **Confidence threshold (Decider only):** between 0.50 and 0.99 (default 0.80). Below it, the proposal goes to human review.
- **Name** and **Enabled**.
Press **Save**. Then **Test** makes a real call: the result ("OK…" or the error) appears under the engine.

## The table
Columns: name, endpoint, model (with the dimension for embeddings and the threshold for deciders) and **state** (*default*, *disabled*, *no key*). Actions per row: **Test**, **Default**, **Edit**, **Delete**.

There can be **several engines** of each kind; the one marked **Default** is used. When you **delete** an engine, the brains that used it move to the default engine, or to the environment variables if there is no other.

## Environment variables as a fallback
If there is still no engine in the interface, MimirSynth uses `MIMIRSYNTH_LLM_*` and `MIMIRSYNTH_EMBEDDING_*` ([[Environment variables]]). Add your engine there to manage it from the interface.

## Embeddings: the decision that cannot be undone
**An embedding engine's model and dimension cannot be changed** once created: the vectors already stored depend on it, and vectors from different models are not comparable. If you need to change model, you must **reindex everything** (episodes and documents) with the new one.
- Choose a quality model from the start. `nomic-embed-text` (768 dimensions) is a local, lightweight option.
- It **must be the same model** Graphiti uses on that FalkorDB if you have another Graphiti writing to it.
- The **minimum similarity** threshold for documents ([[Recall and ingestion]]) depends on the model: recalibrate it if you change it.

## Tips for the LLM
- To extract facts well, a **capable** model is advisable (not the smallest).
- **"Reasoning" models:** some return their reasoning instead of the JSON and extraction fails with empty responses. If it happens, use a proxy that disables *thinking* or a non-reasoning model.
- **Rate limits:** if your provider limits requests, ingestion retries several times (see *Ingestion retries* in [[Recall and ingestion]]) and reduces concurrency.
- A cloud provider receives the **text of your proposals and episodes**. If it is sensitive information, use a local model.

## Tips for the decider
- It works well with small models (it answers few options).
- Start with a **high threshold (0.9)** so it only approves the obvious; lower it if you see too much going to review.
- It never rejects on its own: anything doubtful goes to a curator.
