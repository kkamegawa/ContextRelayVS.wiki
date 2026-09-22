# ContextRelayVS Issue 200 自動 UI 言語のブローカー サービス audience を修正

日付: 2026-09-22

Issue: [#200](https://github.com/kkamegawa/ContextRelayVS/issues/200)

English: [English version](issue-200-brokered-service-audience)

## 問題

`UiLanguage` を `auto` に設定していても、ツール ウィンドウは常に英語で表示されていた。Visual Studio の表示言語が日本語のインスタンスでも同様で、同じインスタンスの Tools > Options > ContextRelay は正しく日本語化されていた。Visual Studio 2026 を Stable / Insiders / Canary の3チャネル併設した環境で再現: Stable と Canary は日本語表示、Insiders は英語表示に設定していたが、`auto` はいずれのチャネルでも英語になった。

Issue #192 で導入された自動モードの設計は、インプロセスの `ContextRelayOptionsPackage` が Visual Studio シェルの UI ロケールを取得し、ServiceHub ブローカー サービス `ContextRelay.VisualStudioLanguage (1.0)` 経由でアウトオブプロセスのツール ウィンドウへ公開する、というもの。このサービスは `Audience = ServiceAudience.Local` のみで proffer されていた。アウトオブプロセスの VisualStudio.Extensibility クライアントは `Local, PublicSdk` としてサービスを要求するため、proffer された audience に `PublicSdk` が含まれておらずシェルに拒否されていた。2つの別々の devenv セッションの `GlobalBrokeredServiceContainer` の ServiceHub ログで確認済み:

```
Requesting service channel to "ContextRelay.VisualStudioLanguage (1.0)"
Request for "ContextRelay.VisualStudioLanguage (1.0)" from Local, PublicSdk denied because the service is only exposed Local.
Remote request for "ContextRelay.VisualStudioLanguage (1.0)" is declined: ServiceAudienceMismatch.
```

`VisualStudioUiLanguageProvider.GetUiLocaleAsync` は `null` のプロキシを受け取って警告をログに出し、英語へフォールバックする。一時的な失敗向けに追加した10秒のリトライ クールダウンも、audience 不一致は一時的な障害ではなく恒久的な設定ミスであるため回復しない。

## 設計

- ブローカー サービスの proffer を `Audience = ServiceAudience.Local | ServiceAudience.PublicSdk` に変更し、アウトオブプロセス クライアントからの要求を受理させる。このサービスは副作用のない LCID 1 値のみを返すため、audience を広げても実質的な露出は増えない。
- 解決ロジック自体（`VisualStudioLanguageService.ResolveLanguage`、プロバイダーのキャッシュ／クールダウン挙動、Options ページ）には手を入れない。修正はサービスを proffer する audience の範囲に限定する。
- ビルド済み `.pkgdef` の `BrokeredServices` エントリを検査し、`Local`（`0x3`）に加えて `PublicSdk` ビット（`0x10000000`）が立っていることを検証するパッケージング テストを追加し、今後 audience を `Local` のみへ戻す変更があった場合にビルドを失敗させ、この不具合の再発を防ぐ。

## タスク

1. `ContextRelayOptionsPackage` の `[ProvideBrokeredService]` 属性に `ServiceAudience.PublicSdk` を追加し、アウトオブプロセスの VisualStudio.Extensibility クライアントには `Local` のみでは不十分である理由をコメントで残す。
2. パッケージ済み pkgdef の `BrokeredServices` audience 値に `PublicSdk` が含まれることを検証する回帰テストを追加する。
3. `docs/adr.md` と `docs/adr_ja.md` に決定を記録する。

## 受け入れ基準

- `auto` の UI 言語が Visual Studio の表示言語に従う: 日本語表示の Visual Studio では日本語のツール ウィンドウ、英語表示（またはそれ以外）の Visual Studio では英語になる。
- `GlobalBrokeredServiceContainer` のログに `ContextRelay.VisualStudioLanguage` の `ServiceAudienceMismatch` が出なくなる。
- Tools > Options > ContextRelay のラベルが引き続き正しくローカライズされる（インプロセス経路への回帰がない）。
- ビルドとテストが成功する。新しいパッケージング回帰テストを含む。
