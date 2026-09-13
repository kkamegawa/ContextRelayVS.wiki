# ContextRelayVS Issue 184 Ask, Attachment, and Streaming Parity

Date: 2026-09-14

Issue: [#184](https://github.com/kkamegawa/ContextRelayVS/issues/184)

Upstream reference: [ContextRelay PR #237](https://github.com/kkamegawa/ContextRelay/pull/237)

Japanese: [日本語版](issue-184-ask-attachments-streaming-parity_ja)

## Summary

Align the Visual Studio extension with the chat, attachment, and streaming behavior merged into the VS Code extension. Plain chat and `/ask` use one payload-building and send path; `/ask` only adds the requirement that explicit context must actually be included in the outbound payload.

Keep the existing out-of-process `VisualStudio.Extensibility` and Remote UI architecture. File drag and drop is excluded because the current Remote UI SDK has no supported path for receiving file-drop data. The file picker, `#` mentions, and active-editor auto-attachment provide the supported attachment paths.

## Chat and context contract

- Build context in this order: local attachments, pinned snippets, and the latest search summary.
- Use a shared 60,000-character text budget. Limit each local file to 12,000 characters, including its truncation marker.
- Inline local file content in `additionalContext`. Use `contextualResources.files` only for SharePoint and OneDrive HTTPS resources.
- Add the ContextRelay grounding instruction and set `webContext.isWebEnabled = false` only when a readable local attachment, pinned text, or supported cloud-file reference is actually included.
- A search summary can remain plain `additionalContext`, but it does not count as grounding context, satisfy the `/ask` guard, or disable web grounding.
- Evaluate the `/ask` guard from the completed payload. An unreadable or rejected attachment does not satisfy it.
- Reuse the server conversation ID and never resend the previous assistant reply.
- Use the raw user prompt for chat history and output-language detection; the grounding instruction is outbound-only.

## Attachment and settings contract

Use one resolved attachment model for `#` mentions, the picker, and the active editor. It carries an attachment ID, canonical path, workspace root, display-relative path, origin, and optional inclusive line range.

- Merge sources in priority order: `#` mentions, pending picker attachments, then the active editor. Deduplicate by canonical path while preserving the first position and refreshing later metadata.
- Validate supported extension, regular-file status, canonical workspace containment, and link/junction resolution when attaching and again when reading. At read time, verify that the opened handle still refers to the validated file.
- Do not expand the allowed workspace roots because a file was selected. Reject files outside the roots known before the picker opens.
- Treat an empty readable file as explicit context using the same placeholder as the upstream extension. Skip missing or unreadable files and report them.
- Snapshot the prompt and pending attachments on submit. Once the API submission begins, consume those attachments on success, failure, or cancellation. Attachments added while a response is running remain pending for the next turn.
- Keep pending attachments and generation state in memory; do not add them to the shared-session schema.

Add these shared settings and expose them in the existing Options page:

| Setting | Default | Behavior |
|---|---:|---|
| `ChatMaxAttachedFiles` | 5 | Combined limit across all attachment sources; zero disables attachments |
| `ChatAttachActiveEditor` | false | Attach the active saved editor file or its selected lines to each Copilot turn |
| `ChatStreamResponses` | true | Use incremental Copilot Chat responses |

Resolve the active editor from the submit command's `IClientContext` and `GetActiveTextViewAsync`. Use the selected inclusive line range when non-empty; otherwise read the saved file. Do not substitute the first open document or transmit unsaved buffer content.

## Remote UI contract

- Change the existing file button from inserting a `#path` into the query to adding pending attachments. An `Attach File to Chat` command uses the same operation.
- Render pending attachments as themed chips above the input, with a keyboard-accessible Remove action. Include the owning workspace in the label when equal relative paths would be ambiguous.
- Keep Send as the primary action. During generation, disable new submission and expose a separate themed Stop action so cancellation does not wait for the active send command.
- Show cumulative streamed text by replacing the current generated-answer snapshot. Use a request ID and conversation generation to ignore notifications after completion or Clear.
- Reuse the existing dynamic Visual Studio resources and Fluent dimensions: 32-pixel minimum control height, 4-pixel control radius, 12-by-5 button padding, 1-pixel normal border, and 2-pixel focus border.
- Preserve the `SystemHighlightBrushKey` and `SystemHighlightTextBrushKey` selection pair, the themed caret, keyboard navigation, instant English/Japanese switching, narrow-width wrapping, and Remote UI collection-refresh rules.

## Streaming and completion contract

- Extend the Copilot adapter with cumulative progress reporting and caller-controlled cancellation. Stream frames carry full reply snapshots, not deltas.
- Use synchronous chat from the start when streaming is disabled. When enabled, fall back exactly once only if `chatOverStream` returns 404, 405, or 501 before accepting the request.
- Do not resend after network errors, timeouts, throttling, other server errors, accepted-stream failures, or user cancellation.
- Remove the five-round automatic continuation loop. Keep incomplete-response diagnostics and the existing manual Continue action. Manual Continue sends only the continuation instruction and server conversation state, with no previous reply or context replay.
- On cancellation, end the streaming presentation with a localized cancellation message. On stream failure, retain any received text, close the streaming state, and show the error.
- Persist one user/assistant pair only when the turn reaches a terminal displayed result. Progress updates are never stored. Clear cancels the active turn and prevents late callbacks from restoring history.

## Validation

- Cover plain chat and `/ask` with no context, search-summary-only context, pins, cloud files, readable local files, unreadable files, and combinations. Assert whether the API is called and inspect the exact payload.
- Cover attachment priority, deduplication, multi-root labels, selected lines, empty files, unsupported and outside-workspace paths, link replacement, the five-file limit, and the 12,000/60,000-character boundaries.
- Cover split SSE frames, CRLF, UTF-8 boundaries, cumulative progress, cancellation, accepted-stream failure, only the three fallback statuses, no automatic continuation, and no previous-reply replay. Assert HTTP request counts.
- Cover double submission, attachment addition during generation, Stop followed by a new send, Clear during generation, late progress, and single history persistence.
- Validate the Experimental Instance on Visual Studio 2022 and Visual Studio 2026 with Light, Dark, Blue, and High Contrast themes. Capture screenshots for attachment removal, active-editor selection, streaming, Stop, narrow width, and both UI languages.

## Documentation and completion

Update the repository design, ADR, README/README_ja, E2E checklist, and task record when implementation is completed. Record the alignment decision, removal of automatic continuation, and Remote UI drag-and-drop exclusion in the ADR.

The work is complete when automated verification passes, the Experimental Instance review passes on both supported Visual Studio generations, and the resulting `/ask`, attachment, and streaming behavior matches this contract.
