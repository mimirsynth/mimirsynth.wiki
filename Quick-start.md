**English** · [Español](Gu%C3%ADa-r%C3%A1pida)

# Quick start

From zero to a working memory in about 15 minutes. The details of each step are in the linked pages.

**You need:** Docker with Compose v2, and access to an OpenAI-compatible model service (for embeddings and for an LLM). If you have none, [Ollama](https://ollama.com) locally works for embeddings.

## 1. Start the application
```bash
mkdir mimirsynth && cd mimirsynth
curl -fsSLO https://github.com/MimirSynth/mimirsynth/releases/latest/download/docker-compose.yml
curl -fsSL https://github.com/MimirSynth/mimirsynth/releases/latest/download/env.example -o .env
# edit .env: set POSTGRES_PASSWORD and MIMIRSYNTH_SESSION_SECRET (openssl rand -hex 32)
docker compose --profile bundled up -d
```
Open `http://localhost:8000`. More detail in [[Installation]].

## 2. Create your administrator account
The first time, the screen asks for an **installation code** that appears in the server log:
```bash
docker compose logs mimirsynth | grep -A3 "FIRST START"
```
Paste it, enter your name, email and a password of at least 12 characters. You are in as instance administrator.

## 3. Configure the AI models
Under **Administration → LLM model** add an engine: endpoint (base URL), key, model. Press "Test" and mark it as "Default". Repeat under **Embeddings** (e.g. `nomic-embed-text`, 768 dimensions). See [[AI providers]].

> **Important:** the embedding model cannot be changed after content has been indexed: the stored vectors depend on it. Choose well at the start.

## 4. Create a brain
Under **Administration → Brain access → Create brain** give it a name and, if you like, apply an **ontology package** under *Vocabulary → Ontology*. See [[Brains and members]].

## 5. Add your first memory
Go to **Proposals → new proposal**: write a title and a text with a concrete fact, with exact names and dates ("On 12 October we migrated the production database to server db02"). As administrator it is approved on submission and ingestion starts (you will see the progress under **Jobs**). When it finishes, look at **Facts**, **Journal** and **Graph**.

## 6. Ask it something
In **Ask** write "where is the production database?". You will see the facts, the fragments of the original texts and the context block an agent would receive. See [[Ask]].

## 7. Connect your agent
Create a token under **My account → API tokens** (role *contributor* for agents) and follow [[Connect agents]]. For Claude Code there is a ready-made hook: [[Claude Code integration]].

## 8. (Optional) Documents, users and email
- Upload files or connect a folder or wiki under **Knowledge** ([[Knowledge]], [[Document memory]]).
- Invite more people under **Administration → Users** ([[Administer users]]); configure SMTP email so they receive the invitation ([[SMTP email]]).
- Require two-factor ([[Security and two-factor]]).
