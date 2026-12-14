---
title: "演習5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

エージェントモードでは、Copilotがコードベースを調査し、変更を提案し、ファイルを編集し、コマンドを実行します。Copilot Chatでは、ツール呼び出しやファイル編集をリアルタイムで確認し、各差分を承認または却下し、フォローアップで作業を調整できます。

この演習では、次のことを行います。

- アクセシビリティエージェントの作業をリアルタイムで監視する。
- 提案されたファイル編集を確認・承認する。
- セッションを継続し、ライトモード切り替えを追加する。

## Copilotの進捗を監視する

Copilot Chatでは、エージェントが調査したファイル、実行したコマンド、提案した編集を確認できます。

1. 演習4のCopilot Chatセッションへ戻ります。
2. エージェントの作業中にツール呼び出しとファイル編集を確認します。
3. 差分が表示されたら、**Keep**で変更を承認するか、**Undo**で変更を取り消します。
4. **Files changed** インジケーターで変更対象の一覧を確認します。

> [!NOTE]
> ターミナルコマンドなどのツール呼び出しには権限確認が表示される場合があります。実行しても安全なコマンドのみ許可してください。

## ライトモードを追加する

高コントラストモードの実装後、同じ会話を継続してライトモード切り替えを追加します。

次のフォローアッププロンプトを送信します。

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

エージェントは既存の変更を確認し、ライトモードの追加を提案します。各差分を確認して **Keep** または **Undo** を選択します。

> [!TIP]
> 新しい会話を開始するより、フォローアッププロンプトで調整を依頼した方が効率的です。

## 作業結果をレビューする

コミット前に、エージェントが変更したファイルを確認します。

1. VS Codeの **Source Control** ビューを開きます。
2. 変更されたAstroコンポーネント、スタイル、テストを確認します。
3. 差分を開き、ARIA属性、キーボードナビゲーション、セマンティックHTML、localStorageを確認します。
4. 問題がなければステージしてコミットし、次のレッスンへ進みます。

## まとめと次のステップ

進行中のエージェントセッションを監視し、フォローアップで作業を改善する方法を確認しました。次は[Copilotの作業を反復改善][next-lesson]します。

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
