---
title: "演習1 - カスタム指示（cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン：前提条件][previous-lesson] · [次のレッスン：Copilot cloud agent →][next-lesson]

生成AIで作業する際は、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilotが知るべき背景情報がある場合は、そのコンテキストを利用できるようにします。[指示ファイル][instruction-files]を使うと、Copilotに何をするかだけでなく、どのように行うかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス別の指示ファイルを通して、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント規約がCopilotに届く仕組みを確認する。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加する。

> [!NOTE]
> VS CodeとCLIの演習とは異なり、この演習では変更前後の比較プロンプトを実行しません。Copilot cloud agentはGitHub Issue上で非同期に動作するため、リアルタイムの並行比較は行えません。

## 指示ファイル

### シナリオ

Tailspin Toysでは、開発手順に関するガイドラインと要件があります。

- データ層では常に単体テストを使用します。
- UIはダークモードでモダンな外観にします。
- コードにはTSDocコメントとしてドキュメントを追加します。
- 各ファイルの先頭には、ファイルの目的を説明するコメントブロックを追加します。

指示ファイルを使うことで、これらの実践に沿った作業をCopilotに行わせます。

## プロジェクトの指示ファイルを確認する

リポジトリに含まれる指示ファイルを確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure**などのセクションを確認します。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle、テストなどの指示ファイルを確認します。
4. `.github/instructions/unit-tests.instructions.md` の `applyTo` フィールドとテスト固有の指示を確認します。
5. `.github/instructions/drizzle.instructions.md` の下部にある、他の指示ファイルへのリンクを確認します。

> [!NOTE]
> `.github/copilot-instructions.md` の **Code formatting requirements** セクションでは、インコードドキュメントがまだ必須になっていません。次の手順でTSDocコメントとファイルコメントヘッダーを追加します。

## リポジトリ標準を追加する

プロジェクト全体のルールとして、TSDocコメントとファイルレベルのコメントヘッダーをコードに記載することを追加します。後ほど割り当てるIssueでcloud agentがこの指示を読み取ります。

1. `.github/copilot-instructions.md` を再度開きます。
2. **Code formatting requirements** セクションを探します。
3. 既存の標準の直下に、次のMarkdownを追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

## 指示の更新をコミット、プッシュ、マージする

cloud agentはIssueの対象ブランチから指示ファイルを読み取ります。次の演習でcloud agentにIssueを割り当てる前に、変更を `main` に反映してください。

1. 次のコマンドで変更をコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。
3. github.comでプルリクエストを作成し、`main` にマージします。

## まとめと次のステップ

指示ファイルのコンテキストとリポジトリ全体の標準を確認し、`.github/copilot-instructions.md` を更新しました。この標準は、以降のcloud agent演習で生成されるプルリクエストに反映されます。

次に、[最初のIssueをCopilot cloud agentに割り当てます][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
