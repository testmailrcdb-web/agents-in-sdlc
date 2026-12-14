---
title: "レッスン3 - PlanモードとAutopilotモードでコードを生成する"
description: "Copilot CLIのPlanモードとAutopilotモードを使い、フィルター機能を計画、実装、検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLIには、タスクをどのように進めるかを制御するモードがあります。このレッスンでは、実装前に計画を確認できるPlanモードと、承認済みの計画を作業の完了まで実行するAutopilotモードを使用します。

## このレッスンで学ぶこと

- 実装前にPlanモードで計画を確認する方法
- 実装中にモードを切り替える方法
- テストとコードレビューで変更を検証する方法
- プルリクエストでフィルター機能をマージする方法

## バックログを確認する

Copilot CLIでバックログのIssueを確認し、フィルター機能に対応するIssueを選びます。

```plaintext
Show me the issues in this repository and help me identify the filtering by category and publisher issue.
```

## Planモードで計画する

Copilot CLIで `/plan` または `--plan` を使い、実装計画を生成します。計画には、変更対象のファイル、テスト、レビュー手順を含めます。

計画を確認する際は、次の点を確認します。

- データ層、UI、テストに必要な変更が含まれているか。
- 既存の指示ファイルを使用するか。
- 意図しないファイル変更が計画に含まれていないか。

計画を承認する前に、必要な修正を依頼できます。

## Autopilotモードで実装する

承認した計画をCopilotに実行させます。エージェントがファイルを編集し、テストを実行し、エラーを修正する間、ツールの利用状況と差分を確認します。

> [!NOTE]
> Copilotは確率的に動作するため、生成されるコードや変更されたファイルは例と異なる場合があります。実装内容ではなく要件と動作をレビューしてください。

## テストとレビュー

1. フィルター処理とUIの変更を確認します。
2. 関連テストを実行し、成功することを確認します。
3. `/diff`で変更されたファイルを確認します。
4. 問題があればCopilotに修正を依頼します。
5. 準備ができたらプルリクエストを作成します。

## まとめと次のステップ

Planモードで実装計画をレビューし、Autopilotモードでフィルター機能を実装しました。次は[Playwright MCPサーバー][next-lesson]を使ってブラウザー上の動作を確認します。

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../6-mcp-playwright/
