---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** を使うと、GitHub Copilot がクラウドで非同期に作業できます。GitHub でタスクを割り当てると、cloud agent はバックグラウンドでリポジトリを調査して変更を加え、pull request を作成します。その間、別の作業を続けられます。

演習では、まず cloud agent が従うカスタム instruction を追加し、GitHub Issue を割り当てて実装を任せます。カスタム エージェントを確認して使い、作業方法を調整します。さらに、エージェント ダッシュボードからセッションの進行を監視して指示し、最後に pull request をレビューしながら結果を改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム instruction][ex1] | コンテキスト | cloud agent が従うカスタム instruction を追加します |
| [2. Cloud agent][ex2] | 非同期エージェント | GitHub Copilot cloud agent に Issue を割り当てます |
| [3. カスタム エージェント][ex3] | 専門エージェント | カスタム エージェントを確認して使います |
| [4. エージェントの管理][ex4] | 監視 | エージェント セッションを監視して指示します |
| [5. 反復][ex5] | レビュー | PR をレビューして Copilot の作業を改善し、次の手順を選びます |

## 前提条件

ワークショップを始める前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、または Enterprise** プランを持つ GitHub アカウント
- [ ] アカウントまたは組織で有効になっている Copilot cloud agent

> [!TIP]
> 有料プランを利用していませんか。[GitHub Education][callout-student-plan-education] を通じて条件を満たす学生は GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コード レビュー、Copilot CLI の機能が含まれているため、どの環境の演習も完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Cloud agent は **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Free は対象外です。Copilot Business または Enterprise では、管理者が組織に対して有効にする必要があります。

> [!NOTE]
> この環境の演習では MCP を扱いません。Copilot で MCP サーバーを使う方法については、[CLI 環境][cli]または [VS Code 環境][vscode]を確認してください。

## 始める

**[演習 0: 前提条件から始める →][ex0]**

[cli]: ../cli/
[vscode]: ../vscode/
[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
