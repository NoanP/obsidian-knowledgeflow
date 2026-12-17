# Changelog

## [1.27.0] - 2026-12-17

- Add explicit folder-category hubs and dashed membership connections to every visible assigned graph note/source. Keep category counts separate from document and content-edge counts; offer category visibility and connection-type filters. Hubs represent real assigned categories, never invented documents.
- Add graph-wide local link suggestions for eligible sources, published knowledge and explicitly selected topic-folder notes. Show matching words/concepts and exact paired excerpts; start unchecked, require a separate frozen preview and explicit approval. No provider calls or automatic semantic edges.
- Persist approved graph-only relations separately from immutable originals through a versioned, vault-bound write-ahead journal with endpoint hashes, conflict checks, idempotent pair identities, quarantine and explicit recovery. Preserve existing journal validators.
- Solid content links and category-colored dashed membership lines remain distinct in WebGL and the perspective fallback. Preserve exclusive document colors and 3D pan/zoom/rotation through filtering.

## [1.26.0] - 2026-12-17

- Replace the task board and task archive with a compact continuous list: title, due date, priority and direct status selection. No draggable rows or uneven status columns.
- Expand a task title to edit notes, toggle subtasks, inspect tags/linked knowledge, edit, open or archive/restore the task. Details load on demand; unsaved note drafts and expanded rows survive refreshes.
- Preserve search, filters, sort preferences, recurrence/project exclusions, completion auto-archiving and all existing storage formats. Calendar and project workspaces remain unchanged.
- Reflow rows in narrow panes without hiding task dates or priorities; retain semantic tables and keyboard-accessible actions.

## [1.25.3] - 2026-12-15

- Keep every real connection between visible Synapsenraum notes clearly visible before hover, in both WebGL and the perspective Canvas fallback.
- Hover/selection still highlights related connections without dimming unrelated connections to near-black. Node categories, topology, filters and 3D camera controls are unchanged.

## [1.25.2] - 2026-12-11

- Publish the previously local opt-in graph-folder support: display explicitly selected top-level topic folders and all Markdown descendants directly, with inherited exclusive category colors and no import copies.
- Add 18 original German IT learning notes covering SSH commands/keys/transfers, Bash, Git, networking, permissions, diagnostics, Docker, Python, backups, macOS automation and package updates. Each includes use cases, practical steps and primary-source references.
- Keep personal vault settings and content out of the repository; the public learning notes are optional and are never installed or executed on plugin startup.

## [1.25.1] – 2026-12-11

- Explicit opt-in top-level vault folders in the read-only Synapsenraum, including their Markdown descendants and real Wikilinks.
- Original paths determine exclusive inherited category colors; no imports, duplicate files or knowledge/AI publication.
- Folder chooser, bounded reads, visible omissions and refresh on note changes.

## [Unreleased]

## [1.25.0] - 2026-12-11

### Changed
- Home now uses the approved black point-network direction: uniformly small document points, very faint real relations, a same-color selection outline, compact header/search, narrow sidebar, eight function shortcuts and direct inbox/search/review navigation. Inline Codex stays below the graph.
- Parent categories follow the actual top-level vault folder of each eligible knowledge document. Every descendant inherits one parent color, independent of kind/tags/source content. Each parent receives a distinct color from the reference palette; additional folders receive distinct related shades instead of reusing RGB values.
- Persisted folder-color registry preserves existing colors when new folders appear. Category conflicts are visible, never silently repaired. No note moves, source rewrites, content-based category guessing or automatic inclusion of unreviewed/foreign notes.
- Seeded folder groups use the existing deterministic non-planar 3D force layout. Whole-model pan, rotation, zoom, filtering, camera state and accessibility fallbacks remain available. Counts represent real documents only, without decorative filler particles.

### Validation and limits
- Focused geometry/category tests cover inheritance, unique colors beyond seven parents, stable allocation, conflicting registries, safe paths, immutable sources, persistence and existing camera/selection behavior. Full CI results are checked before release installation.
- Local loopback transport tests and the isolated browser preview are blocked by this environment's network/file-URL restrictions. These are documented as validation limitations, not successful local checks. Native installation/layout/camera checks are separate.
- Current reviewed Workspace01 knowledge resides under the top-level KnowledgeFlow folder, so that corpus intentionally has one category color. Synthetic preview colors do not imply extra real categories.

## [1.24.0] - 2026-12-07

### Added
- Folder batch approval in the File inbox: select a detected folder, include nested files, choose up to 20 documents, inspect their full extracted texts and approve a reviewed selection together.
- Unchecked review selections and a separate collective confirmation. Accepted source nodes are available in the Synapsenraum, with an explicit navigation button. Existing sources are reused; links require their existing separate review.
- Grouped byte aliases, per-document extraction errors, a 3-million-character combined preview bound and visible omitted/error counts. First-capture provenance remains unchanged.
- Frozen session previews independent of the three-document single-review cache. Validate all selected staged originals before starting; each file uses the existing strict journal with recovery. Stop on first capture failure and report successful, failed and unstarted files separately. No all-or-nothing transaction claim.

