---
title: "演習2 - Copilotエージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの更新では、多くの場合、複数のファイルを変更し、テストを実行し、エラーを修正する必要があります。Copilotエージェントモードは、既存プロジェクトを調査し、必要な更新を行い、テストやタスクを実行し、発見した問題を修正しながら自律的に作業できます。

この演習では、次のことを学びます。

- エージェントモードがプロジェクトを調査し、関連ファイルを特定し、調整された変更を行う方法
- UI、データ層、テストにわたって新機能を実装する方法
- コードベースへマージする前に、生成された変更とテストをレビューする方法

## シナリオ

ゲーム数が増えるため、ユーザーがカテゴリや出版社で絞り込める機能を追加します。前の演習で出版社ヘルパーを追加したため、残りのデータ層、UI、テストをエージェントモードで完成させます。

## Tailspin Toysサイトを起動する

1. 前の演習から `main` に戻り、新しいブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

2. 次のコマンドでサイトを起動します。

   ```bash
   npm run dev
   ```

3. AstroサーバーのURLを確認し、ブラウザーで開きます。

> [!NOTE]
> Codespaceでは、localhostへのリンクがプライベートトンネルのURLへリダイレクトされる場合があります。

## バックログをCopilotで確認する

Copilot Chatで **Agent** モードを選択し、次のプロンプトを送信します。

```plaintext
Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
```

一覧からフィルター機能に関連するIssueを確認します。

## フィルター機能を実装する

フィルター機能には、次の更新が必要です。

- データ層（`src/lib/`）のフィルター処理を追加または改善する。
- フィルター動作のテストを追加または更新する。
- ゲーム一覧ページにフィルターUIを追加する。

1. Copilot Chatで **New Chat** を選択するか、現在の会話を続けます。
2. **Add Context**、**Instructions**、**ui** を選択し、UI指示ファイルを追加します。
3. エージェントモードと利用可能なモデルを確認します。
4. 次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Copilotが関連ファイルを特定し、変更を適用し、テストを実行する様子を確認します。
6. 提案された変更をレビューし、問題がなければ **Keep** を選択します。

> [!CAUTION]
> CopilotやAIツールが生成したコードは、必ずレビューしてください。

## まとめと次のステップ

エージェントモードを使って、Tailspin Toysサイトにフィルター機能を追加しました。次は[Playwright MCPサーバーで機能をテスト][next-lesson]し、プルリクエストを作成します。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
