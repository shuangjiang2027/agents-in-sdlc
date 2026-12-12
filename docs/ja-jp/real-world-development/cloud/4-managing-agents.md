---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー エクスペリエンスの改善や機能追加を目的とする 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクの進行状況を監視することも大切です。

cloud agent に割り当てたタスクを管理するツールはいくつかあります。[GitHub.com の agents ページ][agents-page]もその 1 つです。この Mission control では、pull request (PR) が開かれているエージェントのタスクを確認できます。実行された操作を調べたり、進行中のセッションに追加の指示を出したりできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視します。
- 進行中のセッションに指示を出し、機能を追加で依頼します。

## シナリオ

ハイ コントラスト モードを作成するようエージェントに依頼したあと、チームはライト モードも追加するよい機会だと考えました。サイトのスタイルと切り替え機能を更新しているため、ライト モードも追加するのが自然です。ハイ コントラストに加えてライト モードも実装されるよう、エージェントの作業に指示を出します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン領域と左側の領域にあるタスク一覧を確認します。次のようなタスクが表示されます。
   - コードベースのドキュメントを更新する
   - ゲーム変更用の API を生成する
   - Web サイトにハイ コントラスト モードを追加する
3. 実行中のタスクを 1 つ選択し、Copilot が実行した操作を確認します。次のような操作が表示されます。
   - リポジトリからコードをチェックアウトする
   - Copilot が作業する環境を作成する
   - MCP サーバーを設定する
   - 割り当てられたタスクを完了するための各種手順を実行する

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示される pull request (PR) 領域も確認します。ここでは、監視対象の PR と変更されたファイルを確認できます。

## cloud agent に指示を出す

進行中のタスクを確認したので、ハイ コントラスト モードの作業中にライト モードの切り替えも追加するよう Copilot に依頼します。

1. ハイ コントラスト モードの追加に関連するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

   ![Mission control に表示されたアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが終わり、作業を開始したことが表示されるまで数分待ちます。以下のようなメッセージが表示されたら、作業を始めています。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot の agents ページにあるタスク画面で、作業中のセッションに指示を出すダイアログが強調表示されています。](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業手順に追加することを確認します。

## Copilot に作業を続けてもらう

前と同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行中だった手順が終わると、新しい依頼をワークフローに取り込みます。

今回も完了まで数分かかります。その間に、これまで学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、Copilot cloud agent のタスクを監視してガイドする中心的な場所である Copilot agents ページを確認しました。Mission control では、進行中と完了済みのタスクを追跡し、実行中の作業をレビューし、進行中のタスクに追加の指示を出して範囲を調整できます。

次の概念を学びました。

- Mission control と agents ページを使って cloud agent のタスクを監視する
- 進行中のセッションに指示を出して追加機能を依頼する

Copilot がアクセシビリティ機能を実装している間に、[Copilot が作成した pull request を反復して改善する方法][next-lesson]を確認しましょう。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
