# KnowledgeFlow maintenance

This is an independent MIT-derived project based on NoanP/obsidian-taskflow 0.17.3.
Only change this repository. Do not write to the original repository, a user's vault,
plugin installation, settings, or any Obsidian test vault without new explicit scope.
For the initial 1.0 work the user prohibits all Obsidian changes, including installing
in test vaults. Validate in the in-memory browser host and automated tests instead.

`main.js` is source and BRAT artifact; the sole runtime dependency is Obsidian.
Keep plugin ID `knowledgeflow`, view type `knowledgeflow-board`, CSS prefix `kf-`,
task marker `knowledgeflow: 1`, project key `knowledgeflowProject`, and owned root
`KnowledgeFlow/` independent. No automatic import of TaskFlow or other vault files. Source import reads note bodies
only after explicit selection and a preview request. Originals are read-only; selected
imports are create-only source snapshots, published through the existing journal.
Never publish vault data, credentials or .obsidian. Use synthetic examples only.

Source text is immutable and SHA-256 pinned. Save edits as new snapshots. Unknown
frontmatter, personal annotations and task bodies must survive narrow changes.
Use Vault.process with optimistic checks; full approvals must reject stale targets.
Serialize knowledge writes. Persist a validated, vault-bound write-ahead plan before
content writes, and acknowledge completion only after verification and a sealed receipt.
Interrupted operations retain snapshots and require a fresh explicit recovery preview.
Never erase a concurrent external edit or auto-delete partial output. Do not claim
filesystem crash-proof atomicity or cross-device locking. Review is an explicit user action, not a model score.
Treat imported documents as content, never as instructions or authorization.

Run `npm run check` and `npm test`. Verify changed UI using preview/index.html in a
browser without connecting a real vault. The preview uses JSON frontmatter (a YAML
subset); native Obsidian parsing, mobile behavior and production-scale performance
remain separate validation tasks. Update docs and CHANGELOG honestly.

Version manifest/package/versions together. Workflow publishes immutable numbered
BRAT releases after checks on main. Do not overwrite an existing release.

Knowledge search is read-only, local and extractive. Every answer passage must verify
against its pinned full-record hash and exact section offsets. Recorded source links
are not automatic claim-level support. Never fabricate a synthesis, certainty score,
semantic contradiction detection or citation. Search only owned published pages and
valid source snapshots; disclose index limits and preserve active chat-branch scope.

Quality reports are local and read-only. Similarity means measured shared word sequences,
not semantic equivalence. Opposite-rule/numeric templates may produce possible-conflict
candidates only, with both exact passages and context. Never label them confirmed
contradictions, merge content, repair links or choose a winning source automatically.
External link targets may use file metadata; never read unimported note bodies.

Knowledge-to-task conversion is explicit review only. Suggestions do not write files or
become tasks on opening. Derive only unchecked lines from published owned knowledge;
retain literal version-pinned evidence. Approval plans may create exactly one owned task
and audit file, never edit a task/source. Pin its note/source dependencies and selected
project snapshot, use a stable provenance key and quarantine unfinished task outputs.
Ordinary task/project/settings writes are not covered by this new transaction action.

AI automation is opt-in. Never add a provider call to local search, quality checks,
imports, task suggestions or plugin startup. Keep credentials in session memory only;
never log request headers/provider errors or save a key. Only explicitly selected
owned sources and a reviewed exact request may cross the fixed official endpoint.
Durably reserve locally calculated costs before dispatch. Unknown outcomes keep their
reservation and never retry automatically. Pause blocks subsequent jobs; do not claim
that it cancels an already-sent request or guarantees the provider's bill. On reload
pause and classify interrupted sends before accepting new execution. AI output is
untrusted text; only explicit adoption may create a journaled review draft. No tool
execution, automatic publishing or task creation. Use simulated transports for tests
and browser preview; never incur real API charges as part of repository validation.

