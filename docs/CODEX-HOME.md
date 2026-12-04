# Codex on the KnowledgeFlow homepage

## Behavior

Enter up to 8,000 characters in the slim centered input below the Synapsenraum canvas and choose the **↑** button (**In Codex öffnen / Open in Codex**). KnowledgeFlow explicitly creates a Codex session in the current vault’s global scope, copies the exact entered text into its unsent draft and opens Copilot’s agent view. Send the draft there to start. Replies, tool activity, approvals, permission modes and cancellation stay in the existing agent chat. This is a draft handoff, not an inline conversation renderer or immediate model dispatch.

Empty/oversize input and unavailable/incompatible setup disable the action. Draft text remains in plugin memory across normal view navigation and is cleared after successful handoff or explicit Clear, and on unload. It is not saved as a KnowledgeFlow note or setting. Copilot may retain its own draft/session/history according to its settings. Repeated clicks are serialized; a failed view opening reuses the already-created unsent session for the same text. Changing the text creates a separate unsent chat and preserves the earlier transferred draft.

## Setup

This optional feature requires Obsidian Desktop, an independently installed/enabled Copilot 4.x and its configured Codex backend. The adapter is capability-checked against inspected Copilot 4.0.20 interfaces: `agentSessionManager`, explicit `createSession('codex','__global__')`, drafts and agent-view activation. These are internal integration points, not a stable public API promise. Changed Copilot versions may need a KnowledgeFlow adapter update. The rest of KnowledgeFlow remains available without Copilot.

Open **Copilot → Basic → Agents → Codex**, choose the existing compatible adapter, confirm your Codex account and choose the model/effort. Reusing the same local Codex profile can reuse its existing authentication; KnowledgeFlow never reads or duplicates credentials. Source: [Copilot Codex setup](https://docs.obsidiancopilot.com/agent-mode-and-tools/#codex). Copilot has its own minimum Obsidian version (4.0.20 requires 1.11.4), independent of KnowledgeFlow’s lower base requirement.

For a second vault, configure Copilot separately with the same adapter/model choices. Do not copy all settings, tokens, licenses, chat histories, approved tool rules or note contents from another vault. Any prepared local setup package must contain only explicitly whitelisted nonsecret choices and paths; keep it out of public repository/releases. KnowledgeFlow does not install or alter Copilot on startup or handoff.

## Scope, permissions and costs

The bridge verifies Copilot belongs to the same Obsidian app instance and that its global session working directory matches the current vault before it creates a session. It never reuses a different vault’s chat context, automatically attaches notes or fetches unselected bodies. This binds the initial working directory; it is not an operating-system sandbox that prevents the separately configured agent from accessing other paths if its permissions allow them.

An explicit handoff can start the configured local Copilot/Codex backend, perform its setup/metadata/authentication steps and create its own session artifacts. It does not send the draft as a prompt. Once you send in Copilot, the agent can read/use tools/change files according to Copilot/Codex permissions. Those changes and costs are **not** routed through KnowledgeFlow’s own change journal, per-job API approvals or cost limits. No statement about free usage, remaining allowance, strict cost caps or automatic journal protection is made. Existing paid API automation remains a separate workflow.

No account secrets, personal adapter paths, model IDs tied to a user or source-vault data are bundled in the public plugin. Errors are sanitized and the input remains available on failure. Existing source/vault/plugin settings are not changed by the handoff.

## Validation

533 Node tests, including 12 bridge-specific synthetic manager cases. The isolated browser host simulates Copilot explicitly and demonstrates exact draft transfer. It does not run a local agent or call a model. Native Workspace01 validation on 2026-12-04 confirmed Copilot Ready with the existing adapter, 5.6 Luna / low, and exact unsent draft transfer. The test draft was cleared without inference. Version 1.21.1 explicitly reveals a previously collapsed first-use sidebar. Model responses and agent tool execution remain untested.
