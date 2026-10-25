# SharePoint Embedded 検索と Visual Studio UI の改善

[English](https://github.com/kkamegawa/ContextRelayVS/wiki/sharepoint-embedded-retrieval-and-ui)

## 概要

ContextRelay のオプトイン方式の SharePoint Embedded テキスト検索を ContextRelayVS に移植する。あわせて、ツールウィンドウを単一列の「チャット / 検索結果 / ピン留め」タブにし、回答を安全な Markdown で表示し、Embedded の検索元を設定する Tools > Options ページを追加する。本計画は Codex 案をレビューして修正した版で、2026-10-25 にユーザーとの会話で承認された。初期開発段階のため、後方互換とデータ移行は範囲外とする。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #223](https://github.com/kkamegawa/ContextRelayVS/issues/223) |
| サブ Issue | [Issue #224](https://github.com/kkamegawa/ContextRelayVS/issues/224) |
| サブ Issue | [Issue #225](https://github.com/kkamegawa/ContextRelayVS/issues/225) |
| サブ Issue | [Issue #226](https://github.com/kkamegawa/ContextRelayVS/issues/226) |
| サブ Issue | [Issue #227](https://github.com/kkamegawa/ContextRelayVS/issues/227) |
| サブ Issue | [Issue #228](https://github.com/kkamegawa/ContextRelayVS/issues/228) |

## 背景

- ContextRelay（VS Code 版）は、[SharePoint Embedded 検索の計画](https://github.com/kkamegawa/ContextRelay/wiki/sharepoint-embedded-retrieval)に沿って [kkamegawa/ContextRelay#287](https://github.com/kkamegawa/ContextRelay/issues/287) で `/embedded` 検索を追加した。ContextRelayVS にも同じ機能が必要である。
- 現在のツールウィンドウは 2 列構成である。回答は平文で、文字を選択できない。設定はプロパティグリッドだけである。
- Codex 案のレビューで、次の不足が見つかった。
  - Options の保存が設定ファイル全体を上書きする。
  - pkgdef のパッチが 1 ページにしか対応していない。
  - Copilot Retrieval API は Global クラウドでのみ提供される。
  - Remote UI には、Markdown の表示とキー操作に関する制約がある。
  - discoverability などの前提条件が抜けていた。
  - 開発用の MCP 設定が、Visual Studio 自身の MCP 自動検出と衝突する。
  - 設計文書の更新が実装の後に予定されていた。

## 設計

### 検索・認証・データ

- **設定**:
  - `EmbeddedEnabled`（既定 false）と `EmbeddedSources` を追加する。各検索元は `Name`、`ContainerTypeId`、`Enabled` を持つ。
  - 共通の検証器で検索元を検証する。名前は 1〜64 文字で、大文字小文字を区別せず重複不可。ID は GUID のみで、正規化して重複不可とする。
  - 設定は、プロセス間の名前付きミューテックスで保護した「読み込み→変更→保存」の更新 API で保存する。書き込む側はすべてこの API を使う。対象は devenv 内の Options ページと、プロセス外のホストである。
- **有効条件**:
  - Embedded が有効になるのは、有効化されていて、クラウドが Global で、有効で妥当な検索元が 1 件以上あるときだけである。
- **認証**:
  - `/embedded` は、既存の Work IQ のトークンと同じ方式で、delegated `FileStorageContainer.Selected` 用の専用トークンを取得する。このスコープは、他の検索元が共有するトークンには決して加えない。
  - そのため、Embedded の同意が不足していても失敗するのは `/embedded` だけである。メッセージではスコープ名を示し、所有アプリによる権限付与とアプリ登録を案内する。
  - upstream は当初このスコープを共有セッションに加えたが、同意不足ですべての検索元が壊れることが判明し、専用セッションに移行した。本計画は最初から修正後の設計を採用する。
  - Embedded だけを使う場合に `Files.Read.All` / `Sites.Read.All` は加えない。テナントでの確認で必要と判明するまでこの扱いとする。
- **コマンド**:
  - `/embedded <自然文のクエリ>` は `/all` に含めない。
  - 有効条件、検索元の選択、trim 後に 1〜1500 文字のクエリであることを、認証の前に検証する。
  - 件数は既存の `MaxResults` を 1〜25 に丸めて使う。connectors は現在の切り詰め動作を維持する。
- **検索元の選択**:
  - 検索元が 1 件なら自動で選び、チップで表示する。
  - 複数ある場合は、インラインのリストに表示名だけを出し、同じセッションで前回選んだものを初期選択にする。
  - Esc で選択を解除する。選択なしで送信しても通信しない。停止ボタンで実行中の要求を中止する。
- **要求**:
  - `POST /v1.0/copilot/retrieval` に、`dataSource: sharePointEmbedded`、`dataSourceConfiguration.sharePointEmbedded.containerTypeId`、`resourceMetadata: ["title"]`、`maximumNumberOfResults` を指定して送る。
  - このデータソースの Retrieval は preview で、従量課金である。
- **応答**:
  - 400 と 404 は、設定または preview の提供状況を確認するよう案内する。
  - 401 は再サインインする。
  - 403 は、確認すべき 5 つの前提条件を示す。所有アプリによる権限付与、ユーザーのアクセス権、discoverability、課金、semantic index である。
  - 429 は既存の再試行と Retry-After の処理に従う。
  - 「0 件」は、200 応答で `retrievalHits` が空の場合だけ表示する。他の検索元へのフォールバックはしない。
  - ヒットは最大の `relevanceScore` で並べ、スコアがないものは最後にする。
  - タイトルは metadata から取る。不透明な `webUrl` は解析しない。
- **キャッシュ**:
  - メモリのみのキャッシュを使う。キーはアカウント、クラウドとエンドポイント、container type、件数、クエリである。ワークスペースのキャッシュ スナップショットには決して入れない。
  - アカウント、認証、Embedded の設定が変わったとき、および Clear Cache で破棄する。
  - 要求ごとの世代番号で、古い応答を捨てる。
- **ピン留め**:
  - 共有ストアの source 値は `sharepoint-embedded` とし、schema のバージョンを 2 に上げる。
  - このバージョンはストアの全ファイルで共通なので、ピン留め、チャット履歴、ハンドオフのインデックスが一度リセットされる。移行はしない。
  - VS Code 版はまだ共有ストアを使っていないため、バージョンを上げても影響しない。
  - 読み取り側は、ハイフンを含む値を Embedded の検索元へ明示的に対応付ける。
  - metadata のキーは upstream に合わせる。`sourceName`、`containerTypeId`、`extracts`、および秘密度ラベルの表示名と ID である。識別キーには container type を含める。
- **グラウンディング**:
  - ピン留めした Embedded のテキストは、既存の予算の範囲でチャットの `additionalContext` に渡し、Ask プロンプトとハンドオフ文書にも含める。
  - Work IQ には決して送らず、ファイル参照にも変換しない。

### ツールウィンドウと Markdown

- **レイアウト**:
  - 単一列のタブを `SelectedTabIndex` にバインドする。検索すると検索結果タブに、チャットを送信するとチャットタブに切り替える。
  - 残すべき状態は ViewModel に持つ。アクティブでないタブには新着件数を表示する。
  - ヘッダーは小さくまとめ、操作説明は空のときとエラー時だけ表示する。
  - 320px の幅でも横スクロールを出さない。
- **入力欄**:
  - 複数行のテキストボックスとし、Enter の KeyBinding は 1 つだけにする。`ConfirmQueryInputCommand` が候補の確定か送信かを振り分ける。Shift+Enter で改行する。
  - Up/Down/Tab/Esc は、候補または検索元の選択を表示している間だけ取り込む。
  - IME の変換中に送信してはならない。
- **結果カード**:
  - 各カードには、タイトル、検索元バッジ（Embedded は Preview 付き）、秘密度ラベル、要約と、プレビュー・ピン留め・開くの操作を表示する。
  - プレビューは全抽出文を選択可能なテキストで表示し、コピーもできる。開くは `ExternalUrlSafety` を通過した URL に限る。
- **Markdown**:
  - HTML を無効にした Markdig を使う。net8 の拡張機能だけに置く。
  - ブロックの種類: 見出し 1〜3、段落、入れ子のリスト、引用、コードブロック、区切り線、および列をそろえた等幅テキストで表示するパイプ表。
  - リンクは、各回答の下に検証済みの https ボタンとして並べる。画像は代替テキストだけを残す。
  - ストリーミング中はブロックをその場で更新する。コピーとエディターへの挿入には元の回答を使う。
- **文字選択**: ブロックには表示専用の読み取り専用テキストボックスのスタイルを使う。content host が ScrollViewer ではないのでホイールのスクロールが効き、`IsTabStop` は false にする。

### Options

- SharePoint Embedded ページは、net48 パッケージで `UIElementDialogPage` を使って表示する。このパッケージに `UseWPF` を追加する。
  - 有効化チェックボックス、前提条件の説明、追加・編集・削除ができる検索元の一覧、項目ごとの検証を備える。
  - 検証に失敗すると Apply を止める。Cancel は保存済みの値を再読み込みする。
- pkgdef のパッチでは、ページのキーごとに表示名を設定し、両ページとも `IsInUnifiedSettings=0` を維持する。
- General ページは、ローカライズ属性とわかりやすい分類に移行し、自分の担当フィールドだけを保存する。

### 開発用 MCP と文書

- **MCP の設定**:
  - VS Code、Claude Code、Copilot CLI、Codex 向けの upstream の設定を移植する。公式 SPE MCP を固定バージョンの読み取り専用モードで起動する。
  - 対象クライアントに Visual Studio を加える。Visual Studio がルートの `.mcp.json` をどう読むか、`SPE_DATA_DIR` の `~/` を展開するか、どの状態ディレクトリを使うかを検証する。必要なら、生成した追跡しない `.vs/mcp.json` に切り替える。
  - 状態ディレクトリは `.gitignore` でガードする。MCP のファイルはすべて VSIX から除外する。
- **文書**:
  - 次の前提条件を文書化する: 利用者自身の ClientId に対する所有アプリからの container type 権限付与、ユーザーのアクセス権、content discoverability、従量課金、semantic index、Global のみ、preview であること。
  - Microsoft 所有の Loop が対象外であること、`.contextrelay` を Git に含めないこと、schema v2 によるリセット、検証中はリリース版の拡張機能を無効にすること（設定と共有ストアは Experimental Instance と共有される）も記載する。
  - Work IQ REST/A2A の評価を記録し、プロバイダーは追加しない。

## 実装フェーズ

1. 設計文書と ADR を更新し、実装前に差分の承認を得る（[Issue #224](https://github.com/kkamegawa/ContextRelayVS/issues/224)）。
2. 検索、認証スコープ、キャッシュ、ピン留め、グラウンディングを実装する（[Issue #225](https://github.com/kkamegawa/ContextRelayVS/issues/225)）。
3. ツールウィンドウをタブ、入力欄、プレビュー、Markdown で再設計する（[Issue #226](https://github.com/kkamegawa/ContextRelayVS/issues/226)）。
4. Embedded の Options ページと安全な設定更新を追加する（[Issue #227](https://github.com/kkamegawa/ContextRelayVS/issues/227)）。
5. 開発用 MCP を設定し、セットアップ文書を更新して、総合検証を行う（[Issue #228](https://github.com/kkamegawa/ContextRelayVS/issues/228)）。

## 検証

- **単体・回帰テスト**:
  - 要求の形式と事前検証。
  - 検索元の選択、キャンセル、0 件とスコアなしの結果、400/401/403/404/429。
  - Embedded の専用トークン（Embedded の同意がなくても他の検索元が動くこと）と、その失敗時のメッセージ。
  - 破棄、応答順序の逆転、キャッシュの分離と非永続化。
  - 設定の同時更新、schema v2 の往復、識別キー、グラウンディングの送信先。
  - Markdown のブロック、リンク、HTML、画像、閉じていないフェンス、ストリーミング。
- **ビルドとパッケージ**: Release ビルド、全テスト、静的チェック、Markdig を含む依存関係の監査、差分確認、VSIX の検査（Options の 2 ページ、MCP ファイルの除外、Markdig が net8 の拡張機能だけにあること）。
- **Experimental Instance のスクリーンショット**: Visual Studio 2022 と 2026 で、ツールウィンドウと Options ページの両方について確認する。
  - 320px と広幅、英語と日本語。
  - Light、Dark、Blue、High Contrast と、テーマの切り替え。
  - キーボード操作、文字選択、フォーカス表示、ホイールのスクロール、長い回答での Tab 移動。
- **MCP**: プロトコルの確認と、Visual Studio を含む実クライアントでの接続を分けて記録する。
- **テナント**: 実際の検索、権限による絞り込み、課金、Files 系スコープの要否は承認済みの環境で確認するか、`not-run` と記録する。

## 参考資料

- [Add Microsoft 365 Copilot and agent experiences (SharePoint Embedded)](https://learn.microsoft.com/en-us/sharepoint/dev/embedded/build/agent-experiences)
- [Retrieve grounding data (Copilot Retrieval API)](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/ai-services/retrieval/copilotroot-retrieval)
- [Use MCP servers in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/ide/mcp-servers)
- [Work IQ REST overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/rest/overview)
- [vsextensionforcodex](https://github.com/kkamegawa/vsextensionforcodex)