### Validation
- Automated coverage for multi-document previews, selection, frozen data, aliases, duplicates, stale stages, interrupted capture/recovery, bounds, cancellation and replay rejection. Full test results and preview limitations: docs/VALIDATION.md.
- No automatic adoption, provider call, original modification or change to Vault1/TaskFlow.

## [1.23.0] - 2026-12-07

### Added
- Detect folders deposited inside `KnowledgeFlow/Wissen/DateiInbox`, including nested supported PDF/DOCX/TXT/Markdown files. Debounced vault events, startup and periodic checks stage stable files through the existing journal; originals remain untouched and no extraction/adoption runs automatically.
- Folder picker and recursive folder drop, including complete browser directory batches. Relative paths are retained in first-capture provenance; byte duplicates reuse existing staged originals.
- Detection counts, unsupported-file details, retryable errors, pause/resume and rescan controls. OneDrive reads wait for stable metadata, recheck changes and retry temporary failures on a later scan.
- Per-file, per-batch, tree-depth and scan bounds; native inbox real-path checks reject outside symlinks. Search/filter state survives staging rerenders.

### Validation
- 555 automated tests pass, including 16 new folder cases: recursive detection, stable reads, scope exclusions, duplicates, changed/deleted originals, temporary availability, pause/unload, batching, provenance, directory batches and symlink rejection.
- Synthetic in-memory folder fixture exercises the real watcher and existing capture approval gates. Native folder picker/drop and OneDrive behavior remain separately qualified.
- No automatic OCR, embedding, model request, graph publication, external directory watcher, original deletion or migration from Vault1/TaskFlow.

## [1.22.0] - 2026-12-04

### Added
- Inline Codex conversation directly above the centered Home input: explicit send, streaming replies, follow-up messages in the same owned session, stop and new chat. No Copilot sidebar activation.
- One-time tool approval/rejection with exact current snapshots, inline agent questions and gated plan approval/rejection. No automatic approval or persistent allow rules.
- Transcript continuity across view navigation, per-view listener cleanup, startup cancellation and sanitized failures without automatic prompt retries. Responses render as inert text; visible history is bounded without changing Copilot’s underlying session.

### Changed
- Replace the old draft-only sidebar handoff. Enter sends, Shift+Enter inserts a line break. Existing Copilot/Codex authentication, model and agent permissions remain in use.
- Agent actions and costs continue to follow Copilot/Codex; they do not use KnowledgeFlow’s separate API budget or knowledge journal.

### Validation
- 539 automated tests pass, including 18 current Codex bridge/chat cases. Obsolete draft-handoff code/tests were removed.
- Isolated simulated browser checks cover streamed reply, follow-up context, tool rejection, question answers and navigation continuity. No real model inference was used for repository validation.
- Workspace01 installation only; Vault1 and TaskFlow remain unchanged.

## [1.21.2] - 2026-12-04

### Changed
- Move the Codex input out of the left navigation and center it below the Synapsenraum canvas.
- Replace the large card with a narrow 560px composer, one-line input, compact open/clear icons and a quiet status line. Retain accessible labels, draft handoff and error feedback.
- Preserve the 3D view and navigation; narrow layouts place the composer after the graph.

## [1.21.1] - 2026-12-04

### Fixed
- Reveal the Codex sidebar explicitly on first draft handoff, including when the right sidebar was collapsed.
- Native Workspace01 validation confirmed KnowledgeFlow update, Copilot activation, existing adapter authentication readiness, 5.6 Luna/low selection and exact unsent draft handoff. The synthetic test draft was cleared without inference.
- 533 automated tests pass; the bridge test now asserts explicit sidebar reveal.

## [1.21.0] - 2026-12-04

### Added
- Compact Home input for the existing optional Copilot Codex backend. Explicit handoff creates a new current-vault Codex session and transfers exact text as an unsent draft; send it in the agent chat to begin.
- Desktop/current-vault and Copilot 4.x capability checks, explicit Codex selection, missing-setup status, bounded transient input and credential-safe errors.
- Duplicate-click guard and reuse of an already transferred draft after an opening failure. No credential reads, automatic note attachment, background model calls or new runtime dependency.

### Validation
- 533 automated tests pass, including 12 bridge cases for vault isolation, Codex-only selection, draft-only behavior, concurrent clicks, retries and errors.
- Isolated simulated Copilot browser preview verifies the Home input, exact draft handoff, disabled empty action and return/clear state. No real CLI/account/model request was run. Live native Copilot integration remains unverified.
- Existing Vault1 and TaskFlow remain unchanged. Copilot installation/configuration is separate from the KnowledgeFlow release.

## [1.20.0] - 2026-12-04

