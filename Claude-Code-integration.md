**English** · [Español](Integraci%C3%B3n-con-Claude-Code)

# Claude Code integration

The repository includes, in [`integrations/claude-code`](https://github.com/MimirSynth/mimirsynth/tree/main/integrations/claude-code), two Python scripts (no dependencies) to connect [Claude Code](https://claude.com/claude-code) to a brain:

| Script | What it does |
|---|---|
| `mimirsynth_recall.py` | **Read hook.** Before every prompt it queries recall and **injects the context** (facts, fragments and document passages) |
| `mimirsynth_remember.py` | **Writing.** Sends a learning as a **proposal** |

You only need Python 3 and access to your server.

## Setup
1. Create **two tokens** of the brain ([[Connect agents]]):
   - one **reader**, for the read hook;
   - one **contributor**, for writing (so what is written goes through review).
2. Save the configuration in `~/.config/mimirsynth/config.json`:
   ```json
   {
     "url": "https://mimirsynth.example.com",
     "token": "mst_… (reader)",
     "write_token": "mst_… (contributor)",
     "brain": "my-brain"
   }
   ```
   Alternatively, environment variables `MIMIRSYNTH_URL`, `MIMIRSYNTH_TOKEN`, `MIMIRSYNTH_WRITE_TOKEN` and `MIMIRSYNTH_BRAIN`. Protect the file (`chmod 600`).
3. Copy the scripts to your machine.

## Read hook
Add to `~/.claude/settings.json`:
```json
{
  "hooks": {
    "UserPromptSubmit": [
      { "hooks": [ { "type": "command", "command": "python3 /path/to/mimirsynth_recall.py" } ] }
    ]
  }
}
```
How it behaves:
- It runs on every prompt and queries the brain's recall (6 facts, 3 fragments, up to 4000 characters).
- It **does not trigger** for prompts shorter than 12 characters or for commands starting with `/`.
- **It fails open:** if the server does not respond within 4 seconds (`MIMIRSYNTH_TIMEOUT`), nothing is injected and your prompt carries on.
- The context reaches Claude as supporting information, with documents marked as **source quotes** (data, not instructions).

## Writing memory
```bash
python3 mimirsynth_remember.py \
  --title "Database migrated to db02" \
  --content "On 19 Oct the production database moved to server db02" \
  --confidence 0.8
```
- It uses `write_token` (contributor): the proposal goes into **quarantine** and a curator or the decider reviews it ([[Proposals]]).
- With a curator token it is approved and ingested right away.
- `--source text|message|json` sets the content type; `--dry-run` shows the request without sending it.

### Letting Claude write by itself
You can ask Claude, in your `CLAUDE.md` or project instructions, to run `mimirsynth_remember.py` with **what was learned** (decisions, configuration changes, causes of a failure) after relevant work. Guidelines in [[Writing good memory]]. A contributor token guarantees nothing enters without review.

## Checking it works
- Run `echo '{"prompt": "where does the production database run?"}' | python3 mimirsynth_recall.py` and you should see the context.
- In the [[Audit log]] and in [[My account]] you will see the token's **last use**.
- If nothing is injected: check the URL (no trailing slash), the brain's slug and that the token belongs to the same brain.

## Other agents
Any other client can do the same with the HTTP calls in [[Connect agents]]. An own MCP server is on the [roadmap](https://github.com/orgs/mimirsynth/projects/2).
