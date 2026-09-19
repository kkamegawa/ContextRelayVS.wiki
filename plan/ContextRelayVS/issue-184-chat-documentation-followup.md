# ContextRelayVS Issue 184 Documentation Follow-up

Date: 2026-09-19

Issue: [#184](https://github.com/kkamegawa/ContextRelayVS/issues/184)

Pull request: [#185](https://github.com/kkamegawa/ContextRelayVS/pull/185)

Design plan: [Issue 184: Align ask, attachments, and streaming with the VS Code extension](issue-184-ask-attachments-streaming-parity)

Japanese: [日本語版](issue-184-chat-documentation-followup_ja)

## Summary

The Issue 184 implementation changed how both `/ask` and slash-command-free chat build their request context, but the repository documentation only covered the `/ask` side. This plan closes that gap so README and `docs/` match the shipped behavior.

## Gap analysis

Already documented before this work:

- `/ask` explicit-context rules (pinned snippets, queued attachments, `#file` mentions, active editor) and rejection when no context is available.
- The three Chat settings (`ChatMaxAttachedFiles`, `ChatAttachActiveEditor`, `ChatStreamResponses`) with defaults and backward compatibility.
- The attachment limit applying to plain chat and `/ask`, and manual `Fetch continuation`.

Missing or stale:

1. Plain chat (no slash command) was described only as "no implicit search context", with no mention of queued attachments or active-editor attachment, and no statement that it runs without explicit context. `README_ja.md` had no plain-chat entry at all.
2. The `/ask` row in the README slash-command table still said "Send pinned snippets".
3. The grounding instruction and `webContext.isWebEnabled = false` for grounded requests were not documented anywhere.
4. The tool-window `+` button changed from inserting a `#file` mention to queuing an attachment chip, and the `Attach File to Chat` command was new; neither was in the README.
5. Streaming display and the `Stop` action appeared only in the E2E checklist.
6. The Options settings inventory stayed at 18 properties across 5 categories, omitting the Chat and Privacy categories.

## Changes

| Target | Change |
|---|---|
| `README.md`, `README_ja.md` | Rewrite the plain-chat entry, correct the `/ask` table row, and add a chat context section covering attachment order, active editor, grounding, and streaming. Add the plain-chat entry that `README_ja.md` was missing. |
| `docs/plan.md`, `docs/plan_ja.md` | Extend section 8.1 into the shared chat context contract: attachment selection order, saved and selection-scoped active editor reads, grounding with web context disabled, and the stop and manual-continuation lifecycle. |
| `docs/adr.md` | Record the decision to append the grounding instruction and disable Copilot web context for grounded requests. |
| `docs/e2e_checklist.md` | Add verification of the `Attach File to Chat` command and of grounded and ungrounded plain chat. |
| `docs/IMPLEMENTATION_SUMMARY.md`, `docs/RELEASE_NOTES.md`, `docs/validation-guide.md`, `docs/DEPLOYMENT.md` | Correct the settings inventory to 27 properties across 7 categories and add the Chat and Privacy keys to the `settings.json` samples. |

## Documented behavior

- Plain chat and `/ask` share one context selection. `#file` mentions come first, then queued attachments, then the active editor, deduplicated by canonical path and truncated at `ChatMaxAttachedFiles`. `/workiq` keeps its own mention limit.
- Only saved active-editor content is read, and a non-empty selection narrows the attachment to the selected lines.
- A request carrying explicit context appends the grounding instruction and disables Copilot web context; a request without explicit context is sent unchanged.
- `/ask` is rejected before any API request when no explicit context is available; plain chat runs either way.
- Attachments are claimed by the request that sends them, so files queued during generation stay for the next request. `Stop` cancels generation and never triggers automatic continuation.

## Validation

- Confirm no stale "pinned snippets only" wording remains in README and `docs/`.
- Confirm documented labels match the resource strings, including the Japanese 停止 button and the チャットにファイルを添付 menu command.
- Confirm the documented settings names and defaults match `ContextRelaySettingsSnapshot` and the Options page.
- Build the solution once to confirm the branch is intact; the change itself is documentation only.
