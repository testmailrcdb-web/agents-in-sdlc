---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** を使うと、GitHub Copilotはクラウドで非同期に作業できます。GitHub上で作業を割り当てると、cloud agentはバックグラウンドでリポジトリを調査し、変更を行い、プルリクエストを作成します。

この演習では、cloud agentが従うカスタム指示を追加し、GitHub Issueを割り当てて実装を依頼します。カスタムエージェントで作業方法を調整し、エージェントダッシュボードでセッションを監視・操作して、プルリクエストをレビューしながら結果を改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリとcodespaceを作成 |
| [1. カスタム指示][ex1] | コンテキスト | cloud agentが従うカスタム指示を追加 |
| [2. Cloud Agent][ex2] | 非同期エージェント | Copilot cloud agentにIssueを割り当て |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用 |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視して操作 |
| [5. 結果の改善][ex5] | レビュー | プルリクエストをレビューし、Copilotの作業を改善して次のステップを選択 |

## 前提条件

参加前に、次の点を確認してください。

- [ ] GitHubアカウントに有効な **Copilot Student、Pro、Pro+、Business、またはEnterprise** プランがある
- [ ] アカウントまたは組織でCopilot cloud agentが有効になっている

> [!TIP]
> 有料プランがない場合でも、確認済みの学生は[GitHub Education][callout-student-plan-education]を通じてGitHub Copilotを無料で利用できる場合があります。

> [!NOTE]
> cloud agentは **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Freeでは利用できません。BusinessまたはEnterpriseでは、管理者が組織で有効化する必要があります。

> [!NOTE]
> このワークショップではMCPを扱いません。MCPサーバーについて学ぶには、[CLIワークショップ](../cli/)または[VS Codeワークショップ](../vscode/)を参照してください。

## 始める

**[演習0：前提条件から始める →][ex0]**

[callout-student-plan-education]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
