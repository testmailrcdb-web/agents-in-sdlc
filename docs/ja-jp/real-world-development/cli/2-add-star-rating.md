---
title: "レッスン2 - 星評価を追加する"
description: "Copilot CLIを使ってゲームカードを小さく変更し、転送ブラウザーで確認して最初のプルリクエストをマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLIをインストールして会話を試したら、最初の変更を行います。データには星評価がありますが、ホームページのゲームカードには表示されていません。エージェントに表示を追加し、変更をレビューし、最初のプルリクエストをマージします。

このレッスンでは、次のことを行います。

- 機能ブランチでCopilotとの会話を開始する。
- エージェントに小さな変更を依頼する。
- `/diff`で変更をレビューする。
- アプリを起動して転送ブラウザーで確認する。
- プルリクエストを作成してマージする。

## シナリオ

各ゲームには星評価があり、詳細ページには表示されています。ホームページのカードにはタイトル、カテゴリ、出版社、説明しか表示されていません。この演習では、既存の評価を各カードに表示します。

## 会話を開始して変更を依頼する

1. Codespaceへ戻り、ターミナルを開きます。
2. 次のコマンドでCopilotを起動します。

   ```bash
   copilot --yolo
   ```

3. `/new` コマンドで新しいセッションを開始します。
4. 次のプロンプトを送信します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## 差分をレビューする

AI生成の変更は、たとえ小さくてもマージ前にレビューします。

1. `/diff` を実行し、変更されたファイルを確認します。
2. 評価がある場合は数値、`starRating` が `null` の場合は `No rating yet` が表示されることを確認します。
3. テストが両方の状態をカバーすることを確認します。
4. チェックの失敗があれば修正を依頼します。

## 変更を確認する

1. Copilotにアプリの起動を依頼します。
2. Codespacesがポート `4321` を利用可能にしたら、**Open in Browser** を選択します。
3. ゲームカードに評価が表示されることを確認します。
4. Copilotにサーバーの停止を依頼します。

## 最初のプルリクエストを作成してマージする

1. デフォルトエージェントに変更のコミットを依頼します。
2. `/pr create` を実行します。
3. 表示されたPR URLを開いて変更とチェックを確認します。
4. 準備ができたら **Merge pull request** を選択します。
5. Codespaceへ戻り、`/exit`でCopilot CLIを終了します。

## まとめと次のステップ

GitHub Copilot CLIを使って最初の変更を実装し、レビューし、マージしました。次は[フィルターIssueからPlanモードとAutopilotモードを使って][next-lesson]、より大きな機能を作成します。

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
