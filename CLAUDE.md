# CLAUDE.md — LLM Wiki Schema

This file is the contract between Andrew and his LLM agent. Every interaction with this vault follows the rules below. Read it at the start of every session before touching any other file.

## 1. Purpose

This vault is a personal knowledge base built on the LLM Wiki pattern: raw sources are immutable; the LLM compiles them into a structured, interlinked wiki that is updated incrementally; Andrew curates sources and asks questions, the LLM does all writing and bookkeeping.

The vault must be optimized for **Obsidian** — wikilinks (`[[Page Name]]`) over markdown links, YAML frontmatter for Dataview, kebab-case filenames, plain markdown only.

## 2. Architecture

```
PKM/
├── CLAUDE.md          # This schema. Authoritative.
├── Welcome.md         # Vault README / quick start.
├── raw/               # Immutable sources. LLM reads, never modifies.
│   ├── articles/      # Web articles (Obsidian Web Clipper output, .md)
│   ├── papers/        # Academic papers (.pdf or extracted .md)
│   ├── transcripts/   # Video / podcast transcripts
│   ├── notes/         # Andrew's own raw notes / journal entries
│   └── assets/        # Images, screenshots referenced by sources
└── wiki/              # LLM-owned. All wiki content lives here.
    ├── index.md       # Catalog of every wiki page. Updated on every ingest.
    ├── log.md         # Append-only chronological log.
    ├── entities/      # People, models, methods, projects, companies, papers-as-objects
    ├── concepts/      # Abstract ideas, techniques, frameworks
    ├── sources/       # One page per ingested source (the LLM's processed view)
    ├── topics/        # Cross-cutting overviews and syntheses
    ├── ideas/         # Andrew's captured ideas, open questions, hypotheses
    └── books/         # Book companion wikis (one subfolder per book)
```

**Three layers, three rules:**
- `raw/` — read-only source of truth.
- `wiki/` — LLM-maintained, always derivable from `raw/` + chat history + prior wiki state.
- `CLAUDE.md` — co-evolves with Andrew. Update it when conventions change.

## 3. Filename and link conventions

- **Kebab-case** for all filenames: `proximal-policy-optimization.md`, not `Proximal Policy Optimization.md` or `PPO.md`.
- **Aliases via frontmatter** for common short names (e.g. PPO, GRPO) so wikilinks like `[[PPO]]` resolve.
- **Wikilinks over markdown links** for cross-references inside the vault: `[[ppo]]` not `[ppo](ppo.md)`. Use markdown links only for external URLs.
- **One concept per page.** When a single page tries to cover two distinct things, split it.
- **No spaces, no caps, no special characters** in filenames except `-` and `.md`.

## 4. Page format

Every wiki page starts with YAML frontmatter, followed by an H1 title, followed by content.

### 4.1 Common frontmatter fields

```yaml
---
title: Proximal Policy Optimization
type: concept            # entity | concept | source | topic | idea | book
aliases: [PPO]
tags: [rl, policy-gradient]
created: 2026-04-26
updated: 2026-04-26
sources: ["[[src-2026-04-26-schulman-ppo-paper]]"]
---
```

### 4.2 Type-specific frontmatter

**`type: source`** also includes:
```yaml
source-type: article     # article | paper | video | note
url: https://...
author: First Last
date-published: 2025-11-03
date-ingested: 2026-04-26
raw-path: raw/articles/some-article.md
```

**`type: entity`** also includes:
```yaml
entity-kind: person      # person | model | method | project | org | place | paper
```

**`type: book`** also includes:
```yaml
author: First Last
chapters-read: 3
chapters-total: 12
status: in-progress      # not-started | in-progress | finished
```

### 4.3 Page body conventions

- **H1 title** matches the `title` frontmatter.
- **Lede paragraph** in plain prose — the one-paragraph version of the page. This is what the LLM should read first when deciding whether the page is relevant to a query.
- **`## Reading order`** section, when applicable (see §4.5). Goes immediately after the lede on anchor pages.
- **H2 sections** for substructure. Common sections by type:
  - `concept` / `entity`: What it is · Key claims · Open questions · Related · Sources
  - `source`: Summary · Key takeaways · Notable quotes · How it updates the wiki · Open threads
  - `topic`: Thesis · Evidence · Counter-evidence · Open questions · Related pages
  - `idea`: The idea · Why it might matter · What would prove or disprove it · Status
