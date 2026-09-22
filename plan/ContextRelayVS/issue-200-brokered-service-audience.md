# ContextRelayVS Issue 200 Fix the Brokered Service Audience for Automatic UI Language

Date: 2026-09-22

Issue: [#200](https://github.com/kkamegawa/ContextRelayVS/issues/200)

Japanese: [日本語版](issue-200-brokered-service-audience_ja)

## Problem

With `UiLanguage` set to `auto`, the tool window always showed English, even on a Visual Studio instance whose display language is Japanese, while Tools > Options > ContextRelay was correctly localized to Japanese on the same instance. Reproduced with three Visual Studio 2026 channels (Stable, Insiders, Canary) installed side by side: Stable and Canary set to Japanese, Insiders set to English; `auto` produced English in all three.

Issue #192 introduced the automatic-mode design: the in-process `ContextRelayOptionsPackage` reads the Visual Studio shell's UI locale and exposes it to the out-of-process tool window over a ServiceHub brokered service, `ContextRelay.VisualStudioLanguage (1.0)`. That service was proffered with `Audience = ServiceAudience.Local` only. The out-of-process VisualStudio.Extensibility client requests the service as `Local, PublicSdk`, which the shell declines because the proffered audience does not include `PublicSdk`. Confirmed in `GlobalBrokeredServiceContainer` ServiceHub logs from two separate devenv sessions:

```
Requesting service channel to "ContextRelay.VisualStudioLanguage (1.0)"
Request for "ContextRelay.VisualStudioLanguage (1.0)" from Local, PublicSdk denied because the service is only exposed Local.
Remote request for "ContextRelay.VisualStudioLanguage (1.0)" is declined: ServiceAudienceMismatch.
```

`VisualStudioUiLanguageProvider.GetUiLocaleAsync` receives a `null` proxy, logs a warning, and falls back to English. The 10-second retry cooldown added for transient failures never recovers here because the audience mismatch is permanent, not transient.

## Design

- Proffer the brokered service with `Audience = ServiceAudience.Local | ServiceAudience.PublicSdk` so the out-of-process client's request is accepted. The service still returns only a single LCID value with no side effects, so widening its audience carries no meaningful exposure.
- No change to the resolution logic itself (`VisualStudioLanguageService.ResolveLanguage`, the provider's caching/cooldown behavior, or the Options page): the fix is scoped to the audience the service is proffered under.
- Add a packaging-level regression test that inspects the built `.pkgdef`'s `BrokeredServices` entry and asserts the `PublicSdk` bit (`0x10000000`) is set alongside `Local` (`0x3`), so a future edit that narrows the audience back to `Local`-only fails the build instead of silently reintroducing this bug.

## Tasks

1. Add `ServiceAudience.PublicSdk` to the `[ProvideBrokeredService]` attribute on `ContextRelayOptionsPackage`, with a comment explaining why `Local` alone is insufficient for an out-of-process VisualStudio.Extensibility client.
2. Add a regression test asserting the packaged pkgdef's `BrokeredServices` audience value includes `PublicSdk`.
3. Record the decision in `docs/adr.md` and `docs/adr_ja.md`.

## Acceptance criteria

- `auto` UI language follows the Visual Studio display language: Japanese-language Visual Studio shows the Japanese tool window, English-language Visual Studio (or any other) shows English.
- `ServiceAudienceMismatch` no longer appears in `GlobalBrokeredServiceContainer` logs for `ContextRelay.VisualStudioLanguage`.
- Tools > Options > ContextRelay labels remain correctly localized (no regression to the in-process path).
- Build and tests succeed, including the new packaging regression test.
