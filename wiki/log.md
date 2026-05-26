# Log

Append-only chronological record of every ingest, query, lint pass, refactor, and major note. Newest at the bottom.

Header format (parseable):
```
## [YYYY-MM-DD] type | short title
```
where `type` ∈ `setup | ingest | query | lint | note | refactor`.

Tail recent activity with: `grep "^## \[" wiki/log.md | tail -10`

---

## [2026-04-26] setup | Initialized LLM Wiki

Created vault structure following the LLM Wiki pattern. Wrote `[[CLAUDE.md|CLAUDE.md]]` schema covering folder conventions, page format, ingest/query/lint workflows, and source-type-specific notes. Initialized empty `[[index]]`. Domains: RL/AI research, engineering/work notes, personal/self-development, books, ideas/learnings. Workflow: one source at a time, Andrew stays in the loop.

## [2026-04-26] refactor | Moved arXiv PDFs to `raw/papers/`

Andrew dropped two arXiv PDFs into `raw/articles/`; per schema, papers belong in `raw/papers/`. Moved with permission: `2602.07439v1.pdf` (TextOp) and `2603.23983v1.pdf` (SafeFlow). No content changes.

## [2026-04-26] ingest | TextOp + SafeFlow (single batch — tightly-coupled papers)

Ingested two arXiv papers as a single batch (deviation from one-at-a-time default — justified by paper 2 being a direct response to paper 1, so cross-references are cleanest if filed together). Source pages: [[src-2026-02-07-xie-textop]], [[src-2026-03-25-cho-safeflow]]. Created paper-as-entity cards [[paper-xie-2026-textop]] and [[paper-cho-2026-safeflow]]. Created stub entities [[weinan-zhang]] (TextOp corresponding), [[teleai]], [[samsung-future-robot-ai-group]]. Created concept pages: [[hierarchical-motion-control]], [[text-driven-motion-generation]], [[motion-tracking-policy]], [[rectified-flow-matching]], [[reflow-distillation]], [[safety-gating]], [[ood-detection-mahalanobis]]. Created topic page [[physics-aware-vs-kinematics-only-motion-generation]] capturing the central architectural disagreement between the two papers. Index updated. Suggested follow-up: ingest the original Rectified Flow paper (Liu et al. 2022) next to anchor SafeFlow's math.

## [2026-04-27] refactor | LaTeX math + reading-order anchor for TextOp+SafeFlow ingest

Andrew flagged two readability issues with the prior ingest: (1) raw Unicode math characters (μ, Σ, ∇, ², ‖·‖, ∂, ᵀ) and ASCII pseudocode for actual math made formulas hard to read in Obsidian, and (2) no clear entry point or reading sequence across the 15 new pages. Codified both as schema rules in [[CLAUDE.md]] (§4.4 LaTeX math, §4.5 Reading order / anchor page) and as feedback memories. Mechanically converted Unicode/ASCII math to LaTeX (`$...$` / `$$...$$`) on: [[rectified-flow-matching]], [[ood-detection-mahalanobis]], [[safety-gating]], [[reflow-distillation]], [[motion-tracking-policy]], [[text-driven-motion-generation]], [[src-2026-03-25-cho-safeflow]], [[src-2026-02-07-xie-textop]]. Designated [[physics-aware-vs-kinematics-only-motion-generation]] as the anchor page for this multi-source ingest and added a `## Reading order` section listing 7 pages in pedagogical sequence. Added a "where to start" callout on both source pages pointing readers to the anchor.