### Added
- Local DOCX import alongside PDF/TXT/Markdown: bounded ZIP/CRC checks, data-only WordprocessingML main-body text and tables, no external relationship fetching or extra runtime dependency.
- Explicit unchecked “Open in synapse space after capture” option. Captured sources are selected with hidden-source/search/neighborhood filters cleared; camera stays intact. Selected sources remain accessible across graph display caps.
- Ten real-browser DOCX checks and end-to-end DOCX/Markdown capture-to-graph verification, including an existing Markdown wikilink edge.
- File assistant for captured files and imported note/chat sources: local extractive summaries with exact source passages, page references and individually selectable related-note candidates.
- Unchecked selections, editable title, frozen complete preview and a separate explicit publication confirmation. Approval creates one knowledge page with real source/selected-note graph connections.
- Strict `file-assist` journaling, pinned source/target conflict checks, deterministic duplicate protection and recovery from frozen approved outputs without reranking.
- Persistent original-passage evidence controls on published summary notes, German/English output and bounded, disclosed local processing. Imported markup is escaped rather than activated.

### Validation
- 521 automated tests, including 27 file-assistant and eight additional import/graph cases covering read-only previews, stale inputs, exact evidence, scope, idempotency, interrupted writes, forged plans, chat branches and graph edges.
- Isolated browser preview checked unchecked defaults, passage/link selection, complete preview, evidence, approval and the resulting linked note, with light/dark inspection. Synthetic data only; no Obsidian or TaskFlow changes.
- No new runtime dependency, cloud request or embedding call. Extractive selection and lexical/concept links remain limited; native Obsidian/mobile validation is separate.

## [1.19.0] - 2026-11-27

### Added
- Durable local File inbox for PDF/TXT/MD originals, filename/status filtering, original download and explicit reviewed source capture.
- PDF.js text extraction and optional separately installed local Tesseract OCR, per-page method/text preview, language/mode controls and cancellation.
- Original byte hashing and extracted-source duplicate checks at preview/approval; provenance, date basis, page maps and acceptance receipts.
- Narrow journaled staging/acceptance, immutable originals/sources, restart/idempotency checks, quarantine and frozen recovery without rerunning OCR.

### Validation and scope
- 486 automated tests pass, including 30 new file cases. Fixed multi-file staging across view rerenders.
- Actual PDF.js/Tesseract LSTM WASM tests read a two-page text PDF and an image-only German scan; synthetic fixtures only. Native Obsidian/Tesseract and broad OCR accuracy remain unvalidated.
- Browser simulated PDF/OCR verifies preview/approval, status, cancellation and search gates in light/dark. Additional file-chooser automation timed out; picker/drop delivery is not certified.
- No automatic installation, model download, cloud request, watched external folder or pre-approval indexing. Original envelope/journal storage overhead and limits documented; OCR needs separate desktop Tesseract/language setup.
- KnowledgeFlow repository only. TaskFlow and existing Obsidian systems remain unchanged.

## [1.18.0] - 2026-11-27

### Added
- Opt-in local neural semantic search for free paraphrases using Ollama and embeddinggemma:300m, 768-dimensional normalized vectors and cosine ranking.
- Session-only connection, bounded in-memory cache, batched indexing, progress, cancellation, adjustable similarity cutoff and explicit disconnect/index discard.
- Fixed loopback transport without redirects/cloud fallback; model digest and corpus-version checks, strict vector validation, bounded responses and request deadlines.
- Preserved exact original quotations/source revisions and scope/active-chat-branch exclusions. Existing word/concept search and all reviewed link/journal workflows remain available.

### Validation and scope
- 456 tests pass, including 28 embedding-specific cases and native loopback failure tests. Browser workflow checked with clearly labeled simulated vectors.
- Real EmbeddingGemma weights tested via an isolated llama.cpp CPU bridge on eight synthetic German paraphrase questions: 7/8 top-1, 8/8 top-3. Small authored fixture, not an independent benchmark or native Ollama/Obsidian certification.
- Separate local Ollama/model setup required; desktop only. No automatic installation/download, persisted vectors, background inference or note changes. Semantic matching is not confidence or factual support.
- Repository-only KnowledgeFlow release. TaskFlow and all existing Obsidian systems remain unchanged.

## [1.17.0] - 2026-11-27

### Added
- Local DE/EN concept-expanded knowledge search alongside the existing word ranking, with a word-only mode and literal related-word explanations on exact-version excerpts.
- Shared concept matching for reviewed link suggestions and the inbox assistant. Multiple aliases in one group count once; approvals remain explicit and unchecked initially.
- Synthetic concept-search examples and twenty regression/integration tests, including active chat branches, stale targets, idempotency and interrupted recovery.

### Validation and scope
- 428 automated tests pass; browser acceptance verifies related/word-only search, evidence inspection, link preview/approval, stale results and light/dark presentation.
- Bounded symbolic vocabulary, not neural embeddings, unrestricted paraphrase understanding, factual agreement or a certainty score. No model downloads, provider requests, new runtime dependencies or persistent indexes.
- Existing version-1 journals retain frozen literal evidence validation without reranking; note bodies and target notes stay intact.
- Repository-only KnowledgeFlow release. TaskFlow and all existing Obsidian systems remain unchanged.

