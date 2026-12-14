---
title: "レッスン 12 - GitHub Pagesでサイトを公開する"
description: "GitHub Copilot appを使ってPagesワークフローを設定し、プルリクエストをレビューして公開中のSpace Quizを確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pagesを使ってSpace Quizを公開し、誰でも利用できるようにします。Copilotはワークフローの準備と公開作業を支援しますが、変更をレビューし、サイトが実際に公開されていることを確認するのはあなたの役割です。

このレッスンでは、次のことを行います。

- CopilotにGitHub Pagesの公開設定を依頼する
- ワークフローとプルリクエストをレビューする
- デプロイを確認し、公開されたサイトを検証する

## シナリオ

Space QuizはすでにGitHubリポジトリにありますが、簡単に試せる公開方法が必要です。GitHub Pagesを使えば、サーバーやランタイムを追加せずに、単一ファイルのサイトを公開できます。

## Copilotにデプロイの準備を依頼する

> [!WARNING]
> プルリクエストの作成によってコードがコミットまたはプッシュされる場合があります。次のプロンプトを送信する前に、承認設定と対象リポジトリを確認してください。**Approve all** を選択している場合は、個別の確認を求められない場合があります。

`space-quiz` のCopilot appセッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストをレビューする

1. READMEはリポジトリに存在しない場合にのみ追加されたことを確認します。
2. ワークフローのビルド、デプロイ手順、トリガー、権限を含むプルリクエストの変更をレビューします。
3. ワークフローがマージされていないプルリクエストではなく、デフォルトブランチからデプロイすることを確認します。
4. 必要な修正を依頼し、更新された差分をレビューします。マージを承認する前に、必要なプルリクエストチェックが成功するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みのプルリクエストのマージ、リポジトリのPages設定変更、サイト公開をエージェントに承認します。レビューを完了し、リポジトリとプルリクエストを確認してから送信してください。

`<PR_NUMBER>` をレビューしたプルリクエスト番号に置き換えて、次のプロンプトを別途送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![3段階の図：マージされたspace-quizのプルリクエスト、Build website、Upload artifact、Deploy to Pagesを含む成功したGitHub Actionsのデプロイ実行、公開中のSpace Quiz](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを検証する

1. GitHub Actionsのデプロイ実行が成功するまで確認します。
2. 報告されたURLを開き、Space Quizが読み込まれることを確認します。

エージェントがPagesを有効にできない、またはプルリクエストをマージできない場合は、提示された手順に従ってください。デプロイが成功し、公開サイトが読み込まれるまでタスク完了とはみなさないでください。

## まとめと次のステップ

Space Quizを公開し、エージェントの報告だけでなく実際のデプロイを検証しました。[レッスン13：レビューと次のステップ][next-lesson]へ進みます。

[next-lesson]: ../13-review/
