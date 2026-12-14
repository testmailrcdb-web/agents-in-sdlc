---
title: "演習3 - Playwright MCPサーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン：エージェントモード][previous-lesson] · [次のレッスン：カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を作成しました。プルリクエストを開く前に、ブラウザーで動作を確認します。**Playwright MCPサーバー**を接続すると、Copilotが実ブラウザーを操作して機能をテストできます。

この演習では、次のことを行います。

- Model Context Protocol（MCP）とMCPサーバーがCopilotのツールを拡張する仕組みを学ぶ。
- Playwright MCPサーバーをワークスペースに追加する。
- Copilotにブラウザーでフィルター機能をテストさせる。
- ブランチを公開してプルリクエストを作成する。

## Model Context Protocol（MCP）とは

エージェントモードは、エディター外のツールやサービスに接続するとさらに強力になります。MCPは、Copilotが外部ツールと通信するための標準的な方法です。

![エージェントモードの内部構造と、MCPサーバーやVS Code拡張機能から提供されるコンテキスト、LLM、ツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)は、AIエージェントが外部ツールと通信するための方法を提供します。MCPを使うと、エージェントは最新情報へアクセスし、ツールを使って操作を実行できます。

代表的なMCPサーバーには次があります。

- **[GitHub MCPサーバー](https://github.com/github/github-mcp-server)**：GitHubリポジトリ、Issue、プルリクエストを管理するAPIへのアクセスを提供します。
- **[Playwright MCPサーバー](https://github.com/microsoft/playwright-mcp)**：Playwrightによるブラウザー操作機能を提供します。

> [!CAUTION]
> セキュリティのため、MCPサーバーは依存関係と同じように扱ってください。使用前にソースコードを確認し、公開元とセキュリティへの影響を評価してください。

## MCP構成を確認する

`.vscode/mcp.json` は、このVS Codeワークスペースで利用可能なMCPサーバーを設定します。

1. `.vscode/mcp.json` を開きます。
2. 次のような `github` サーバーが設定済みであることを確認します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この設定により、前の演習でCopilotがバックログのIssueを読み取れました。

## Playwright MCPサーバーを追加する

1. `.vscode/mcp.json` に `playwright` エントリを追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

`playwright` はローカルサーバーで、VS Codeは `npx @playwright/mcp@latest` を実行して起動します。`--headless` はブラウザーを画面に表示せず、codespace内で実行するために使用します。

## サーバーを起動して信頼する

1. `.vscode/mcp.json` の `playwright` エントリ上部に表示される **Start** を選択します。
2. 信頼の確認が表示されたら、構成を確認して信頼します。

サーバーは、Copilotがツールを必要とした際に自動的に起動することもできます。

## フィルター機能をテストする

Playwright MCPサーバーを使うと、エージェントがブラウザーを開き、フィルターを適用し、結果を確認できます。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

> [!NOTE]
> テストにはアプリが `http://localhost:4321` で実行されている必要があります。

## ブランチを公開してプルリクエストを作成する

1. Codespaceの **Source Control** パネルで変更を確認します。
2. **+** アイコンで変更をステージします。
3. コミットメモを生成し、**Publish** を選択してブランチを公開します。
4. Copilot Chatでフィルター用Issueに関連付けられたプルリクエストを作成します。

## まとめと次のステップ

MCPサーバーを追加し、ブラウザーでフィルター機能をテストし、プルリクエストを作成しました。次は[カスタムエージェントを作成][next-lesson]し、アクセシビリティレビューなどの専用タスクを効率化します。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