## [1.16.0] - 2026-11-27

### Added
- Rediscover view/command with six initial due published notes, explicit importance and elapsed-time ranking, project filtering and visible/hidden management views.
- Durable explicit review (30 days, important 14), seven-day snooze, reversible hide and importance controls. Opening a note/overview records no passive reading telemetry.
- Narrow journaled feedback, original history, idempotent retries, stale-record checks and explicit interrupted recovery; note bodies and knowledge dates stay unchanged.

### Validation and scope
- 408 automated tests pass, including ranking/read-only selection, metadata preservation, due dates/DST, restart persistence, hide/restore, duplicate clicks, stale records, scope filtering, malformed state, interruptions and forged-plan rejection.
- Local, on-demand resurfacing with normal scan refresh; no notification scheduler, provider request, mastery claim, task creation or installation.
- Repository-only release. TaskFlow and all existing Obsidian systems remain unchanged.

## [1.15.0] - 2026-11-27

### Added
- Live weekly knowledge review with separate new/updated published knowledge and current open-inbox/pending-approval backlogs.
- Local Monday–Sunday calendar selection, project filtering, manual/normal-scan refresh and direct verified original/inbox-assistant/draft-review actions.
- Global interrupted-change/unreadable-file alerts and access to change log/knowledge quality. Missing dates, ambiguous identities and processing limits remain visible.

### Validation and scope
- 395 automated tests pass, including week/year/DST ranges, date boundaries, backlog scope, no-write refresh, malformed/missing dates, project isolation, ownership, duplicates, stale actions, forged references and bounds.
- Read-only, on-demand view. No automatic acknowledgment, approval, scheduled reminder, generated summary, provider call or saved historical report.
- Repository-only release. TaskFlow and all existing Obsidian systems remain unchanged.

## [1.14.0] - 2026-11-27

### Added
- Read-only topic hubs derived from existing tags, areas and projects, plus view-local custom term exploration and a project filter.
- Automatic grouped published notes, explicit decisions, exact referenced source revisions and literal open questions/points, with membership explanations and verified direct original passages.
- Source deduplication, precise archived-source references, active chat-branch containment, ambiguous identity exclusion and stale-evidence rejection.
- Cached bounded topic indexing, local sidebar filtering, pagination, disclosed limits and normal-scan/manual refresh. A dedicated command opens the hub view.

### Validation and scope
- 383 automated tests pass, including read-only grouping, automatic membership changes, exact source/CRLF evidence, open/completed question rules, chat containment, duplicate exclusions, project scoping, cache invalidation, stale references and disclosed limits.
- No generated content, retagging, inferred graph edges, provider call, task creation, migration or installation. Custom queries remain view-local; durable hubs follow existing reviewed note properties.
- Repository-only release. TaskFlow and all existing Obsidian systems remain unchanged.

## [1.13.0] - 2026-11-27

### Added
- Inbox assistant for open personal notes with local title/type/topic suggestions, explanations and existing related-note candidates. All choices start unchecked.
- A separate complete before/after preview and explicit approval step. Analysis, selection, preview and cancellation do not persist proposals or edits.
- Optional exact section copies for structured longer notes; originals stay intact, children retain creation provenance and stable identities prevent repeat copies.
- Strict inbox-assist journal plans with original/target pins, retained before-state history, stale/conflicting approval rejection and explicit interrupted-write recovery.
- Assisted type/topics/connections carry into a separately reviewed knowledge draft; topic search includes stored tags.

### Validation and scope
- 360 automated tests pass, including read-only previews, selective changes, exact CRLF text and metadata preservation, Unicode tags, type rules, optional split coverage, idempotency, collisions, stale targets, interruptions, reviewed recovery and forged-plan rejection.
- Suggestions are local structural/word rules. No automatic AI request, publishing, task creation or installation. Repository-only release; TaskFlow and all existing Obsidian systems remain unchanged.

## [1.12.0] - 2026-11-26

### Added
- Local connection suggestions for open personal inbox notes and knowledge review drafts, with shared-term explanations, exact excerpts and unchecked individual selection before explicit approval.
- Deterministic bounded lexical ranking against owned, unambiguous published notes; exclude existing forward/reverse connections, sources, unreviewed content and tag/project-only matches.
- Narrow, journaled link approval with full-record target pins, stale-preview rejection, idempotent retries, before-version history and explicit interrupted-write recovery. Target notes and original bodies remain unchanged.
- Recovery validates approved literal snapshots independently of later ranking changes, keeping completed journals readable across matcher improvements.
- Visible approved connections on inbox/conversion/review previews, retained when an inbox note becomes a review draft and displayed as real graph edges after separate publication.

