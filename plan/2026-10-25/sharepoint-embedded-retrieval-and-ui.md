# SharePoint Embedded retrieval and Visual Studio UI improvements

[日本語](https://github.com/kkamegawa/ContextRelayVS/wiki/sharepoint-embedded-retrieval-and-ui_ja)

## Summary

Port opt-in SharePoint Embedded text retrieval from ContextRelay to ContextRelayVS, and redesign the tool window as single-column Chat / Search results / Pinned tabs with safe Markdown answers and a Tools > Options page for Embedded sources. This is the revised version of the Codex draft after review, approved in the user conversation on 2026-10-25. Backward compatibility and data migration are out of scope in the early-development phase.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #223](https://github.com/kkamegawa/ContextRelayVS/issues/223) |
| Sub-issue | [Issue #224](https://github.com/kkamegawa/ContextRelayVS/issues/224) |
| Sub-issue | [Issue #225](https://github.com/kkamegawa/ContextRelayVS/issues/225) |
| Sub-issue | [Issue #226](https://github.com/kkamegawa/ContextRelayVS/issues/226) |
| Sub-issue | [Issue #227](https://github.com/kkamegawa/ContextRelayVS/issues/227) |
| Sub-issue | [Issue #228](https://github.com/kkamegawa/ContextRelayVS/issues/228) |

## Background

- ContextRelay (VS Code) added `/embedded` retrieval in [kkamegawa/ContextRelay#287](https://github.com/kkamegawa/ContextRelay/issues/287) following its [SharePoint Embedded retrieval plan](https://github.com/kkamegawa/ContextRelay/wiki/sharepoint-embedded-retrieval). ContextRelayVS needs the same capability.
- The current tool window has two columns. Answers are plain text and cannot be selected. Settings are a property grid only.
- The review of the Codex draft found these gaps:
  - Options saves overwrite the whole settings file.
  - The pkgdef patch handles only one page.
  - The Copilot Retrieval API is available only in the Global cloud.
  - Remote UI has limits for Markdown rendering and key handling.
  - Prerequisites such as discoverability were missing.
  - The development MCP configuration collides with Visual Studio's own MCP discovery.
  - Design documents were scheduled after implementation.

## Design

### Search, authentication and data

- **Settings**:
  - Add `EmbeddedEnabled` (default false) and `EmbeddedSources`. Each source has `Name`, `ContainerTypeId` and `Enabled`.
  - A shared validator checks sources: names are 1-64 characters and unique ignoring case; IDs are GUIDs only, normalized and unique.
  - Settings are saved through a read-merge-write update API guarded by a cross-process named mutex. Every writer uses it: the Options pages in devenv and the out-of-process host.
- **Activation**:
  - Embedded is active only when it is enabled, the cloud is Global and at least one valid enabled source exists.
- **Authentication**:
  - `/embedded` acquires a dedicated token for delegated `FileStorageContainer.Selected`, following the existing Work IQ token pattern. The scope is never added to the token that the other sources share.
  - Missing Embedded consent therefore fails only `/embedded`. The message names the scope and points to the owning-app grant and the app registration.
  - Upstream first added the scope to the shared session, found that missing consent broke every source, and moved to a dedicated session. This plan adopts the fixed design from the start.
  - `Files.Read.All` / `Sites.Read.All` are not added for Embedded-only use until a tenant check proves they are needed.
- **Command**:
  - `/embedded <natural-language query>` is excluded from `/all`.
  - Activation, source selection and a trimmed 1-1500 character query are validated before authentication.
  - The result limit is the existing `MaxResults`, clamped to 1-25. Connectors keep their current truncation behavior.
- **Source selection**:
  - A single source is selected automatically and shown as a chip.
  - With several sources, an inline list shows friendly names only, and the last choice in the session is preselected.
  - Esc clears the selection, and sending without a selection makes no request. Stop cancels a running request.
- **Request**:
  - `POST /v1.0/copilot/retrieval` with `dataSource: sharePointEmbedded`, `dataSourceConfiguration.sharePointEmbedded.containerTypeId`, `resourceMetadata: ["title"]` and `maximumNumberOfResults`.
  - Retrieval for this data source is in preview and billed pay-as-you-go.
- **Responses**:
  - 400 and 404 show configuration or preview-availability guidance.
  - 401 triggers sign-in again.
  - 403 lists five prerequisites to check: the owning-app grant, user access, discoverability, billing and the semantic index.
  - 429 follows the existing retry and Retry-After handling.
  - "0 results" is shown only for 200 with empty `retrievalHits`. Nothing falls back to another source.
  - Hits are ordered by best `relevanceScore`, with missing scores last.
  - Titles come from metadata. The opaque `webUrl` is never parsed.
- **Cache**:
  - A memory-only cache is keyed by account, cloud and endpoint, container type, result limit and query. It never enters the workspace cache snapshot.
  - It is cleared on account, authentication or Embedded setting changes and by Clear Cache.
  - A per-request generation number drops stale responses.
- **Pinning**:
  - The shared store source value is `sharepoint-embedded`, and the schema version moves to 2.
  - The version is shared by all store files, so pins, chat history and the handoff index reset once. There is no migration.
  - The VS Code extension does not use the shared store yet, so the bump does not affect it.
  - Readers map the hyphenated value back to the Embedded source explicitly.
  - Metadata keys match upstream: `sourceName`, `containerTypeId`, `extracts`, plus the sensitivity label name and ID. Item keys include the container type.
- **Grounding**:
  - Pinned Embedded text goes to chat `additionalContext` within the existing budget, to Ask prompts and to handoff documents.
  - It is never sent to Work IQ and never converted to a file reference.

### Tool window and Markdown

- **Layout**:
  - Single-column tabs bound to `SelectedTabIndex`. Searching switches to Search results, and sending a chat switches to Chat.
  - Durable state lives on the view model. Inactive tabs show new-item counts.
  - The header is compact and shows help only when the window is empty or on error.
  - The 320px width has no horizontal scrolling.
- **Composer**:
  - A multiline text box with one Enter binding dispatched by `ConfirmQueryInputCommand`, which accepts a suggestion or sends. Shift+Enter inserts a newline.
  - Up/Down/Tab/Esc are captured only while suggestions or the source selector are visible.
  - IME composition must not send.
- **Result cards**:
  - Each card shows the title, a source badge (with Preview for Embedded), the sensitivity label and a summary, plus Preview, Pin and Open.
  - Preview shows every extract as selectable text with Copy. Open is limited to URLs that pass `ExternalUrlSafety`.
- **Markdown**:
  - Uses Markdig with HTML disabled, in the net8 extension only.
  - Block types: headings 1-3, paragraphs, nested lists, quotes, code blocks, separators, and pipe tables rendered as aligned monospace text.
  - Links are listed as validated https buttons under each answer. Images keep only their alt text.
  - Streaming updates the blocks in place. Copy and editor insertion use the raw answer.
- **Selectable text**: blocks use a display-only read-only text box style. Its content host is not a scroll viewer, so wheel scrolling still works, and `IsTabStop` is false.

### Options

- A SharePoint Embedded page is hosted by `UIElementDialogPage` in the net48 package, which gains `UseWPF`.
  - It contains the enable checkbox, a prerequisites notice, the source list with add, edit and remove, and per-field validation.
  - Apply is blocked when validation fails. Cancel reloads the saved values.
- The pkgdef patch sets display names per page key, and both pages keep `IsInUnifiedSettings=0`.
- The General page moves to localized attributes and clearer categories, and saves only its own fields.

### Development MCP and documentation

- **MCP configuration**:
  - Port the upstream configuration for VS Code, Claude Code, Copilot CLI and Codex. It runs the official SPE MCP in read-only mode at a pinned version.
  - Add Visual Studio to the clients. Verify how Visual Studio reads the root `.mcp.json`, whether it expands `~/` in `SPE_DATA_DIR`, and which state directory it uses. If needed, fall back to a generated, untracked `.vs/mcp.json`.
  - Guard state directories in `.gitignore`. Exclude all MCP files from the VSIX.
- **Documentation**:
  - Document these prerequisites: the owning-app container type grant for the user's own client ID, user access, content discoverability, pay-as-you-go billing, the semantic index, Global only and preview status.
  - Also document the Microsoft-owned Loop limitation, keeping `.contextrelay` out of Git, the schema v2 reset, and disabling the released extension during validation (settings and the shared store are shared with the Experimental Instance).
  - Record the Work IQ REST/A2A evaluation without adding a provider.

## Implementation phases

1. Update the design documents and ADR, then get the diff approved before implementation ([Issue #224](https://github.com/kkamegawa/ContextRelayVS/issues/224)).
2. Implement retrieval, authentication scope, cache, pinning and grounding ([Issue #225](https://github.com/kkamegawa/ContextRelayVS/issues/225)).
3. Redesign the tool window with tabs, the composer, previews and Markdown ([Issue #226](https://github.com/kkamegawa/ContextRelayVS/issues/226)).
4. Add the Embedded Options page and the safe settings updates ([Issue #227](https://github.com/kkamegawa/ContextRelayVS/issues/227)).
5. Configure the development MCP, update the setup documents and run the final verification ([Issue #228](https://github.com/kkamegawa/ContextRelayVS/issues/228)).

## Verification

- **Unit and regression tests**:
  - Request shape and pre-validation.
  - Source selection, cancellation, empty and score-less results, and 400/401/403/404/429.
  - The dedicated Embedded token (other sources keep working when Embedded consent is missing) and its failure messages.
  - Invalidation, out-of-order responses, cache isolation and non-persistence.
  - Concurrent settings updates, the schema v2 round trip, item keys and grounding targets.
  - Markdown blocks, links, HTML, images, unclosed fences and streaming.
- **Build and packaging**: Release build, all tests, static checks, dependency audit including Markdig, diff review, and VSIX inspection (both Options pages, MCP files excluded, Markdig only in the net8 extension).
- **Experimental Instance screenshots** in Visual Studio 2022 and 2026, for both the tool window and the Options page:
  - 320px and wide layouts, English and Japanese.
  - Light, Dark, Blue and High Contrast, and theme switching.
  - Keyboard use, text selection, focus visuals, wheel scrolling, and Tab traversal through long answers.
- **MCP**: protocol checks are recorded separately from real client connections, including Visual Studio.
- **Tenant**: live search, permission trimming, billing and the Files scope question run in an approved environment, or are recorded as `not-run`.

## References

- [Add Microsoft 365 Copilot and agent experiences (SharePoint Embedded)](https://learn.microsoft.com/en-us/sharepoint/dev/embedded/build/agent-experiences)
- [Retrieve grounding data (Copilot Retrieval API)](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/ai-services/retrieval/copilotroot-retrieval)
- [Use MCP servers in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/ide/mcp-servers)
- [Work IQ REST overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/rest/overview)
- [vsextensionforcodex](https://github.com/kkamegawa/vsextensionforcodex)
