# Codex chat inside KnowledgeFlow

## Conversation

The slim centered Home input sits below the Synapsenraum. Enter a request and choose **↑ / An Codex senden / Send to Codex**, or press Enter. Shift+Enter adds a line. The first send creates a dedicated Codex session rooted in this vault. Replies stream directly above the input; subsequent sends reuse that same session. KnowledgeFlow does not activate or reveal the Copilot sidebar.

Use **Antwort stoppen / Stop reply** to request cancellation, including during initial connection. Cancellation is not a guarantee that already performed work is undone. **Neuer Chat / New chat** starts fresh after the current turn is finished/stopped; it does not delete the old Copilot session. Opening Home or New chat alone never calls the model. No automatic retry occurs after a failed/unknown send.

Unsaved input and the KnowledgeFlow session reference live in plugin memory and survive normal page navigation. Closing a view removes its UI listeners while the existing session remains available to the plugin. Plugin unload requests cancellation of its own running turn and drops its in-memory reference. Conversations are not automatically restored into this view after plugin/app restart; Copilot may retain its own session/history according to its settings. No duplicate KnowledgeFlow chat note is created.

## Actions and questions

Tool permission cards show the action and its input. Only one-time allow/reject options are offered, with exact snapshot rechecking immediately before resolution. There is no automatic approval, always-allow rule or mode change. Actions too large for the complete preview can only be rejected/stopped. If an agent/runtime exposes an unsupported action type, stop the turn rather than assuming approval.

Agent questions appear as labeled answer fields with any provided options. All questions require explicit answers. Gated plans show their text and separate approve/reject controls. Changed questions/plans/actions invalidate stale decisions. These are the existing agent permission gates; they do not retrofit KnowledgeFlow’s separate knowledge-change journal onto arbitrary agent edits.

## Backend, account and scope

Requires Obsidian Desktop and a configured Copilot 4.x Codex backend. The bridge capability-checks inspected internal Copilot interfaces (`agentSessionManager`, owned global Codex session, chat UI state and subscriptions). These are not a stable public API guarantee. An incompatible/missing setup fails closed and never substitutes another provider.

Current app and global working-directory checks bind the session to this vault. Only the entered text is explicitly submitted; there is no implicit active-note attachment. The configured agent can use its tools according to its own permissions after sending. The working directory is not an operating-system sandbox preventing all access outside the vault. No credentials, licenses, histories or approved rules from another vault are copied.

The existing local Codex adapter/account/model choices are reused. [Copilot Codex setup](https://docs.obsidiancopilot.com/agent-mode-and-tools/#codex) describes adapter configuration and authentication. Copilot has its own Obsidian version requirements. No provider implementation, model download or background inference is added by KnowledgeFlow.

Costs and file/tool actions follow the Copilot/Codex account and permissions. KnowledgeFlow’s separate paid API queue, cost caps and knowledge journals do not cover these agent actions. No free usage, strict billing limit or universal undo is claimed.

## Display and validation

Responses and tool/status text are rendered as inert text, preserving line breaks and literal markup without fetching images, executing HTML or automatically following links. Display shows the last 80 visible messages, up to 50,000 characters per message and 20 tool statuses per message. Longer answers are visibly labeled as truncated. Copilot’s underlying conversation is not shortened by these display limits. Scroll stays put when reading earlier content; follow the bottom to resume automatic scrolling.

539 automated tests include 18 current bridge/chat cases. Simulated browser checks exercise streaming replies, continuing conversations, permission rejection, inline questions and page navigation without sidebar activation. These are not a model-quality or live inference benchmark. Existing native Codex readiness/model selection was verified previously; repository validation uses synthetic transports and no real model calls.