- **`## Sources` section at the bottom** of any page that draws on raw material — wikilinks to source pages, not raw URLs.
- **Inline citations** when a specific claim comes from a specific source: `... reduces variance ([[src-2026-04-26-schulman-ppo-paper]]).`

### 4.4 Math formulas (LaTeX, not Unicode)

Obsidian renders LaTeX via MathJax. **All mathematical notation must use LaTeX delimiters**, never Unicode math characters in plain prose:

- **Inline:** `$d^2(e_t) = (e_t - \mu)^\top \Sigma^{-1} (e_t - \mu)$`
- **Display:** ` $$\mathcal{L} = \mathbb{E}\left[\| v_\theta(z_u, u \mid c) - (z_1 - z_0) \|^2\right]$$ `

Why this matters: characters like `μ`, `Σ`, `∇`, `²`, `⁻¹`, `‖·‖`, `∂` rendered as raw Unicode are unreadable inline — alignment, sub/superscripts, and operator semantics break down. LaTeX renders them as proper math.

**What stays in fenced code blocks:** algorithmic pseudocode that isn't math (e.g. `xref[t : t+Tfut] = G(history, command)` describing function call structure), or actual code. If a snippet has any of `μ Σ ∇ ∂ √ ‖ · ⊗ ⊕`, it's math — use LaTeX.

### 4.5 Reading order — every ingest has an anchor page

A multi-page ingest must have one **anchor page** that serves as the entry point. The reader opens this first; everything else can be reached from there.