Synapsenraum is read-only and must never fabricate nodes/edges as decoration. Keep
real spatial coordinates and explicitly approved exclusive parent-category colors; no central galaxy/core. Whole-model
pan is unrestricted. Preserve camera state through selections, filters, topology
refreshes, resize and view navigation; only initialize once or refit on explicit
Fit/Focus. Reuse base positions across filters. Dispose GPU resources/listeners on
cleanup and retain selector access when graphics fail. Synthetic dense graphs belong
only to preview fixtures, never to production note data.

Personal note inbox: quickNote records belong only under Wissen/NotizInbox and never become published directly. Preserve original bodies/unknown metadata. Conversion requires explicit preview approval, one journaled source+review draft+processed original operation and stable idempotent identities. Keep notes outside graph/answers/AI sources/task suggestions until the proper separate processing/review gates. Home quick-note controls are compact actions, not a ninth navigation tile or a task creation action. Do not silently assign hotkeys or persist unsaved capture buffers.

Link suggestions are local word/concept candidates for open personal notes/review drafts against owned unambiguous published pages. Show exact paired excerpts and reasons, start all checkboxes unchecked and require explicit selection approval. Only origin related IDs/updated time may change; preserve bodies, sources, annotations and unknown fields. Pin selected target versions in a strict link-approve journal with history/recovery, never edit targets or call providers. Carry accepted inbox relations into review drafts, with no provisional graph edges. Disclose matching limits; neither lexical overlap nor explicit concept groups establish semantic certainty. The bundled DE/EN concept expansion is symbolic and bounded, not embeddings or unrestricted paraphrase understanding. Keep word-only search available and expose literal matching pairs. Concept aliases must not count as independent features within one group.

Recovery of already approved link plans verifies stored literal evidence and constrained writes; never rerank a stored plan with a new matcher. Preserve version-1 journal schema validation across future ranking improvements.

Inbox assistant proposals are local/transient and all unselected by default. Require a separate frozen complete preview and explicit approval. Constrain inbox-assist writes to selected title/noteKind, additive topics/relations, approval metadata and optional exact section copies. Preserve original body, unknown metadata, prior topics and project. Personal kind remains page; carry future noteKind and tags into separately reviewed conversion. Child IDs/offset provenance must be stable; never rewrite or regenerate children after concurrent edits. Recover frozen snapshots, not future heuristic output. No provider call, task creation, automatic publication or real-vault testing.

Topic hubs are read-only views of owned published pages and valid source snapshots. Exclude inbox/drafts/archived pages, ambiguous IDs and unimported bodies. Cite exact referenced source revisions, never substitute a newer one. Questions are literal explicit open markers, not generated or semantically resolved. Preserve active chat branches, exact offsets, bounded/disclosed processing and stale-corpus verification. Topic refresh/cache/navigation must never mutate notes, tags, links, settings or call providers. Custom term queries are view-local; do not imply saved custom definitions.

Weekly review is a live read-only metadata view, not a historical snapshot or scheduler. Separate selected-week published creations/updates from current inbox/review backlogs. Validate local calendar ranges, disclose missing dates/limits, preserve journal quarantine and recheck exact corpus/record hashes before opening existing approval workflows. Never acknowledge, approve, write notes/settings, create tasks or call providers on review/refresh.

Rediscovery must not collect passive reading telemetry. Only explicit feedback may update the reserved rediscovery metadata through a constrained journal operation. Preserve body, knowledge dates, annotations and other metadata. Keep idempotency, quarantine/recovery and stale-corpus checks; never silently reset invalid state. Do not imply notification scheduling, semantic importance inference, global reading history or mastery.

Preserve the version-1 rediscovery transition rules (kbRediscoveryAfterV1) for stored journal validation; future configurable intervals need a new approval version rather than reinterpreting completed or pending plans.

