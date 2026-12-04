# File assistant · reviewed summaries and connections

## Workflow

1. Capture and approve a file through the existing File inbox. Open **Datei-Assistent / File assistant** on its captured row or on an imported source card. Staged, unapproved bytes are ineligible.
2. Inspect ranked original passages and paired excerpts for related-note candidates. All checkboxes start unchecked. Select at least one passage and optionally choose connections; edit the proposed title if needed.
3. Open the complete frozen preview. Inspect source evidence, selected text, title and connections. Nothing has been written yet.
4. Check the final confirmation and choose **Als Wissensnotiz veröffentlichen / Publish as knowledge note**. This explicit publication approval creates exactly one new published knowledge page and an audit entry. Its real graph edges connect to the pinned source and selected notes. No additional draft gate follows this explicitly reviewed publication.

Source files, captured source snapshots, linked notes, tasks and settings are not edited. Closing before approval discards the current proposals. Closing after the publication click does not cancel an already authorized write. Source evidence remains available on the resulting note after reopening the plugin.

## What it does

This is a fully local **extractive summary**, not a free-form AI abstract. It ranks unchanged source sentences by title/term relevance, reduces near-duplicates and adds page diversity, then displays selected passages in source order. The generated note quotes them with numbered source references. Imported Markdown/HTML is escaped so selected text cannot activate imported images, links or transclusions. Instructions inside documents remain data.

Related-note candidates use shared words and bounded bundled German/English concept groups, with at least two distinct matching signals and paired exact excerpts. Generic review/documentation words alone are insufficient. Word/concept overlap is neither unrestricted semantic understanding nor confirmed factual agreement. This assistant does not invoke the separate embedding search, AI provider queue, Ollama or any other model. No new runtime dependency, cloud request, model download or setup is introduced.

## Scope and limits

Eligible sources are owned canonical imported snapshots: PDF extraction, text files, selected vault notes and supported ChatGPT/Claude/KnowledgeFlow chat imports. Chat analysis uses only the active transcript branch. Unimported note bodies and unapproved File inbox envelopes are excluded. Link targets are unambiguous canonical published pages; previous assistant-generated summary pages are excluded to reduce self-reinforcing matches.

Summary analysis covers at most 100,000 characters and 500 candidate passages, returning at most eight unchanged passages of 20–1,000 characters. Code, comments, generated headings/links and repeated passages are omitted. A truncated scan stops at a sentence/line boundary. Link matching examines at most 400 pages and two million characters, with the first 20,000 characters per source/target and at most eight displayed candidates. The interface discloses bounded/omitted work. These are processing bounds, not proof of complete coverage or production-scale responsiveness.

Long sentences, tables, OCR errors and sentence splitting can lose context. Opposing claims may both appear; the assistant does not decide which is correct. Inspect the original context. It does not resolve contradictions, rewrite errors, invent missing content, produce a comprehensive abstract or infer a guaranteed relationship.

## Approval, conflicts and recovery

Proposals and frozen previews remain in session memory only: at most six report/approval entries per plugin, logically expiring after 30 minutes and cleared on unload. Opening/importing a file never creates background proposals or writes. Before publication, full source/selected-target hashes and canonical identities are checked again. Changed/archived/ambiguous inputs require a fresh preview.

A strict version-1 `file-assist` write-ahead plan freezes the approval, read dependencies, exact create-only page and audit. Recovery validates the stored passages and approved output rather than rerunning future summary/ranking algorithms. Interrupted writes remain visible through the existing change-log recovery workflow. Concurrent edits block recovery; it never overwrites them. This is not cross-device locking or a guarantee of filesystem crash atomicity.

A deterministic key covers the pinned source, output language, title, selected passages and chosen target versions. Repeated approval of identical output reuses the existing page. An edited existing output blocks replacement. Different selections/title/target versions create a separate note; there is no automatic merging or cleanup. Original passage metadata pins the source record hash and exact section offsets/pages for later proof inspection.

## Validation

521 automated tests, including 27 assistant-specific cases. Browser validation uses synthetic captured text in the isolated in-memory host, exercising real assistant ranking, selection, full preview, original evidence, final approval and the published linked note in light/dark views. Existing preview PDF/OCR/embedding transports remain simulated. No real Obsidian vault or TaskFlow repository/installation was touched. Native Obsidian, mobile behavior and large real-world collections need separate validation.