### Validation and scope
- 339 automated tests pass. Coverage includes read-only suggestions, matching/scope limits, exact evidence, selection isolation, concurrent edits, duplicate prevention, stale targets, interrupted approval/recovery and conversion-to-graph behavior.
- No automatic link creation, provider call, task creation or installation. Lexical candidates require human judgment; no semantic certainty is claimed.
- Repository-only release. TaskFlow and all existing Obsidian vaults/installations/settings remain unchanged.

## [1.11.0] - 2026-11-26

### Added
- Minimal quick capture from Home, the personal inbox and an assignable Obsidian command. Text is the only required field; title derives from the first line, with optional title/project and in-editor Cmd/Ctrl+Enter saving.
- Personal Markdown note inbox with open/processed/archived statuses, text/project filters, full text disclosure, editing/project assignment and reversible archive.
- Explicit conversion preview creates an immutable personal source, a source-pinned review draft and the processed original in one recoverable journal transaction. Publication and task approval stay separate.
- Stable capture IDs, deterministic conversion IDs/request hashes, conflict checks, preserved unknown metadata and exact original bodies. New capture buffers remain in memory on close until plugin unload; a discard action clears only unsaved text.

### Validation and scope
- 316 automated tests pass. Tests cover capture validation, exact text, scope isolation, project assignment, stale edits, archive/restore, idempotency, source reuse, interrupted writes, recovery and concurrent edit conflicts.
- Personal notes are excluded from published knowledge, graph, answers, AI source selection and task suggestions until explicitly processed and reviewed as appropriate.
- No automatic provider call, operating-system capture service, default hotkey override or installation. Repository-only release; TaskFlow and all existing Obsidian vaults/settings remain unchanged.

## [1.10.0] - 2026-11-26

### Changed
- Implemented the approved Synapsenraum home: full workspace model canvas, compact daily welcome and eight translucent navigation tiles, charcoal surfaces, fine real edges and stable pastel note-type colors.
- Replaced the stationary decorative galaxy core/stars with a native WebGL renderer for real x/y/z note coordinates. No new runtime dependency, remote script, decorative fake nodes or inferred graph edges.
- Added an explicit Pan mode, right/middle/Shift drag and Shift-arrow panning. Touch pinch combines translation and zoom; orbit is not constrained by the old pitch clamp.
- Preserved whole-model translation, zoom and orientation through selection, search/filter/neighborhood changes, redraw, resize and workspace navigation. Refit/recenter is performed only on first data display or an explicit Fit/Focus action.
- Kept graph placement stable across filters by caching the underlying graph layout; removed Cartesian clipping walls that produced artificial box-shaped sparse networks.
- Added graphics-context handling, software perspective fallback, accessible note selection, collision-limited labels and explicit release of WebGL resources when leaving the graph.

### Validation and scope
- 297 automated tests pass, including unbounded whole-model pan, unchanged camera across selection/filter/rerender/topology changes, inset fitting, combined pinch/pan, no-write fallback, context loss, real-vertex submission, resource disposal and organic layout bounds.
- Isolated browser acceptance verified WebGL mode, a 173-note/209-edge synthetic network, camera-preserving selection/filter/zoom and exact camera restoration after returning from Board. The normal task creation action remains on Board.
- Node colors represent explicit note kinds; shared color/project/tag never fabricates a link. Up to 500 base nodes and 240 visible nodes remain bounded with omitted counts.
- Camera state is view-local, retained across navigation in that view; plugin restart/new leaves initialize a fresh camera. Native Obsidian/mobile/GPU-driver acceptance remains a separately authorized task.
- Repository-only release. TaskFlow and all existing Obsidian vaults/installations/settings remain unchanged.

## [1.9.0] - 2026-11-24

### Added
- Optional, disabled-by-default OpenAI integration using one fixed official HTTPS endpoint and pinned GPT-4.1 mini model, with no SDK, tools, web crawling or automatic provider discovery.
- Central AI control under Knowledge & sources and Settings → AI & budget: source selection, summary/next-step/question jobs, complete request preview, per-job send approval, explicit queue start, pause and result review.
- Session-memory credentials only; no API keys in plugin settings, source notes, persisted queue, logs or exported payloads. Forget-key pauses further work.
- Persistent vault-bound, checksummed queue with optimistic updates, source hashes, approved request/configuration hashes, retained results, status and usage accounting. Jobs dispatch one at a time with durable reservations before network use.
- Per-job, local-day and local-month USD limits based on manually configured prices, a conservative input allowance and bounded output. Missing/invalid usage and uncertain failures retain full reservations; excess reported usage pauses subsequent jobs.
- Startup pause, interrupted-request classification, 60-second logical timeout, blocked native-flight overlap, explicit paid-retry preparation and no automatic retries.
- Separate result adoption into a deterministic, source-pinned knowledge draft through the existing change journal. Repeated adoption and interrupted recovery do not duplicate drafts; publishing/tasks retain separate approvals.

