# .NET 10 と Visual Studio 18.12 以降への移行

[English](https://github.com/kkamegawa/ContextRelayVS/wiki/issue-270-dotnet-10-vs-18-12)

## 概要

.NET 8 の全ターゲットを .NET 10 に移行し、Visual Studio 18.12 以降を必須にします。既存の C# 設定とアプリケーションの動作を維持します。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [#270](https://github.com/kkamegawa/ContextRelayVS/issues/270) |
| 設計 | [#271](https://github.com/kkamegawa/ContextRelayVS/issues/271) |
| 実装 | [#272](https://github.com/kkamegawa/ContextRelayVS/issues/272) |
| 利用者向け文書 | [#273](https://github.com/kkamegawa/ContextRelayVS/issues/273) |

### PR スタック

| 順序 | レイヤー | ヘッドブランチ | ベースブランチ | 関連 Issue | 依存先 |
|---:|---|---|---|---|---|
| 1 | 設計 | codex/net10-design | feature/227-embedded-options | [#271](https://github.com/kkamegawa/ContextRelayVS/issues/271) | PR #244 |
| 2 | ソースとテスト | codex/net10-migration | codex/net10-design | [#272](https://github.com/kkamegawa/ContextRelayVS/issues/272) | レイヤー 1 |
| 3 | 利用者向け文書 | codex/net10-docs | codex/net10-migration | [#273](https://github.com/kkamegawa/ContextRelayVS/issues/273) | レイヤー 2 |

## 背景

Worker、UI、テスト、単独プローブは現在 .NET 8 を対象としています。拡張機能は以前の Visual Studio もサポート対象に含めています。

## 設計

In-process パッケージの .NET Framework 4.8 と Core の .NET Standard 2.0 を維持します。Worker、UI、テスト、プローブを .NET 10 に更新します。MessagePack 4 と Visual Studio SDK 18.13 を含め、指定系列の安全な最新安定版を使用します。最低版を 18.12 とし、18.12 の参照パッケージで API 利用を確認します。言語設定とプロセス境界を維持します。

[MessagePack 移行ガイド](https://github.com/Cysharp/MessagePack-CSharp/blob/master/doc/migrating_v3-v4.md)にメジャー更新の変更点があります。[Visual Studio 互換性ガイド](https://learn.microsoft.com/en-us/visualstudio/extensibility/visualstudio-extensibility/how-it-works/models/vssdk-and-compatibility?view=visualstudio)に API バージョン指定の説明があります。

## 実装段階

1. 正本の設計と日本語要約を更新します。
2. ターゲット、依存関係、VSIX メタデータ、CI を更新し、ソリューションとプローブをビルドしてテストします。
3. 承認済みの README、配置手順、検証手順を更新します。

## 検証

直接・推移依存を監査し、Release ビルド、Core テスト、VSIX の内容、18.12 API 互換性を確認します。インストール、Worker 起動、ツールウィンドウ、オプション、認証、Graph 連携は Visual Studio 18.12 で手動確認します。
