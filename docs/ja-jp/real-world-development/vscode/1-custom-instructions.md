---
title: "演習1 - カスタム指示（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン：前提条件][previous-lesson] · [次のレッスン：エージェントモード →][next-lesson]

生成AIで作業する際は、コンテキストが重要です。[instruction files][instruction-files]を使うと、リポジトリの規約、コーディングガイドライン、ドキュメント標準をCopilotに伝えられます。

この演習では、次のことを行います。

- リポジトリ全体とパス別のカスタム指示を確認する。
- `.github/copilot-instructions.md` にTSDocとファイルヘッダーの標準を追加する。
- 標準を追加する前後で、生成されるコードの違いを確認する。

## 指示ファイル

Tailspin Toysでは、次のような開発ガイドラインがあります。

- データ層には常に単体テストを含めます。
- UIはダークモードでモダンな外観にします。
- コードにはTSDocコメントを含めます。
- 各ファイルの先頭に目的を説明するコメントブロックを追加します。

指示ファイルを使うと、Copilotがこれらの方針に沿った提案を行いやすくなります。

> [!NOTE]
> IDEで作業する場合、指示ファイルはCopilot Chatのコード生成に使用されます。コード補完や次の編集候補には使用されない場合があります。

## プロジェクトの指示ファイルを確認する

1. `.github/copilot-instructions.md` を開きます。
2. **Agent notes**、**Code standards**、**Scripts**、**Repository Structure**などを確認します。
3. `.github/instructions` フォルダーでAstro、Drizzle、テストの指示ファイルを確認します。
4. `.github/instructions/unit-tests.instructions.md` の `applyTo` とテスト固有のガイドラインを確認します。

## ブランチを作成する

1. Codespaceのターミナルを開きます。
2. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 現在の指示でCopilotを試す

新しい標準を追加する前に、現在の指示を使って動作を確認します。

1. `src/lib/publishers.ts` を開きます。
2. Copilot Chatで **Agent** モードを選択します。
3. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたヘルパーとテストを確認します。TSDocコメントとファイルヘッダーがないことを確認します。

> [!CAUTION]
> Copilotは確率的に動作するため、標準がなくてもコメントが追加される場合があります。重要なのは、指示を更新した後に提案が一貫して改善する傾向を確認することです。

## 新しいリポジトリ標準を追加する

`.github/copilot-instructions.md` を開き、**Code formatting requirements** セクションに次の行を追加します。

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

## プロンプトを再実行する

1. Copilot Chatで新しいチャットを開始します。
2. 同じプロンプトを再送信します。
3. 提案されたヘルパーにファイルヘッダーとTSDocコメントが追加されることを確認します。
4. 指示ファイルと変更をコミットし、ブランチをプッシュします。

## まとめと次のステップ

指示ファイルがCopilotのコード生成に与える影響を確認し、リポジトリ標準を追加しました。次は[エージェントモードで新機能を追加します][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
