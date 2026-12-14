---
title: "演習0：前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agentの演習を始める前に、必要な環境を準備します。Tailspin Toysリポジトリのコピーを作成し、指示ファイルを編集し、cloud agentが生成した作業をレビューできる[codespace][codespaces]を起動します。

## ラボリポジトリをセットアップする

作成するコード用のリポジトリを準備するため、[テンプレート][template-repository]からインスタンスを作成します。

1. 新しいブラウザーウィンドウで[Tailspin Toysテンプレート][tailspin-template]を開きます。
2. ラボリポジトリページで **Use this template** を選択し、自分のリポジトリのコピーを作成します。続いて **Create a new repository** を選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHubまたはMicrosoft主催のイベントに参加している場合は、メンターの指示に従います。それ以外の場合は、GitHub Copilotにアクセスできる組織にリポジトリを作成します。

    ![リポジトリテンプレートの設定](../../../_images/ex0-repository-settings.png)

4. 後で使用するリポジトリパス（**organization-or-user-name/repository-name**）をメモします。

## codespaceを作成する

次に、演習を完了するためのcodespaceを作成します。

[GitHub Codespaces][codespaces]は、ブラウザー上でコードの作成、実行、デバッグを行えるクラウド開発環境です。

1. 新しく作成したリポジトリへ移動します。
2. 緑色の **Code** ボタンを選択します。
3. **Codespaces** タブを選択し、**+** ボタンで新しいCodespaceを作成します。

    ![Codespace作成ボタン](../../../_images/ex0-code-button.png)

> [!CAUTION]
> 後の演習でこのcodespaceを使用します。今はブラウザーのタブを開いたままにしてください。

> [!NOTE]
> このワークショップはcodespaceまたはローカルの[開発コンテナー][dev-containers]で実行できます。どちらにも必要な前提条件が含まれています。

## まとめ

ラボリポジトリとcodespaceを準備し、Copilot cloud agentと作業する準備が整いました。

## 次のステップ

cloud agentが利用するカスタム指示を追加します。[演習1：カスタム指示][next-lesson]へ進みます。

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[next-lesson]: ../1-custom-instructions/