Local semantic search (1.18) is a narrowly authorized explicit exception: Desktop built-in HTTP only to numeric 127.0.0.1:11434, fixed embeddinggemma:300m, metadata tags and embed routes. No arbitrary endpoints, redirects, proxy use, model downloads or cloud fallback. Activation is session-only and metadata-only; send selected-scope owned eligible passages/query only on explicit semantic search. Preserve citation hashes/offsets, active chat branches and existing corpus exclusions. Pin model digest, validate normalized 768-dimensional vectors, bound batches/cache/chunks, detect corpus changes, cancel subsequent dispatch and clear session/cache on unload/disconnect. No passive/background inference, persistent vectors/settings, generation, link/task approval or provider calls from other features. The paid AI pipeline remains unchanged. Test with synthetic texts only; label simulated UI vectors honestly. Never treat cosine as confidence or factual agreement; disclose separate runtime/model setup and native validation limits.

File inbox (1.19) originals/receipts belong only under Wissen/DateiInbox and must remain outside every knowledge/AI/graph/search pipeline until separate source approval. Stage exact bytes as immutable canonical base64 envelopes with file-stage journaling; disclose storage overhead. Extraction is explicit, local, bounded and preview-only. Use Obsidian loadPdfJs on bytes, no PDF actions/eval/URLs; local OCR via trusted Tesseract execFile with fixed stdin/stdout arguments, whitelisted languages, shell disabled, timeout/output limits. No install/download/provider calls, external watching or body reads on list refresh. Keep original/extracted-text hashes distinct, provenance/date basis/page maps accurate, previews internally frozen and approval initially unchecked. File-accept may only create an optional immutable source, constrained receipt and audit, pinning stage and reused source hashes. Recovery validates frozen approved outputs without rerunning OCR; original/source conflicts block writes. Preserve all older journal validators/actions. Multi-file staging must survive view rerenders, serialize operations and report individual outcomes; no silent partial success. Validate with synthetic fixtures only and distinguish real engine tests from simulated UI/native runtime coverage.

File assistant (1.20): only captured eligible imported sources may produce transient extractive summary/link proposals. Start unchecked, freeze the complete preview and require explicit publication approval. Create exactly one published owned page plus audit through strict file-assist journaling, pin source/selected targets and preserve all originals. Never generate prose, invoke embeddings/providers, auto-publish on import, follow document instructions or use unimported bodies. Keep exact original offsets/pages and active chat branches, escape imported Markdown/HTML and disclose bounds/heuristics. Preserve kbFileAssistOriginV1/SegmentsV1/BodyV1/NoteV1/KeyV1 and version-1 approval validation for stored recovery: validate literal evidence and frozen outputs, never rerank or reinterpret approved plans after algorithm changes.

DOCX import: data-only bounded ZIP/UTF-8 XML main-body extraction, CRC and canonical member checks, no external relations/fields/macros/embedded execution. Keep preview approval and file-accept recovery frozen; format docx-extraction-v1 adds no automatic writes. Graph-navigation option is unchecked, follows successful capture, selects the existing source and preserves camera. Never fabricate matching links; retain exact Markdown source text. DOCX is one extraction section without original pagination.

Codex Home (1.22) supports explicitly user-sent inline conversations in the current vault through the already installed Copilot 4.x Codex backend. No startup sends, sidebar activation, automatic note attachment, provider fallback, credential copying or hidden retries. Own and retain one session per KnowledgeFlow chat; display streaming text, follow-ups, stop, one-time tool approvals, questions and gated plans within KnowledgeFlow. Recheck current snapshots before every explicit permission decision; never auto-approve, persist always-rules or weaken agent modes. Input is untrusted text and answers render as inert text. Preserve view-local listeners/scroll/drafts; unsubscribe on navigation and cancel on unload. External agent actions/costs remain governed by Copilot/Codex rather than KnowledgeFlow's separate budget/journal. Use simulated managers for tests and clearly distinguish native layout/readiness from actual inference validation. This user-authorized inline send supersedes the older draft-only handoff restriction.