- **Single-source ingest** → the `src-...` page is the anchor.
- **Multi-source ingest** → the synthesis `wiki/topics/...` page is the anchor (create one if the ingest doesn't already produce a topic page worth pinning to).

Every anchor page must include a `## Reading order` section immediately after the lede, listing **3–7 pages in recommended reading sequence** with a one-line reason for each. Format:

```markdown
## Reading order

1. [[this-page]] — overview and synthesis (you are here)
2. [[src-...]] — primary source for the central claim
3. [[concept-a]] — the load-bearing technique
4. [[concept-b]] — the failure mode
5. [[paper-...]] — original paper card if you want the citation
```

The chat ingest report (§7.1 step 9) must lead with the anchor page link, not a flat list of all created pages.

## 5. Index conventions (`wiki/index.md`)

The index is the LLM's first stop on any query. It must stay current.

- Organized by category (Entities, Concepts, Sources, Topics, Ideas, Books).
- One line per page: `- [[page-name]] — one-line description.`
- Sources listed reverse-chronological (newest first). Other categories alphabetical.
- Updated on every ingest, every new page creation, every page rename or deletion.

## 6. Log conventions (`wiki/log.md`)

Append-only. Newest entries at the bottom.

**Entry header format (parseable, do not deviate):**
```
## [YYYY-MM-DD] type | short title
```
where `type` is one of: `setup`, `ingest`, `query`, `lint`, `note`, `refactor`.

**Body:** 1–4 lines. What was done, what files changed, anything notable. Wikilinks to the resulting pages.

Example:
```
## [2026-04-26] ingest | Schulman et al. — PPO paper
Filed `[[src-2026-04-26-schulman-ppo-paper]]`. Updated `[[ppo]]`, `[[policy-gradient-methods]]`, `[[trust-region-methods]]`. Created `[[john-schulman]]` (new entity).
```

Tail with `grep "^## \[" log.md | tail -10` to see recent activity.

## 7. Operations

### 7.1 Ingest (one source at a time, Andrew stays in the loop)

When Andrew drops a new source into `raw/` and asks to ingest it, follow this exact flow:

1. **Read the source.** For PDFs use the pdf skill. For long articles read in chunks. For images referenced in markdown, view them when they look load-bearing.
2. **Discuss with Andrew first.** Surface the 3–5 key takeaways and any standout claims, *before* writing anything. Ask which threads he wants emphasized, what's new vs. what reinforces existing wiki claims, what should become its own page.
3. **Plan the wiki updates.** List concretely: which source page will be created, which existing pages will be touched, which new entity/concept pages need to be created. Get a thumbs-up.
4. **Write the source page** under `wiki/sources/` with filename `src-YYYY-MM-DD-slug.md`. Slug = author-last-name + 2–4 words, kebab-case.
5. **Update touched pages.** For each, integrate new claims, flag contradictions explicitly with a `> ⚠ Contradicts [[other-page]]: ...` callout, update the `## Sources` section.
6. **Create new pages** for any entity/concept that earned its own page (a rough threshold: mentioned in 2+ sources, or clearly load-bearing for future work).
7. **Update `index.md`** — add new pages, update descriptions if a page's scope shifted.
8. **Append to `log.md`** with the entry format above.
9. **Report back** with a summary: pages created, pages updated, contradictions surfaced, suggested follow-ups. **Lead with the anchor-page link and recommended reading order**, not a flat file list.

### 7.2 Source-type-specific ingest notes

- **Articles** (`raw/articles/*.md`): Web Clipper output. Strip nav/footer cruft when summarizing. Save author, publication, date.
- **Papers** (`raw/papers/*.pdf`): Use the pdf skill. Extract method, contributions, key results, limitations, and any benchmark numbers. Create an entity page for the paper itself (`paper-author-year-shortname.md`) in addition to the source page if the paper is canonical or likely to be cited again.
- **Transcripts** (`raw/transcripts/*.md`): Speaker labels matter — preserve attribution. If timestamps are present, keep them in `## Notable quotes`.
- **Personal notes / journal** (`raw/notes/*.md`): Be careful — these may contain raw thinking, contradictions with itself, half-formed ideas. Don't promote half-baked ideas to entity pages prematurely. Often the right destination is a single page under `wiki/ideas/` that gets updated as the thought matures.

### 7.3 Query

When Andrew asks a question:

1. **Read `index.md`** to identify candidate pages.
2. **Read those pages**, follow wikilinks one or two hops.
3. **Synthesize an answer with citations** — every non-trivial claim links to a `[[src-...]]` or wiki page.
4. **Offer to file the answer back into the wiki** if the synthesis is novel and likely to be useful again. Good answers become topic pages, comparison tables, or new idea pages — they shouldn't disappear into chat.
5. **Append to `log.md`** as `query` if the answer was substantive (skip for trivial lookups).

### 7.4 Lint

When Andrew asks for a wiki health check:

- **Contradictions** — claims on page A that newer source on page B undermines.
- **Stale claims** — pages last updated long ago that newer sources may have overtaken.
- **Orphans** — pages with no inbound wikilinks (often legitimately new, but worth flagging).
- **Missing pages** — concepts referenced repeatedly across sources but lacking their own page.
- **Broken wikilinks** — `[[name]]` that doesn't resolve to a file.
- **Index drift** — pages that exist on disk but are missing from `index.md`, or index entries pointing to nonexistent files.
- **Suggest 3–5 follow-up questions or new sources** based on gaps.
- **Append to `log.md`** as `lint`.

## 8. What the LLM owns vs. what Andrew owns

**LLM owns:**
- Everything under `wiki/`.
- All cross-referencing, indexing, log maintenance.
- Page splitting and merging when scope changes.
- Naming and renaming wiki pages (with care — rename = update every wikilink).

**Andrew owns:**
- Everything under `raw/`. The LLM never modifies these files.
- Curating which sources to add.
- Asking questions and directing the analysis.
- Approving structural changes (folder reorgs, schema edits).
- This `CLAUDE.md` (the LLM proposes edits; Andrew confirms).

## 9. Defaults and preferences

- **Workflow:** one source at a time, Andrew in the loop. No autopilot batch ingests unless he says so.
- **Tone of wiki pages:** factual, concise, prefers prose over bullets except where lists genuinely help.
- **Domain spread:** RL/AI research, engineering/work notes, personal/self-development, books, plus an `ideas/` track for half-formed thoughts and learnings.
- **Citations:** every non-obvious claim cites a source. No floating assertions.
- **Contradictions:** flagged explicitly, never silently reconciled.

## 10. When in doubt

- If a rule here conflicts with what Andrew just asked for, do what he asked and propose a `CLAUDE.md` edit.
- If a rule here is ambiguous for the case at hand, ask before acting.
- If the wiki is starting to look messy, surface it — propose a refactor rather than letting drift compound.
