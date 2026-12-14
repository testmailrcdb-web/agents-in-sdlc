---
title: "演習0：前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Codeの演習を始める前に、Tailspin Toysリポジトリのコピーを作成し、[codespace][codespaces]を起動して、GitHub Copilot Chatがエディターで利用できることを確認します。

## ラボリポジトリをセットアップする

1. 新しいブラウザーウィンドウで[Tailspin Toysテンプレート][tailspin-template]を開きます。
2. **Use this template** を選択し、自分のリポジトリを作成します。
3. イベント主催者の指示がある場合はその指示に従います。

    ![リポジトリテンプレートの設定](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリパスをメモします。

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub Issueのバックログも作成されます。このワークショップではそれらのIssueを利用します。

## codespaceを作成する

1. 新しく作成したリポジトリで緑色の **Code** ボタンを選択します。
2. **Codespaces** タブを選択し、**+** ボタンで新しいCodespaceを作成します。

    ![Codespace作成ボタン](../../../_images/ex0-code-button.png)

このワークショップはcodespaceまたはローカルの[開発コンテナー][dev-containers]で実行できます。

## Copilot Chatとエージェントモードを確認する

GitHub Copilot Chat拡張機能がcodespaceまたはVS Codeにインストールされていることを確認します。

1. Codespaceを開きます。
2. エディター右側にCopilot Chatが表示されていない場合は、上部の **Copilot Chat** アイコンを選択します。
3. 「Hello world」などのメッセージを送信し、Copilot Chatが応答することを確認します。
4. サインインを求められた場合は、GitHubアカウントで認証します。

## まとめ

ラボリポジトリとcodespaceを準備し、Copilot Chatが利用可能になりました。

## 次のステップ

[演習1：カスタム指示][next-lesson]へ進みます。

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[next-lesson]: ../1-custom-instructions/