### Boundaries and validation
- 286 automated tests pass. Added tests cover approval gates, budget checks both before approval and dispatch, durable reservations, pause races, restarts, lost acknowledgements, exact source versions, concurrent starts/adoption, invalid queues, credential non-persistence, late results, timeout, output isolation and journal recovery.
- Isolated browser acceptance uses synthetic sources, an inert preview key and a simulated provider only. It verifies disabled setup, exact send preview, cancel/approval, accounted result, pause, explicit review-draft adoption and the Settings entry.
- No live paid API request or native Obsidian installation was exercised. Account access to the pinned model, native network/mobile behavior and real invoice reconciliation remain separate validation tasks.
- Budgets are local calculated gates, not guaranteed charges or account-wide limits. Manual prices, token estimation, tax/fees, other clients/devices and provider changes limit billing guarantees. `store:false` is not a promise of zero provider retention.
- Queue retains at most 100 jobs and 8 million characters without automatic pruning or budget reset. It stores selected request text and results in the user's owned vault folder; it is not encrypted storage or an authenticated audit log.
- Only KnowledgeFlow is released. TaskFlow and every existing Obsidian vault/plugin installation remain unchanged.

## [1.8.0] - 2026-11-24

### Added
- Bidirectional knowledge/work navigation: published notes show linked tasks and their project; projects list linked published notes; task cards expose knowledge links. Completed tasks remain visible as backlinks; trashed/superseded/skipped tasks are excluded.
- Read-only suggestions from unchecked checklist lines in selected or published owned knowledge. Individual review shows a pinned literal passage and editable task title, project, priority, due date and notes. No automatic task creation, date inference, assignments or provider calls.
- Create-only approval transactions with immutable plans, exact note/source dependency hashes, project snapshots, audited completion receipts and existing explicit recovery UI. Partial task outputs are withheld until recovery completes.
- Stable approval identity across repeated clicks, reloads, edits, archive and trash; same-title open tasks in the chosen project block accidental duplication. Existing notes and source snapshots remain unchanged.
- Task editor shows approval provenance and can verify the original passage against its recorded version.

### Boundaries and validation
- 252 automated tests pass, including stale notes/sources/projects, forged passages, concurrent approvals, response loss after writes/receipts, reviewed recovery, path collisions and untouched outside content. Isolated in-memory browser acceptance checks the actual review and relationship workflow.
- Suggestions are temporary review candidates, limited to 100 notes and 200 unique checklist candidates per window. Hiding is session-only; arbitrary prose/semantic action extraction and persistent rejection queues are not included.
- Approval identity normalizes a checklist title within its note path/ID; duplicate equal lines are one candidate. A renamed action or moved note may become a new candidate; title checks are conservative, not semantic deduplication. Permanent removal of both the task and its provenance can permit regeneration.
- Only suggestion creation joins the journal. Ordinary task/project/settings changes keep their existing behavior. No cross-device locking or filesystem atomicity claim.
- Repository-only release; no TaskFlow or Obsidian changes. Native Obsidian/mobile and real-vault acceptance remain separately scoped.

## [1.7.0] - 2026-11-24

### Added
- Read-only knowledge quality report under Knowledge & sources → Health, with manual checks, category filtering, candidate counts, bounded pagination and scope disclosures.
- Missing/ambiguous source and page references, Wiki/Markdown file targets, owned heading/block references and explicit unverified/external cases. Code, comments, generated links and escaped examples are excluded.
- Similar-passage candidates based on shared five-word sequences, with exact pinned excerpts from both records. Related note/source copies and explicit source revisions are labelled separately.
- Possible conflicts for narrow opposite-status and numeric templates with matching recognized project/area/heading/condition context. Both statements remain visible; no winner is chosen.
- Freshness checks for collection/catalog changes and file hashes before evidence inspection/opening. Outside link targets use filename metadata only, without reading unimported note content.

### Boundaries and validation
- Possible conflicts are review candidates, not semantic contradiction or truth judgments. Chats, arbitrary paraphrases and unsupported numeric/unit forms are not automatically classified as contradictory.
- 230 automated tests cover link parsing/resolution, protected outside content, exact evidence, similar copies, contradictory/same-context patterns, conservative exclusions, versions, stale reports and explicit bounds.
- Isolated browser verification confirms category filters, paired conflict/similarity excerpts, broken-link evidence and opening the correct owning note with synthetic in-memory data.
- No automatic repairs, merges, edits, external calls or persisted quality reports. Existing missing-source, same-title and ambiguous-claim checks remain available.
- Repository-only release: TaskFlow and Obsidian remain unchanged. Native Obsidian/mobile semantics and real-vault precision require a later explicitly authorized pilot.


## [1.6.0] - 2026-11-24

