---
title: "レッスン6 - Playwright MCPでブラウザーをテストする"
description: "Playwright MCPサーバーをCopilot CLIに接続し、ブラウザーでフィルター機能をテストします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Playwright MCPサーバーを使うと、Copilot CLIがブラウザーを操作してフィルター機能をテストできます。

## MCPサーバーを確認する

Copilot CLIで `/mcp` を実行し、利用可能なMCPサーバーとツールを確認します。必要に応じてワークスペースのMCP構成を確認します。

> [!CAUTION]
> MCPサーバーは依存関係と同じように扱い、使用前にソースコードと権限を確認してください。

## Playwright MCPサーバーを追加する

Copilot CLIからブラウザー操作に必要なPlaywright MCPサーバーを接続します。サーバーが起動し、ツールが利用可能になったことを `/mcp` またはセッションのツール一覧で確認します。

## フィルター機能をテストする

アプリを起動し、次のプロンプトを送信します。

```plaintext
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature. Apply category and publisher filters, combine them, and report what you observe.
```

エージェントがブラウザーを操作し、各フィルターの結果を報告します。Issueの受け入れ基準と照らして確認し、問題があれば修正を依頼します。

## まとめと次のステップ

Playwright MCPサーバーを使ってブラウザー上のフィルター機能を検証しました。次は[QAエージェント][next-lesson]を使ってアクセシビリティや品質をレビューします。

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