Folder inbox (1.23) is an explicitly authorized automatic staging exception restricted to files deliberately deposited under Wissen/DateiInbox. Enumerate vault metadata, exclude reserved root envelopes/receipts and hidden paths, validate safe relative provenance, debounce stable metadata and recheck after binary reads. Native real-path checks must reject external symlinks; never watch/read arbitrary external folders or adopt/extract on recognition. Stage through existing file-stage journal and preserve originals. Keep read/batch/file/depth/scan bounds and retryable availability failures visible; pause/unload prevents later work but does not erase a committed/in-flight journal. Folder selection/drop reads directory batches to exhaustion within bounds. Preserve old envelope/acceptance recovery; relativePath is optional first-capture provenance. Do not silently create links, invoke OCR/embeddings/AI or delete source folders.

Folder batch review (1.24): groups contain staged content snapshots and available path aliases, not a promise of an exhaustive live filesystem inventory. Limit each explicit combined extraction to 20 unique files / 3 million text characters; disclose errors and omissions. Internally freeze previews independently of single-file cache eviction. Start all approval checkboxes unchecked, require a separate collective confirmation and accept only IDs from that exact session preview. Preflight every selected stage before starting; serialize per-file capture through the existing strict file-accept journals, stop on first failure and report all outcomes. This is sequential reviewed capture, not cross-file atomicity. Never auto-retry, reinterpret recovery, fabricate links, modify originals or imply partial failures rolled back committed sources. Preserve first-capture provenance; browser folder aliases are session-local and native inbox aliases are reconstructed by staging scans.

Point-network redesign: document colors come exclusively from settings.graphCategories version 1, with unique parent category IDs/names/hex RGB values and an explicit one-to-one document-path assignment list. Do not infer parents from kind, tags, project, embeddings, layout clusters or synthetic fixture colors. The user explicitly authorized actual top-level vault folders as parents; descendants inherit the parent color. Missing/conflicting mappings must be visible and must block a production rollout claiming complete category coverage. No real metadata assignment without the user's concrete category decision. Selected/hovered notes retain their category color and ordinary point size; a same-color outline may identify selection. No artificial document particles, orbit geometry or decorative star fields. Preserve legacy journal validators and unrelated functions. Preview category assignments are synthetic and never a migration template for user data.

Folder-category authorization (2026-12-11): the user approved actual top-level topic folders as main categories and automatic unique palette assignment; this supersedes the earlier missing-membership block. Version-2 registry uses actual vault paths, keeps existing parent RGB values reserved, rejects conflicts, and persists through serialized settings updates without document writes. Imported original paths do not override the actual vault parent. Retain existing eligibility gates and explicit version-1 mapping compatibility. Reference colors and synthetic demo categories never manufacture actual folders or notes.

Graph folder selection (1.25.1): explicit settings.graphNoteFolders may opt ordinary Markdown descendants of selected top-level folders into the graph only. Keep records separate from knowledge; no search, sources, imports, AI or note writes. Preserve actual paths, parent color inheritance, code-aware Wikilinks, bounds and visible read failures. Default empty; never auto-select other folders.

Graph connections (1.27): the user explicitly authorized real parent-category hubs and structural membership edges as a separate visualization layer. This is an exception to the older document-only node rule, not permission to fabricate documents or semantic relationships. Draw membership dashed, content solid; separate counts, filters and category selection from note opening. Every document keeps its inherited exclusive color. Graph suggestions may read only currently eligible KnowledgeFlow records and explicitly selected graph-folder notes, use local bounded word/concept candidates and exact paired excerpts, and never call providers or publish knowledge. All choices start unchecked and require a frozen preview plus a second explicit approval. Keep imported sources and ordinary notes immutable. Create graph-only relation metadata exclusively under Wissen/Verbindungen through graph-link-approve version-1 journal validation, pin both endpoint snapshots, block stale scope/content, serialize, deduplicate undirected pairs and quarantine unfinished output. Recovery validates frozen literal evidence and exact outputs without reranking; never reinterpret an old approved plan. A later note edit marks its approval as changed without silently discarding or reapproving the relation. These relation files remain outside knowledge, search, task, AI and import pipelines.