### Added
- Read-only Wissenssuche / Ask knowledge tab and command, using local lexical passage ranking across owned published notes and valid source snapshots. Scope to notes, sources or both.
- Up to six verbatim answer passages, exact full-record hashes and section offsets, inspectable citations and note/source links opening in a new tab after freshness checks.
- Separate recorded source references, original revision identity, personal-annotation labels, inference/ambiguity warnings, missing/ambiguous source references and newer/multiple source-version notices.
- Explicit no-result/partial-match handling, title-only discovery links separated from answer passages, bounded indexing, copied-passage deduplication, active-branch chat text retrieval and content-sensitive in-memory index reuse.

### Boundaries and validation
- 206 automated tests pass, including exact quotes/offsets, stale links, read-only operation, untrusted input, missing evidence, contradictory passages, source versions, chat branches, cache invalidation and explicit search limits.
- A fixed synthetic retrieval set returns the expected topic in the first three passages for 10 questions and abstains on two absent topics. This is not a real-vault quality benchmark.
- Answers are extracted text, not free-form AI synthesis. Source links establish provenance, not automatic claim support. No provider calls, query-history storage, publishing or automatic contradiction/truth verification.
- Isolated browser verification confirms excerpt rendering, separate title discovery, source links, exact passage inspection, note/source opening and explicit no-evidence results.
- Repository-only release: TaskFlow and Obsidian remain unchanged. Native Obsidian/mobile behavior and real-vault retrieval quality need a separately authorized pilot.


## [1.5.0] - 2026-11-24

### Added
- Central selected-source import from Knowledge & sources: explicitly chosen vault Markdown notes, UTF-8 Markdown/text files, ChatGPT/Claude conversation JSON and a documented KnowledgeFlow Chat v1 exchange format.
- Read-only preview with per-conversation selection, source origin/author, source date and its basis, separate import time, original-input SHA-256 and exact-content duplicate detection against existing sources and the current batch.
- Immutable new revisions for changed selected note paths or stable conversation IDs. New sources stay in the inbox and require the normal draft/review/publish workflow.
- Active-branch ChatGPT text previews, Claude text/block previews and retained canonical per-conversation JSON. Unknown formats, ambiguous/broken branches, unsupported non-text parts and missing dates are disclosed.
- Guarded file decoding, bounded previews/imports, stale-note detection, expiring private preview plans and recovery through the existing persistent journal.
- Synthetic chat example and selectable note examples in the isolated preview. No external provider calls, live chat recording, attachment fetching, original-file edits or automatic TaskFlow import.

### Validation
- 184 automated tests pass, covering selected-only reads, immutable originals, provenance/dates, exact duplicates, revisions, branch order, parser errors, UTF-8/BOM, stale/expired previews, concurrent confirmations and interrupted batch recovery.
- Isolated browser verification includes a real synthetic-file chooser, note/chat preview, duplicate disclosure, conversation deselection and exact selected-source import.
- Native Obsidian/mobile and real provider-export variants require a later explicitly authorized pilot. This release changes the KnowledgeFlow repository only.


## [1.4.0] - 2026-11-24

### Added
- Persistent knowledge write-ahead plans with exact before/after snapshots, SHA-256 checks, source dependencies, a vault/root identity and sealed completion receipts.
- Knowledge & sources → Change log, with readable version previews, pending/completed status, explicit preview-bound recovery and loading prior published text as a new draft.
- Read-only restart discovery. Pending/invalid journals block knowledge writes; partial records are excluded from the knowledge index and a home notice leads to recovery.
- Local per-Vault writer serialization, safe path/duplicate checks, create-only new files, exact expected-text checks inside Vault.process and final output/dependency verification.

### Changed
- Interrupted knowledge operations now retain files and persisted snapshots for reviewed continuation. They no longer attempt destructive rollback or remove newly created files. Matching outputs are skipped during recovery; divergent external changes are preserved and block continuation.
- This upgrade covers knowledge operations. Task, recurrence, project-setting and trash workflows are unchanged. Historical logs and page versions remain readable.

### Validation
- 163 automated tests, including 14 injected interruption points around publish writes, reload/recovery, repeat recovery, stale previews, conflicts, source dependencies, corrupt journals, receipts, path constraints and concurrent writes.
- Isolated in-memory browser verification of the log, snapshot review and interruption/recovery. No changes or installation in Obsidian or TaskFlow.
- Restart recovery depends on the files actually persisted by the Vault API. This is not filesystem-level atomicity, power-loss protection, cross-device locking or a full-vault backup.


## [1.3.0] - 2026-11-24

### Changed
- Implemented the approved cosmic homepage: quiet dark background, small translucent navigation tiles and daily welcome on the left, interactive 3D knowledge network on the right.
- Added a local rotating daily thought and time-aware greeting in German and English. The thought is editorial guidance, not an AI assessment of private notes; no network calls or new stored data.
- Added a decorative warm light core and subtle stars, reduced node sizes and showed sparse hub labels. Decorations never become notes, links or counts. Empty networks remain honestly empty.
- Moved search, note selection and graph filters into a compact expandable explorer. Existing orbit, zoom, keyboard controls, neighborhood navigation and note opening remain available.
- Added narrow-pane stacking and small-screen navigation. The homepage has a fixed dark presentation; other workspaces retain their existing preferences.

