# ContextRelayVS Issue 192 Follow the Visual Studio Display Language

Date: 2026-09-22

Issue: [#192](https://github.com/kkamegawa/ContextRelayVS/issues/192)

Pull request: [#193](https://github.com/kkamegawa/ContextRelayVS/pull/193)

Japanese: [日本語版](issue-192-follow-vs-ui-language_ja)

## Problem

With Visual Studio set to English on Japanese Windows, the tool window could still show Japanese. Automatic UI language selection read the extension process culture, which can follow Windows instead of the Visual Studio display language.

## Design

- The existing in-process package reads the UI locale from the Visual Studio shell and exposes it through a session-local brokered service. A session-local service keeps concurrently running Visual Studio instances independent.
- The out-of-process tool window reads that locale and resolves the language before creating its view model. A missing or unresponsive service falls back to English after a timeout and never blocks opening the window.
- Resolution: `en` and `ja` are explicit and apply immediately. `auto` resolves Japanese host locales to Japanese; English, unsupported, and unavailable host locales resolve to English. The operating system and thread cultures are never consulted.
- Options uses the same host locale. The UI language property is a fixed drop-down (Auto, English, Japanese) instead of free text; stored values stay `auto`, `en`, and `ja`. An explicit saved choice keeps overriding the host language until Auto is selected again.
- The host language is not persisted in the shared user settings.

## Tasks

1. Add the shared language service contract and resolution helper.
2. Capture the shell UI locale and proffer the brokered service from the Options package.
3. Read the locale in the extension and resolve the language before the initial view model.
4. Make Options labels follow the same locale and turn the UI language property into a drop-down.
5. Add regression tests for host/process language mismatches, unsupported and unavailable locales, explicit overrides, and initial labels.
6. Update the design, ADR, deployment guide, and E2E checklist in English and Japanese.

## Acceptance criteria

- Automatic mode follows the Visual Studio display language; Japanese resolves to Japanese, everything else to English.
- Explicit English and Japanese choices apply immediately.
- Build, tests, and packaged resources succeed.
- Verified in a Visual Studio Experimental Instance with the language set to Auto.
