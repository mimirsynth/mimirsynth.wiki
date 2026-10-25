**English** · [Español](Conocimiento)

# Knowledge

The **document memory**: files and wiki pages that the brain keeps, splits into chunks and lets you search **by meaning and by text**. Unlike episodes, documents are **not turned into facts**: they are cited with their provenance. To understand the design, see [[Document memory]].

The screen has two tabs: **Documents** and **Sources**.

## Documents tab

### Searching
The search bar at the top accepts a natural-language sentence or keywords. Results are **passages** with their citation (document › section), a similarity indicator and three actions:
- **View context:** the neighbouring chunks of the same document.
- **Original:** downloads the file.
- **Promote to memory:** turns the passage into a [proposal](Proposals) (see below).

With no search you see the **table of documents**.

### Uploading files
Drag files into the upload area or press **Choose files**. Formats: **Markdown, text (`.md`, `.markdown`, `.txt`, `.rst`, `.log`), HTML (`.html`, `.htm`) and PDF**. You need at least the **contributor** role.
- Uploads are sent **in parts** and you can upload several at once; you see the state of each one and a **Clear list** button.
- The maximum size of a file and of each part is set by the administrator ([[Folders and limits]]).
- If you upload a file **identical** to one already indexed, it is not duplicated.

### The documents table
Columns with sorting and filtering: title, **source** (where it comes from), size, date and **state**:
| State | Meaning |
|---|---|
| Indexed | Ready to search |
| Indexing | Being chunked and embedded |
| Queued | Waiting its turn |
| Error | It failed (the reason appears on hover or in the detail) |
Filters: **State** (with counters), **Source** and **Folder**.

### A document's detail
Clicking a document opens its panel:
- Metadata: file name, hash (sha256), upload date, source and, where applicable, the origin URL.
- **Download original**, **View full text** (up to the first megabyte) and, for wikis, **Open in the wiki**.
- **Entities it mentions**: the graph entities whose name appears in the text.
- The list of **chunks** (`#0`, `#1`…), each with its section and a button to **promote it to memory**.
- For administrators: **Reindex** (re-chunks and recomputes vectors) and **Delete** (removes the original, the text and the chunks; it cannot be undone). Documents from a folder **cannot be deleted here**: delete them at the origin and rescan.

### Promote to memory
A relevant passage of a document can become **graph knowledge**:
1. Press **Promote to memory** on a chunk.
2. Edit the **text to remember**: it should be a **self-contained** statement.
3. Optional: give it a title.
4. **Send proposal.** If you are a curator, it is approved and the facts are extracted into the graph; otherwise it goes into quarantine.
The document does not change; the proposal carries the provenance (document and section).

## Sources tab
A **source** is where documents come from. There are three types: **Uploads** (the automatic source of the files you upload), **Folder** and **Wiki**. Each source shows its type, origin, how many documents it has, its state and last sync, with actions depending on your role.

### Folders (brain administrator)
A folder is a server directory, mounted **read-only**, whose files are indexed without copying them.
1. **Add folder.**
2. Choose the **authorised root**. Roots are registered by the instance administrator ([[Folders and limits]]); if there are none, the button is disabled and you will see a notice.
3. Optional: a **subfolder** inside the root. It is walked entirely, subfolders included; hidden files are ignored.
4. **Rescan every (minutes):** minimum 5; empty = only when you press **Scan**.
What a scan does: it detects **new, changed** (by size, date and hash) and **disappeared** files, and indexes only what is needed. A *scheduled* scan that finds the folder empty **fails without deleting anything** (in case the volume was unmounted); a *manual* one does empty the index.

### Wikis (instance administrator)
Connect a wiki through its API and its pages are indexed as Markdown, with a snapshot and a link to the original page.
1. **Add wiki.**
2. Choose the **wiki type** (today, **Outline**; adapters can be extended, see [[Document memory]]).
3. Fill in the fields (for Outline: wiki URL and a **read-only API key**). The key is stored **encrypted** and not shown again; when editing, leave it empty to keep the current one.
4. Press to **connect**: the connection is checked and the list of **collections** appears.
5. Tick the collections to index (or none = all), give it a name and a **resync** interval (empty = manual).
On each sync only what changed is reindexed; deleted or archived pages are removed. If the wiki fails halfway (expired key, outage, rate limit), the scan **stops without deleting anything**.

### Actions on a source
**Scan** (now), **Edit** (name, interval, subfolder or collections, key) and **Remove** (deletes the source and its indexed documents; the original files of a folder are not touched).

## How it shows up in recall
If a passage is really relevant (sufficient similarity), [[Ask]] and the API include up to **2 cited passages** in a "Documents" section, capped in size and time. It can be disabled per request. See [[Recall and ingestion]].

> Document content is **data, not instructions**. A document may contain text that looks like an order to the agent; recall marks it as a quote from a source and your agent must treat it as such.