### Validation
- Automated checks and isolated in-memory preview; no Obsidian or TaskFlow installation changes. Native Obsidian/mobile interaction and production-scale performance remain separate validation tasks.


## [1.2.0] - 2026-11-24

### Changed
- Replaced the 2D homepage graph with a real-coordinate 3D scene: deterministic spatial force layout, perspective projection, depth sorting and sphere/ring drawing on Canvas 2D. No external rendering dependency or CDN.
- Homepage now uses an approximately 90/10 vertical split between the graph workspace and eight action tiles. Daily tasks, day statistics, favorites and additional-task sections are not rendered there. The underlying task/statistic functions remain accessible through navigation.
- Reduced default label density, highlighted actual neighbors and added title/body/tag/area text filtering, source visibility, unlinked-note visibility and connection-type filters.

### Added
- Local neighborhood exploration at depth 1–3 and return to the global network, inspired by Obsidian local graphs and Juggl workspace navigation.
- Pointer orbit, Shift/middle-drag pan, wheel/pinch zoom, click/tap selection, double-click/tap open, keyboard orbit/fit/open and accessible note selection.
- Bounded layout (240 visible scene nodes, 500 base graph nodes), omitted-count disclosure, cached coordinates, on-demand frames, high-DPI drawing and observer/frame cleanup.
- Research notes with source links and implementation boundaries. Replaced retired 2D layout tests with 3D math, filtering, picking, lifecycle and homepage-content checks.

### Validation
- 150 automated tests pass; isolated browser preview visually confirms graph-first layout and removal of day widgets. Renderer selection, neighborhood interaction, orbit and cleanup are also exercised by the in-memory DOM/Canvas host test.
- No installation or modification in Obsidian. Native Obsidian/mobile interaction and large-vault performance remain unverified. TaskFlow is unchanged.

## [1.1.0] - 2026-11-24

### Added
- Read-only knowledge network directly on My Day, above daily tasks and the eight existing function tiles.
- Size-by-degree nodes and thin neutral lines based on actual related-page links, exact source revisions and resolvable wikilinks. No links inferred from shared tags or projects.
- Node selection highlights neighbors, displays a note excerpt and allows opening its original Markdown note. Double-click opens a node; keyboard and native select provide alternative navigation.
- Search highlights matching nodes, source visibility toggle, zoom buttons, pan by dragging, automatic fit/reset and expandable graph panel.
- Graph shows only published KnowledgeFlow notes and optionally its source snapshots. Drafts, archives, tasks and other vault notes remain excluded.
- Deterministic bounded layout, cached coordinates and explicit 180-node display cap (most connected first). Hidden-note count is shown; graph does not load or rewrite arbitrary vault files.
- Synthetic graph fixtures in the isolated browser preview and tests for ownership, actual edges, source revisions, ambiguous links, code examples, node limits, layout and fitting.

### Validation
- Automated tests plus isolated browser preview. No installation in Obsidian, no source-data changes and no changes to TaskFlow.

## [1.0.0] - 2026-11-24

### Added
- Independent KnowledgeFlow Obsidian plugin and release pipeline; own plugin ID, view, CSS namespace, settings and KnowledgeFlow/ data root.
- Source capture with URL normalization, SHA-256 snapshots, exact text preservation, duplicate detection and version-pinned citations.
- Knowledge, sources, review, health and archive views; full-text search with excerpts, project and area filters.
- Knowledge-page, meeting, solved-case and decision drafts with source selection, provenance and related pages.
- Separate before/after review and explicit publish; imported AI proposals never auto-publish or create tasks.
- Local AI work-request preparation from selected sources, with visible context-size omissions, plus validated JSON proposal import. No provider, network calls or embedded AI chat.
- Personal annotations, prior-version snapshots and loading prior text as a new review draft.
- Source-change, missing-source, missing-related-page, ambiguous-claim and duplicate-title checks. These checks do not establish truth.
- Generated Obsidian wikilinks to sources and related pages, project knowledge access, and knowledge links on tasks.
- Serialized knowledge writes, stale-edit protection, conditional error rollback and per-operation Markdown audit records.
- Isolated browser preview with synthetic in-memory data, knowledge tests, reusable templates and assistant rules.

### Based on TaskFlow 0.17.3
- My Day with interactive tasks, day statistics and eight function tiles; separate knowledge entry.
- Kanban, projects, calendar/time blocks, recurring tasks and series editing, filters, subtasks and notes.
- Task archive and trash, automatic archive on completion, detailed appearance/settings and German/English interface.
- TaskFlow's MIT notice and attribution retained. Original repository and all existing Obsidian installations are unchanged.

### Scope and validation
- No automatic migration, Web Clipper installation, external calendar sync, OS reminders, semantic search or background AI.
- No deployment into any Obsidian vault. Initial validation uses automated tests and a browser host simulation; native Obsidian/mobile validation remains outstanding.
