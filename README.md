# KnowledgeFlow 1.25

A local Markdown workspace connecting sources, reviewed knowledge and everyday work in Obsidian. An independent project derived from [TaskFlow 0.17.3](https://github.com/NoanP/obsidian-taskflow/tree/468af48c96bb9a4c87a5443c426d49937b1998d4).

**This repository does not update TaskFlow or install anything in Obsidian.** The plugin uses a distinct identity and an independent `KnowledgeFlow/` folder. There is no automatic migration or reading of TaskFlow tasks/settings. Keep using the existing installation unchanged until you explicitly choose a separate test.

## New in 1.25: parent-folder point network

Home shows small colored document points on black with restrained real links, compact navigation and the existing inline Codex chat. Drag to rotate, Shift/right-drag or Pan mode to move the entire model, and wheel/buttons to zoom. No artificial rings, stars or filler notes.

Each eligible document inherits the color of its **actual top-level vault folder**. Subfolders never get independent colors; document type, tags and imported provenance do not override the parent. The folder-color registry persists colors across additions and never reuses the same RGB for different parents. More than seven parents receive distinct related shades. Current graph eligibility and import approval remain unchanged: not every file in the vault is silently imported. Small real collections are sparse and may have only one category. [Rules and validation](docs/SYNAPSENRAUM.md).

## New in 1.24: folder batch approval

In **Wissen & Quellen → Datei-Inbox → Ordner-Sammelfreigabe**, select a detected folder and choose **Ordner gemeinsam prüfen**. Select up to 20 pending files (nested folders included), prepare their combined text preview, choose the reviewed documents and explicitly confirm capture once. Each accepted source becomes a real node in the Synapsenraum. Duplicates reuse existing sources; no links are invented. Failed extraction stays visible and excluded. Interrupted capture stops the remaining files and reports individual results; already committed sources remain, with existing journal recovery for interrupted files. [Workflow and limits](docs/FOLDER-INBOX.md).

## New in 1.23: folders in the File inbox

Place a folder inside **`KnowledgeFlow/Wissen/DateiInbox`** in your vault. KnowledgeFlow detects supported PDF/DOCX/TXT/Markdown files recursively, waits briefly for stable file metadata and stages them for review. The File inbox also offers **Ordner auswählen / Choose folder** and recursive folder drag-and-drop. Relative paths, duplicate counts, unsupported files and errors remain visible. Pause/resume or rescan from the inbox.

Original folders/files stay intact. Recognition stages local immutable originals only; extraction, knowledge capture and graph inclusion still require the existing preview/approval. Watching is restricted to this inbox subtree, not other vault/external folders. [Workflow, sync behavior and limits](docs/FOLDER-INBOX.md).

## New in 1.22: inline Codex conversation

Chat with Codex directly in KnowledgeFlow, above the centered Home input. **Enter** sends and **Shift+Enter** adds a line. Replies stream into the conversation; follow-up questions reuse the same KnowledgeFlow-owned session without opening Copilot’s sidebar. Stop a reply or start a new chat. Tool permissions, agent questions and gated plans can be reviewed and answered inline.

This explicitly requested conversation uses the already configured optional Copilot/Codex backend and account. It sends only after your action, never on Home load, and does not automatically attach notes. Existing agent permissions/costs apply; KnowledgeFlow’s separate API budgets and knowledge journal do not cover this external agent’s actions. No automatic approvals, credential copying or provider fallback. [Workflow, session limits and validation](docs/CODEX-HOME.md).

## New in 1.21: Codex entry on Home

The compact **Codex** input on Home opens your exact request as an **unsent draft** in a new Copilot Codex chat for the current vault. Send it there to start the agent; replies, permissions and cancellation stay in Copilot. This reuses an installed Copilot 4.x Codex backend and its local adapter/account/model settings. It does not reuse another vault’s chat or automatically attach notes. Missing/incompatible setup is shown clearly and disables handoff. No credentials, context files or account identifiers are embedded in KnowledgeFlow.

Copilot is an optional separately installed desktop plugin. The bridge targets capability-checked internal Copilot 4.x interfaces verified against 4.0.20, not a guaranteed stable public API. Native connection readiness and draft transfer were verified in Workspace01; model execution remains separate. No automatic installation, provider call or inference happens from loading Home. [Setup, draft workflow and limits](docs/CODEX-HOME.md).

## New in 1.20: DOCX import, direct graph access and reviewed file assistance

**Wissen & Quellen → Datei-Inbox** accepts PDF, DOCX, TXT and Markdown (`.md`). DOCX import reads main-body paragraphs and tables locally as text; formatting, images and original pagination are not retained. Before capture, inspect the text and check approval. Choose **Nach der Aufnahme im Synapsenraum öffnen / Open in synapse space after capture** to immediately select the captured source in the 3D network. Existing unambiguous wikilinks form real connections; other links remain reviewable suggestions. [Supported formats and limits](docs/FILE-INBOX.md).

Choose **Datei-Assistent / File assistant** on a captured file or imported source. The assistant proposes a local extractive summary: ranked, unchanged original passages with direct evidence links, plus related-note candidates based on shared words and German/English concept groups. Nothing is preselected. Choose passages and optional connections, inspect the complete frozen preview and explicitly approve **Als Wissensnotiz veröffentlichen / Publish as knowledge note**.

Approval creates one published knowledge note linked to the pinned source and chosen notes, with journaled conflict checks and recovery. Original files, captured sources and existing notes remain unchanged. No cloud, generative model, embedding call or extra setup is involved. This is a selection of original text, not a freely written AI abstract; matching does not establish factual agreement. [Workflow, privacy, limits and recovery](docs/FILE-ASSISTANT.md).

## New in 1.19: reviewed file inbox with PDFs and local OCR

Open **Wissen & Quellen → Datei-Inbox** or the **Datei-Inbox öffnen** command. Drop PDF/TXT/MD files or choose them with the file picker. Originals are durably staged locally and remain outside knowledge/search until you explicitly create a preview, inspect the extracted pages, check **Erkannten Text geprüft** and choose **Geprüften Text aufnehmen**. Byte-identical originals and identical extracted source texts are checked separately. Accepted files remain available with their original download and source link.

PDF text uses Obsidian's bundled PDF.js. Scanned pages can use separately installed local **Tesseract** and language data; no automatic installation, cloud service or inference request is introduced. Automatic/text-only/force-OCR modes, German/English choices, cancellation, provenance, page mapping and journal recovery are included. [Workflow, OCR setup, storage overhead and limits](docs/FILE-INBOX.md).

## New in 1.18: local neural semantic search

**Wissenssuche → Semantisch · lokale Embeddings** retrieves free paraphrases using real 768-dimensional EmbeddingGemma vectors and cosine ranking. Open **Lokale Embeddings · Einrichtung & Datenschutz**, explicitly connect the separately running local model, and search. KnowledgeFlow only connects to `127.0.0.1:11434` and the locally installed `embeddinggemma:300m`; it never downloads a model, uses a cloud fallback or changes a note while searching. This desktop feature needs a separate Ollama setup, not included in the BRAT files. [Setup, privacy, limits and real-model validation](docs/LOCAL-EMBEDDINGS.md).

Activation and the bounded vector cache last only for the plugin session. Progress, cancellation, an adjustable cosine cutoff and **Trennen & Index verwerfen** remain under your control. Semantic results retain exact original excerpts, full-version verification, source references and warnings. Similarity is not factual support or confidence. Existing word/concept search, link approvals and all journals remain available and unchanged.

## New in 1.17: related wording in search and link suggestions

**Wissenssuche → Wörter + verwandte Begriffe** combines existing word ranking with a bundled German/English concept vocabulary: “Datensicherung” can find “Backup”, “Fehlersuche” can find “Troubleshooting”. Each expanded hit shows the actual query/quoted words. **Nur Worttreffer / Word matches only** retains the original word search. Scope, exact source versions and citation verification apply in both modes.

Link suggestions and the inbox assistant use the same concept groups, with at least two distinct matching signals and an explicit unchecked preview. Accepted links keep the existing journal/history/recovery guarantees. This is bounded symbolic concept matching, **not neural embeddings, unrestricted paraphrase understanding or a factual agreement score**. Unknown concepts need word overlap; no model downloads, providers, extra dependencies or automatic note changes. [Matching, limits and examples](docs/CONCEPT-SEARCH.md).

## New in 1.16: rediscover knowledge

Open **Wissen & Quellen → Wiederentdecken / Knowledge & sources → Rediscover**, or the Rediscover knowledge command. Six due published notes appear initially, ranked by elapsed time since explicit review (otherwise creation), with a 14-day importance boost. Each explains its selection. All visible notes and Hidden notes provide management views, with a project filter and pagination.

Opening the overview or a note does not record reading. Explicitly choose **Gelesen / Reviewed** to confirm it and schedule its next appearance in 30 days, or 14 days when important. Snooze for seven days, mark/unmark importance, hide indefinitely, or restore a hidden note. Feedback is journaled and retained locally across restarts. Note body, publication/update dates, tags, links and annotations stay intact. [Intervals, limits, recovery and scope](docs/REDISCOVERY.md).

## New in 1.15: weekly knowledge review

Open **Wissen & Quellen → Wissensdurchsicht / Knowledge & sources → Weekly review**, or the dedicated command. Pick a week and optional project to see newly created and updated published knowledge, your current open note inbox and pending review drafts. The view links to original notes, the inbox assistant, draft approval and knowledge quality checks. Interrupted changes and unreadable files are surfaced separately.

This is a live read-only overview, not a saved historical report or scheduled reminder. Dates use the device's local calendar, Monday through Sunday. Inbox/approval backlog is always current, even when an earlier week is selected. No item is automatically changed, acknowledged, published or sent to AI. [Workflow and limits](docs/WEEKLY-REVIEW.md).

## New in 1.14: automatic topic hubs

Open **Wissen & Quellen → Themenzentralen / Knowledge & sources → Topic hubs**, or the command **Themenzentralen öffnen / Open topic hubs**. Existing tags, areas and project assignments form automatic hubs. Each gathers matching published notes, explicit decisions, exact referenced sources and literally marked open questions/points, with reasons and verified original passages.

Explore an additional free-text topic or restrict the view to a project. Changes to the owned knowledge collection refresh the hubs through the normal scan; **Themen neu laden / Reload topics** checks immediately. Views are read-only: no retagging, new connections, generated summaries, provider requests or source edits. Custom term queries apply in the current view; durable hubs follow existing note properties. [Grouping, question rules, limits and scope](docs/TOPIC-HUBS.md).

## New in 1.13: inbox assistant with full change review

Choose **Inbox-Assistent / Inbox assistant** on an open personal inbox note. The local assistant suggests a title, note type, topics and related published notes with explanations. Everything starts unchecked. You can edit the proposed title/type, select useful topics/connections and optionally create additional notes from explicit Markdown sections. **Änderungsvorschau öffnen / Open change preview** shows the complete proposed changes without saving anything; only **Geprüfte Änderungen freigeben / Approve reviewed changes** commits them.

The original text, existing topics, project, annotations and unknown metadata remain intact. Optional section notes are exact slices of the original, with source offsets and stable identities, and never replace it. Type/topics/connections carry through to a separately reviewed knowledge draft. All changes use pinned, recoverable journal operations, with no automatic AI call, publication or task creation. [Workflow, rules, limits and recovery](docs/INBOX-ASSISTANT.md).

## New in 1.12: reviewed connection suggestions

Choose **Verknüpfungen vorschlagen / Suggest links** on an open inbox note or a review draft. Matching runs locally against published KnowledgeFlow notes. Each candidate shows shared terms and exact excerpts from both notes. Nothing is preselected; closing the preview changes nothing. Select only useful connections, then **Auswahl freigeben / Approve selection**.

Approval adds only those related-page references to the new note, preserving its text and other metadata. Target notes stay unchanged. Inbox links carry through to the knowledge draft; the network displays them after the note is separately published. Changed notes invalidate the preview; history, pinned dependencies and explicit recovery protect interrupted approvals. This is lexical matching, not a claim of semantic understanding. [Workflow, matching limits and recovery](docs/LINK-SUGGESTIONS.md).

## New in 1.11: quick capture and personal note inbox

Choose **Schnellnotiz / Quick note** on Home, **+ Schnellnotiz** in **Wissen & Quellen → Notiz-Inbox**, or the command **Schnellnotiz erfassen / Capture quick note**. Only the thought itself is required; title and project are optional. Save with **⌘/Ctrl + Enter** in the text field. Assign an Obsidian hotkey to the command yourself; this release does not replace an existing binding.

Saved notes live in `KnowledgeFlow/Wissen/NotizInbox/`. Search, filter by status/project, edit, assign a project, archive or restore. A quick note does not create a task, publish knowledge, enter the network or send anything to AI. **Wissensentwurf vorbereiten / Prepare knowledge draft** previews the exact text and, after your explicit click, saves an immutable personal source and a review draft together. Publication remains a separate approval.

Closing a new capture keeps its unsaved text only in memory until the plugin unloads; **Ungespeicherten Text verwerfen / Discard unsaved text** clears that buffer. Closing an edit cancels its unsaved changes. Saved originals, timestamps and project references remain in the inbox after processing. [Workflow, storage and recovery](docs/NOTE-INBOX.md).

## New in 1.10: Synapsenraum

The approved Synapsenraum replaces the fixed galaxy core with a freely movable 3D note network: charcoal background, pastel note-type colors, fine real connections, compact left-hand welcome and eight translucent navigation tiles. There are no decorative stars, fake nodes or fixed center object.

Use **Verschieben / Pan**, Shift/right/middle drag, or Shift + arrow keys to move the entire model. Drag in **Drehen / Rotate** mode rotates it; wheel, pinch and +/− zoom. Selecting a note, searching, changing filters, entering a neighborhood and returning from another workspace preserve your camera. Only **Zentrieren / Fit view** or **Hier fokussieren / Focus here** explicitly realigns it.

A native WebGL renderer uses real x/y/z positions without a runtime library or remote code. A software perspective fallback and accessible selector remain available when graphics support is limited. [Interaction, color meanings and limitations](docs/SYNAPSENRAUM.md).

## Controlled AI automation (1.9)

Open **Wissen & Quellen → KI-Automatisierung**, or **Settings → KI & Budget**. The optional OpenAI connection is disabled by default. Set current input/output prices and per-job/daily/monthly USD limits, then provide an API key for this session only. Nothing connects automatically, and the manual assistant workflow remains available.

Select one to six existing source snapshots and a job type: summary, next steps or open questions. A local job draft does not send anything. **Versand prüfen** shows the complete outgoing request, recipient, pinned source versions and estimated reservation. Explicitly approve each transfer, then start the approved queue. Pause stops subsequent jobs; a request already sent may still complete and incur costs. Restarts pause the queue; uncertain requests are never automatically retried.

Results remain untrusted text until **Als Wissensentwurf zur Prüfung speichern** is explicitly chosen. This creates a source-pinned, journaled review draft, never a published note or real task. Publication and checklist-to-task approval remain separate actions.

Cost limits are local accounting gates based on manually entered prices, conservative text-input estimates and an output-token cap, not provider billing guarantees or an account-wide spending control. Unknown outcomes retain their full reservation. Read [setup, privacy, costs and recovery](docs/AI-AUTOMATION.md).

## Connect knowledge to work (1.8)

Published knowledge cards show their project and linked tasks, including completed tasks. Projects list their linked knowledge; task cards and editors retain direct knowledge links. Existing tasks can be linked through **Wissen verknüpfen / Link knowledge**, and a knowledge draft can assign its project before publishing.

Choose **Aufgabenvorschläge / Task suggestions** in Knowledge & sources, or **Aufgaben vorschlagen / Suggest tasks** on an individual published note. Only unchecked Markdown checklist lines become local review candidates. Inspect the exact passage, adjust the title/project/priority/due date/note, then explicitly choose **Freigeben und Aufgabe erstellen / Approve and create task**. Closing or hiding does not create a task. Hiding lasts for the current window; there is no persistent rejection queue or automatic provider call in checklist-to-task conversion.

Approved tasks store exact provenance and a stable approval identity. Their creation is journaled with pinned note/source dependencies, conflict checks and explicit recovery. Read [workflow, safeguards and limits](docs/KNOWLEDGE-WORK.md). TaskFlow and existing Obsidian installations are untouched.

## Knowledge quality review (1.7)

Open **Wissen & Quellen → Pflege / Knowledge & sources → Health** and choose **Wissen prüfen / Check knowledge**. The local report groups broken/ambiguous links, similar word sequences, possible rule/numeric conflicts and existing review needs. Each candidate opens pinned evidence, with both passages for comparisons. Reports do not edit, merge, delete or declare any source true.

Link checks use filename metadata for outside targets without reading their content. Similarity is lexical, and conflict candidates require narrow recognized statements with matching context; chat assertions and unrestricted semantic contradictions are not automatically classified. Limits and unchecked sections are disclosed. See [quality checks and limitations](docs/KNOWLEDGE-QUALITY.md).

## Local answers with evidence (1.6)

Open **Wissen & Quellen → Wissenssuche / Knowledge & sources → Ask knowledge**. Ask a question or enter concrete terms; scope the search to published notes, sources or both. Responses assemble verbatim passages with direct note links, exact-version inspection and separate recorded source links. Missing material, inference/ambiguity markers and known source-version issues are disclosed. Title-only matches remain separate discovery links. Queries and answers are not saved or sent to a provider.

This is local extractive retrieval, not a free-form AI chatbot or automatic fact checker. It does not infer whether two passages contradict each other or whether recorded source links actually prove each note claim. Read [search, citations, validation and limits](docs/KNOWLEDGE-SEARCH.md).

## Selected source import (1.5)

Open **Wissen & Quellen → Quellen importieren / Knowledge & sources → Import sources**. Select Markdown notes by filename or choose local `.md`, `.txt` and supported chat `.json` files. Review conversations individually, exact duplicate/new-version indicators, provenance and dates, then explicitly import up to 20 selected sources. Originals are never edited. Import writes use the 1.4 journal and recovery flow.

Text notes retain their exact decoded UTF-8 text. ChatGPT/Claude conversation JSON and the documented KnowledgeFlow Chat v1 format become canonical JSON conversation snapshots, with a readable text preview. This is not a verbatim copy of the entire export archive. Attachments and URLs are not fetched; ZIP files must be extracted first. Unsupported structures and partial format errors are listed for review. See [formats, dates, limits and examples](docs/SOURCE-IMPORT.md).

## Reliable knowledge changes (1.4)

Open **Wissen & Quellen → Änderungsprotokoll / Knowledge & sources → Change log** to inspect before/after versions, resume interrupted operations after a fresh review, or load previous published content as a new draft. Before changing a source/draft/page, KnowledgeFlow persists a local write-ahead plan with content snapshots and SHA-256 checks. Pending or invalid operations block further knowledge writes; partial records stay out of the knowledge index. Recovery preserves divergent external edits and requires manual conflict resolution. Source dependencies are checked as well as output files.

This covers knowledge capture, drafts, publishing, annotations, archive and restore. Reviewed task-suggestion creation also uses the journal (1.8); other task edits, recurrence, project settings and permanent trash operations retain their previous behavior. The journal supports resuming persisted operations after a restart; it is not a full-vault backup, cross-device lock or a guarantee against power loss. See [recovery and limitations](docs/RECOVERY.md).

## Interactive 3D homepage

Home shows a daily welcome/thought, eight compact navigation tiles and the Synapsenraum. Daily tasks/statistics remain in their own workspaces. The model canvas spans the workspace behind the compact navigation. Narrow panes stack navigation above the model. The home scene uses the approved dark palette; other screens retain their existing appearance settings.

- Orbit, whole-model pan and zoom are independent. No periodic scan, filter, selection or resize forces a fit. Camera state stays in the current view instance across navigation, not in Markdown or plugin settings.
- Click/tap selects and highlights neighboring links; double-click/tap opens the note. **Netz erkunden / Explore network** exposes search, an accessible note selector, filters and neighborhood depth.
- **Umgebung / Neighborhood** limits visible records to actual neighbors at 1–3 connection steps; **Gesamtes Netz / Whole network** exits that filter. These controls do not reset the camera. **Hier fokussieren / Focus here** is a separate explicit camera action.
- Source snapshots, orphan notes, labels and connection types can be filtered. Search matches all terms across title, body, tags and area; it is not Obsidian's full query language.
- Colors identify actual note kinds, not inferred semantic groups or certainty: pages blue, meetings rose, cases sage, sources apricot, decisions lavender. Labels and the legend provide text equivalents.
- Bounded force placement runs on topology changes; frames are requested only on input/resize. No automatic spinning or perpetual physics. WebGL resources, pending frames and listeners are released when leaving the graph. There are no large-vault frame-rate guarantees.

Only actual `related` links, exact source-version references and unambiguously resolved `[[wikilinks]]` create edges. No relationships are inferred from tags or projects. Only owned published KnowledgeFlow pages and optional source snapshots appear. The base graph is capped at 500 nodes and each 3D scene at 240, most connected first; omitted counts are visible. Filters/neighborhoods operate on that base, not on arbitrary vault notes beyond the base limit.

See [graph research and design decisions](docs/GRAPH-RESEARCH.md) for the official Obsidian, Juggl and 3D Graph inspirations.

## Included since 1.0

- **Knowledge workspace:** sources, published pages, review queue, health checks and archive. Full-text search across title, content, tags and annotations, with excerpts and project/area filters.
- **Traceable sources:** paste source text or your own notes, optionally recording a URL and author. Source text is preserved exactly and identified by SHA-256. Repeated capture of the same URL/text version is detected; changed text creates a new revision.
- **Human review:** prepare a knowledge page, meeting record, solved case or decision. Select exact source versions; compare before and after; explicitly publish or archive. Existing pages receive proposed changes rather than silent overwrites.
- **AI-assisted workflow:** prepare a work request from selected sources and manually pass it to an assistant of your choice. Paste its JSON proposal back into KnowledgeFlow; it stays a draft until reviewed. This manual workflow makes no provider calls. Version 1.9 separately adds an optional, disabled-by-default OpenAI queue with explicit data-transfer approval.
- **Knowledge in work:** project knowledge view, linked knowledge pages on tasks, related pages and native wikilinks. Personal annotations remain separate from proposed content.
- **History and health:** earlier record versions, loading previous page text as a fresh draft, operation logs, missing references, newer source revisions and duplicate titles. Health findings are review prompts, not a truth detector.
- **TaskFlow-derived work tools:** graph-first homepage, compact task list, projects, calendar, recurring tasks, filters, statistics, notes/subtasks, archive/trash and detailed settings. Gray interface with status and priority colors; eight action tiles plus a knowledge-workspace entry. New tasks remain a board action.

## Workflow

1. Open **Knowledge / Wissen** through the homepage toolbar or the plugin command.
2. Capture source text. URLs are stored as references; pages are not fetched.
3. Prepare a draft yourself, or select sources under **AI work request**. Nothing is sent automatically.
4. Paste a structured proposal under **Import AI draft** if using an assistant.
5. Open **Review**, inspect the proposed text and original sources, then publish.
6. Link knowledge to a project or select it in a task's **Link knowledge** section.
7. Review source updates and broken references under **Health**. Prior page versions can be loaded as new review drafts under **History**.

See [data format](docs/DATA-FORMAT.md), [assistant workflow](docs/ASSISTANT-WORKFLOW.md), [acceptance checks](docs/VALIDATION.md) and [roadmap](docs/ROADMAP.md).

## Preview without Obsidian

Open [`preview/index.html`](preview/index.html) in a desktop browser, or run `npm run preview` and visit `http://127.0.0.1:8765`. Synthetic example data lives only in browser memory and resets on reload. No vault, filesystem, storage service or real AI provider is connected. The host adapter implements a subset of Obsidian's APIs and uses JSON frontmatter, a valid YAML subset.

## Optional installation later

**No installation is part of the initial repository delivery.** When you decide to test it, use a new disposable vault. With BRAT, add `NoanP/obsidian-knowledgeflow` and select release `1.7.0`. Plugin ID: `knowledgeflow`; required Obsidian version: `1.7.2` or later. All three release assets are required: `main.js`, `manifest.json`, `styles.css`. Do not overwrite `taskflow-kanban` or copy TaskFlow's settings into this plugin.

Native Obsidian and mobile validation are not completed for 1.0. The inherited task layer has automated coverage; the new knowledge workflow is tested through an in-memory vault and browser simulation. Cross-device conflicts and process/power failures are not atomic transactions. Use normal backups before any later real-vault pilot.

## Development and updates

Node.js 22+; no package install or build step is required. The runtime dependency is Obsidian itself.

```sh
npm run check
npm test
npm run preview
```

Edit `main.js`, `styles.css`, tests and docs here. Bump `manifest.json`, `package.json` and `versions.json` together; add a changelog section. Push to `main`: GitHub Actions checks syntax, versions and tests, then creates an immutable release with BRAT assets. Existing release numbers are never overwritten.

## Boundaries

1.0 provides the knowledge workflow and task tools. Version 1.9 adds sequential, explicitly approved provider jobs. It does not provide unattended schedules, semantic/vector search, automatically generated weekly reviews, source-page crawling, tool execution or direct chat. Other providers and local models need separate adapters and validation. Local storage does not make an external assistant local: you decide what selected text to share and with whom.

## Inspiration and license

- [Evgeni Rusev: Obsidian + Claude Code second brain](https://medium.com/@evgeni.n.rusev/how-i-built-my-second-brain-with-obsidian-claude-code-9fb54b7665ca)
- [Karpathy: LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [Tiago Forte: PARA](https://fortelabs.com/blog/para/)
- [Andy Matuschak: concept-oriented evergreen notes](https://notes.andymatuschak.org/Evergreen_notes_should_be_concept-oriented)
- [Obsidian Web Clipper](https://obsidian.md/help/web-clipper/templates)
- [obsidian-wiki: provenance](https://giovi321.github.io/obsidian-wiki/concepts/provenance-and-confidence/)
- [QMD](https://github.com/tobi/qmd), a possible optional search integration, not bundled.

MIT, copyright 2026 NoanP. TaskFlow's original MIT notice is retained in [LICENSE](LICENSE). No third-party article text, private vault contents or external project code is included.

## IT-Anleitungen (Deutsch)

Eine optionale Sammlung aus 18 praktischen Notizen liegt unter [docs/it-guides](docs/it-guides). Einstieg: [IT-Wissen – Start hier](docs/it-guides/IT%2000%20-%20IT-Wissen%20-%20Start%20hier.md). Sie behandelt SSH, Bash, Git, Netzwerkdiagnose, Rechte, Logs, Docker, Python, Backups und Automatisierung mit Quellen und Anwendungsfällen. Die Notizen sind Lernmaterial; es wird kein Befehl automatisch ausgeführt.

Für Obsidian die Markdown-Dateien bewusst in einen eigenen Themenordner kopieren und diesen über [Ordner im Synapsennetz](docs/GRAPH-FOLDERS.md) auswählen. Unterordner erben die Farbe des obersten Ordners. Keine automatische Übernahme fremder Vault-Dateien, keine Benutzerkonfiguration im Repository.

### Category and content connections (1.27)

Synapse space now distinguishes dashed parent-folder membership from solid real/approved content relationships. Category hubs represent actual mapped folders; document colors remain inherited. Graph-wide local suggestions cover eligible imported sources and explicitly selected topic-folder notes, with paired excerpts, unchecked selection, a frozen preview and separate approval. Originals remain unchanged; approved graph-only relations have endpoint pins, conflict checks and recoverable journal metadata. See [Graph connections](docs/GRAPH-CONNECTIONS.md) for scope, limits and review steps.
