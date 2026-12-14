---
title: "レッスン4 - カスタム指示"
description: "リポジトリのカスタム指示とパス別指示ファイルを使って、Copilot CLIのコード生成を調整します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLIは、リポジトリとタスクに関するコンテキストを指示ファイルから取得できます。指示ファイルを使うと、コーディング規約、ドキュメント標準、テスト方針を再利用できます。

このレッスンでは、次のことを行います。

- `.github/copilot-instructions.md` と `*.instructions.md` を確認する。
- リポジトリ全体の新しいコーディング標準を追加する。
- 指示を追加する前後で生成結果を比較する。

## 指示ファイルの種類

- `.github/copilot-instructions.md` はリポジトリ全体の指示です。
- `.github/instructions/*.instructions.md` は特定のファイル形式やタスク向けの指示です。

Copilot CLIは、リポジトリレベルの指示とパス別の指示の両方を使用できます。

## プロジェクトの指示を確認する

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクト構造、コーディング規約、スクリプトに関する指示を確認します。
3. `.github/instructions` フォルダーでAstro、Drizzle、テストの指示を確認します。

## 新しい標準を追加する

`.github/copilot-instructions.md` の **Code formatting requirements** セクションに、次の標準を追加します。

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

## 結果を確認する

指示を更新したら、同じプロンプトを再送信し、提案されたコードにTSDocコメントとファイルヘッダーが含まれるか確認します。

> [!CAUTION]
> Copilotは確率的に動作します。完全な一致ではなく、指示に沿って改善される傾向を確認してください。

## まとめと次のステップ

カスタム指示とパス別指示を使って、Copilot CLIのコード生成を調整しました。次は[エージェントスキル][next-lesson]を確認します。

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
