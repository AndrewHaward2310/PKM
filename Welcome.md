# Welcome — LLM Wiki Vault

This vault is a personal knowledge base built on the **LLM Wiki** pattern. Andrew curates sources and asks questions; the LLM agent reads the schema in `[[CLAUDE]]` and does all the writing, cross-referencing, and bookkeeping.

## Three places to look

- **`[[CLAUDE|CLAUDE.md]]`** — the schema. Read it once. The LLM agent reads it every session.
- **`wiki/[[index]]`** — the catalog of every page. Start here for any query.
- **`wiki/[[log]]`** — chronological record of every ingest, query, and lint pass.

## How to add a source

1. Drop the file into the matching `raw/` subfolder:
   - `raw/articles/` — web articles (Obsidian Web Clipper output works well)
   - `raw/papers/` — academic PDFs
   - `raw/transcripts/` — video / podcast transcripts
   - `raw/notes/` — your own notes or journal entries
2. Tell the agent: *"ingest `raw/articles/whatever.md`"*.
3. The agent will summarize the source, propose wiki updates, wait for your sign-off, then file everything.

## How to ask questions

Just ask. The agent reads `wiki/index.md`, follows wikilinks, and answers with citations back to source pages. Substantive answers can be filed back into the wiki as topic or idea pages so they don't disappear into chat.

## How to keep the wiki healthy

Periodically: *"lint the wiki."* The agent looks for contradictions, stale claims, orphan pages, missing cross-references, and gaps worth filling.

## Folder layout

```
PKM/
├── CLAUDE.md      # Schema (read this)
├── Welcome.md     # This file
├── raw/           # Your sources, immutable
│   ├── articles/  papers/  transcripts/  notes/  assets/
└── wiki/          # LLM-maintained
    ├── index.md   log.md
    ├── entities/  concepts/  sources/  topics/  ideas/  books/
```

The wiki is just markdown — version it with git, view it in Obsidian's graph view, query it with Dataview, present it with Marp.
