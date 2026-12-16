# .NET 10 and Visual Studio 18.12+ migration

[日本語](https://github.com/kkamegawa/ContextRelayVS/wiki/issue-270-dotnet-10-vs-18-12_ja)

## Summary

Move all .NET 8 targets to .NET 10 and require Visual Studio 18.12 or later. Keep the existing C# settings and application behavior.

## Tracking

| Type | Issue |
|---|---|
| Parent | [#270](https://github.com/kkamegawa/ContextRelayVS/issues/270) |
| Design | [#271](https://github.com/kkamegawa/ContextRelayVS/issues/271) |
| Implementation | [#272](https://github.com/kkamegawa/ContextRelayVS/issues/272) |
| User documentation | [#273](https://github.com/kkamegawa/ContextRelayVS/issues/273) |

### PR stack

| Order | Layer | Head branch | Base branch | Related issue | Depends on |
|---:|---|---|---|---|---|
| 1 | Design | codex/net10-design | feature/227-embedded-options | [#271](https://github.com/kkamegawa/ContextRelayVS/issues/271) | PR #244 |
| 2 | Source and tests | codex/net10-migration | codex/net10-design | [#272](https://github.com/kkamegawa/ContextRelayVS/issues/272) | Layer 1 |
| 3 | User documentation | codex/net10-docs | codex/net10-migration | [#273](https://github.com/kkamegawa/ContextRelayVS/issues/273) | Layer 2 |

## Background

The worker, UI, tests and standalone probe currently target .NET 8. The extension also declares support for earlier Visual Studio versions.

## Design

Retain the .NET Framework 4.8 in-process package and .NET Standard 2.0 Core. Update the worker, UI, tests and probe to .NET 10. Use the latest safe stable packages in the requested release series, including MessagePack 4 and Visual Studio SDK 18.13. Declare 18.12 as the minimum and check API usage against 18.12 reference packages. Preserve existing language settings and process boundaries.

The [MessagePack migration guide](https://github.com/Cysharp/MessagePack-CSharp/blob/master/doc/migrating_v3-v4.md) describes the major-version changes. The [Visual Studio compatibility guidance](https://learn.microsoft.com/en-us/visualstudio/extensibility/visualstudio-extensibility/how-it-works/models/vssdk-and-compatibility?view=visualstudio) describes API version targeting.

## Implementation phases

1. Update the canonical design and Japanese summary.
2. Update targets, dependencies, VSIX metadata and CI. Build and test the solution and probe.
3. Update the approved README, deployment and validation guidance.

## Verification

Audit direct and transitive packages, build Release, run core tests, inspect the VSIX and check 18.12 API compatibility. Installation, worker startup, tool window, options, authentication and Graph integration require a Visual Studio 18.12 manual check.
