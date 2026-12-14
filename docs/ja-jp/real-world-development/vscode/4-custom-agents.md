---
title: "演習4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

[カスタムエージェント][custom-agents-concept]を使うと、特定のタスクやドメインに合わせた専門AIアシスタントを作成できます。リポジトリの `.github/agents` フォルダーにMarkdownファイルを定義し、アクセシビリティ、セキュリティ、テストなどの指示をチームで共有できます。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダーまたは `~/.copilot/agents` にあるMarkdownファイルで定義します。ファイルには少なくとも `name` と `description` を持つYAMLフロントマターを含め、その後にエージェントの動作を記述します。

> [!NOTE]
> カスタムエージェントの正しい作成方法は一つではありません。環境とシナリオに合う指示を試しながら改善してください。

## シナリオ

Tailspin Toysは、視覚能力や好みに関係なく、すべてのユーザーが利用できるアクセシブルなサービスを目指しています。コントラスト不足によりダークテーマが読みにくいというフィードバックを受け、高コントラストモードをオン・オフできる機能を追加します。

この演習では、次のことを行います。

- 既存のアクセシビリティカスタムエージェントを確認する。
- Copilot Chatでアクセシビリティエージェントを使用して高コントラストモードを実装する。

## アクセシビリティカスタムエージェントを確認する

1. Codespaceを開き、アクセシビリティ作業用の新しいブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. `.github/agents/accessibility.md` を開きます。
3. `name` と `description` を含むフロントマターを確認します。
4. アクセシブルなWebサイトを生成するための責務、ベストプラクティス、HTML・CSS・JavaScriptの例、よくある落とし穴を確認します。

> [!CAUTION]
> カスタムエージェントに必要なフロントマターである `name` と `description` を削除しないでください。

## Copilot Chatでカスタムエージェントを使用する

VS Codeは `.github/agents` に定義されたカスタムエージェントをCopilot Chatのエージェント一覧に表示します。

1. Copilot Chatパネルを開きます。
2. エージェント一覧から **Accessibility agent** を選択します。
3. 次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. エージェントがコードベースを調査し、変更を提案して適用する様子を確認します。
5. **Files changed** インジケーターを使って、変更対象を確認します。

## まとめと次のステップ

カスタムエージェントを使ってアクセシビリティ機能を実装する方法を確認しました。次は[エージェントの作業を監視・操作][next-lesson]し、ライトモード切り替えを追加します。

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
