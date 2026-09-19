# ContextRelayVS Issue 184 ドキュメント追補

日付: 2026-09-19

Issue: [#184](https://github.com/kkamegawa/ContextRelayVS/issues/184)

プルリクエスト: [#185](https://github.com/kkamegawa/ContextRelayVS/pull/185)

設計プラン: [Issue 184: VS Code版に ask・添付・ストリーミング仕様を合わせる](issue-184-ask-attachments-streaming-parity_ja)

English: [English version](issue-184-chat-documentation-followup)

## 概要

Issue 184 の実装では `/ask` とスラッシュコマンドなしのチャットの両方で要求コンテキストの組み立て方を変更しましたが、リポジトリの文書は `/ask` 側しか記載していませんでした。本プランはその差分を埋め、README と `docs/` を実装に一致させます。

## 調査結果

既に記載済み:

- `/ask` の明示的コンテキスト規則 (ピン留めスニペット、保留中の添付、`#file` メンション、アクティブ エディター) と、コンテキストが無い場合の拒否。
- Chat 設定 3 種 (`ChatMaxAttachedFiles`、`ChatAttachActiveEditor`、`ChatStreamResponses`) の既定値と互換性。
- 添付上限が通常のチャットと `/ask` に適用されること、および継続取得が手動のみであること。

未記載または旧仕様:

1. スラッシュコマンドなしのチャットが「暗黙的な検索コンテキストを付けない」とだけ記述され、保留添付やアクティブ エディター添付、コンテキスト無しでも実行できることが未記載。`README_ja.md` には項目自体が無し。
2. README のスラッシュコマンド表の `/ask` 行が「ピン留めスニペットを送る」のまま。
3. グラウンディング指示文と、グラウンディング時の `webContext.isWebEnabled = false` がどの文書にも未記載。
4. ツールウィンドウの `+` ボタンが `#file` メンション挿入から添付チップの保留に変わった点と、新規の `Attach File to Chat` コマンドが README 未記載。
5. ストリーミング表示と `停止` 操作が E2E チェックリストにしか登場しない。
6. Options の設定数が 18 プロパティ / 5 カテゴリのままで、Chat と Privacy カテゴリが欠落。

## 変更内容

| 対象 | 変更 |
|---|---|
| `README.md`、`README_ja.md` | 通常チャットの項目を書き換え、`/ask` の表行を修正し、添付の順序・アクティブ エディター・グラウンディング・ストリーミングを扱う節を追加。`README_ja.md` には通常チャットの項目を新設。 |
| `docs/plan.md`、`docs/plan_ja.md` | 8.1 節をチャット共通のコンテキスト規約へ拡張し、添付選択順、保存済みと選択範囲のアクティブ エディター読み取り、Web 無効化を伴うグラウンディング、停止と手動継続のライフサイクルを記載。 |
| `docs/adr.md` | グラウンディング指示文の付加と、グラウンディング時の Copilot Web コンテキスト無効化を決定として記録。 |
| `docs/e2e_checklist.md` | `Attach File to Chat` コマンドと、コンテキスト有り・無しの通常チャットの確認を追加。 |
| `docs/IMPLEMENTATION_SUMMARY.md`、`docs/RELEASE_NOTES.md`、`docs/validation-guide.md`、`docs/DEPLOYMENT.md` | 設定一覧を 27 プロパティ / 7 カテゴリに修正し、`settings.json` サンプルに Chat と Privacy のキーを追加。 |

## 文書化した挙動

- 通常のチャットと `/ask` は同じコンテキスト選択を使います。`#file` メンション、保留中の添付、アクティブ エディターの順に、正規化パスで重複を除き、`ChatMaxAttachedFiles` で打ち切ります。`/workiq` は従来のメンション上限を維持します。
- アクティブ エディターは保存済み内容のみを読み、選択範囲がある場合はその行だけを添付します。
- 明示的コンテキストを含む要求にはグラウンディング指示文を付加し、Copilot の Web コンテキストを無効化します。明示的コンテキストが無い要求はそのまま送信します。
- `/ask` は明示的コンテキストが無い場合、API 要求を送る前に拒否します。通常のチャットはいずれの場合でも実行されます。
- 添付は送信した要求が占有するため、応答生成中に追加したファイルは次の要求用に残ります。`停止` は生成をキャンセルし、自動継続は行いません。

## 検証

- README と `docs/` に「ピン留めのみ」という旧記述が残っていないことを確認します。
- 記載した UI 文言がリソース文字列と一致すること (日本語の `停止` ボタン、`チャットにファイルを添付` メニューを含む) を確認します。
- 記載した設定名と既定値が `ContextRelaySettingsSnapshot` および Options ページと一致することを確認します。
- 変更は文書のみですが、ブランチが壊れていないことの確認としてソリューションを 1 回ビルドします。
