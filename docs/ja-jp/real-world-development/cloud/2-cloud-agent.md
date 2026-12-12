---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム instruction][previous-lesson] |
|:--|

多くの組織が技術的負債に直面しています。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot cloud agent はコードの更新や機能追加などを自律的に行います。作業が完了すると、人間の開発者がレビューできるドラフト pull request (PR) を作成します。これにより、時間のかかるタスクを任せて開発を加速し、開発者はより大きな課題に集中できます。

Copilot cloud agent について、次のことを確認します。

- コード生成環境をカスタマイズする。
- 操作を安全に実行する。
- Issue のスコープを明確にする重要性。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のバージョンを作った請負業者がドキュメントを十分に整備しませんでした。まず、アプリケーションのエクスポートされたすべての関数に TSDoc doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属するほかのゲームを表示する機能を求めています。完成度の高い実装ではなく、ユーザー エクスペリエンス (UX) の受け入れテストに使えるものを望んでいます。現在はほかに優先度の高い Issue があるため、この機能は後回しになっています。

このように優先順位が下がりやすいタスクは、Copilot cloud agent に割り当てるのに適しています。エージェントに非同期で作業させれば、開発者は別のタスクに集中し、あとから作業をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業します。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)方法などがあります。割り当てると、Copilot は進行状況を追跡するドラフト pull request を作成し、環境をセットアップしてタスクに取り組みます。作業中または完了後にセッションを確認できます。提案された解決策のレビュー準備ができると、pull request で通知されます。

## スコープを明確にすることの重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見単純な操作も、詳しく見ると複雑なことがあります。[Copilot cloud agent に依頼するタスクのスコープに注意してください][cloud-agent-best-practices]。AI ペアプログラマーとして、段階を踏み、学び、試し、必要に応じて調整しましょう。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム instruction

前の演習では、カスタム instruction と Copilot への影響を確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、cloud agent に作業を割り当てる前に、リポジトリに含まれる instruction file を読み取り専用で確認してください。あとで、その影響を確認できます。

GitHub の Web UI または起動済みの Codespace で、次のファイルを確認します。

- `.github/copilot-instructions.md`: **Code standards** セクション、特に TypeScript の規約と TSDoc doc comment に関するルールを確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter が `**/*.test.ts` に対象を限定していることを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てると、instruction file に基づく TSDoc doc comment、TypeScript の規約、コメント ヘッダーが pull request に反映されます。後の演習で PR をレビューするときにも、これらの点を確認します。

## Copilot cloud agent の開発環境をセットアップする

コードを作成するには、通常、適切な環境と初期化スクリプトが必要です。ソフトウェア エンジニアのように作業する Copilot にタスクを割り当てる場合も同じです。

Cloud agent は [GitHub Actions][github-actions] を作業環境として使います。`.github/workflows/copilot-setup-steps.yml` に専用の[セットアップ ワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールと依存関係を準備できます。このワークショップでは学習を円滑に進めるため、事前に設定済みです。単一の Astro アプリに必要な Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー、移行とシードが済んだ SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Copilot は操作用の独自トークンを受け取ります。ここでは、セットアップに必要な最小限の権限を指定します。
    permissions:
      # セットアップ中にリポジトリを clone する場合 (依存関係のインストールなど) は contents: read 権限が必要です。clone しない場合は、手順の完了後に Copilot が自動で実行します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ: Node.js (アプリ全体は Astro と Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテスト用に、ローカル SQLite データベースを移行してシードします。
      - name: Set up the database
        run: npm run db:setup
```

ほかの GitHub ワークフローと同じように見えますが、いくつか重要な点があります。

- `copilot-setup-steps` という 1 つのジョブがあり、Copilot が pull request の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブから手動でワークフローを実行できます。Copilot の実行を待たずに、正常に動くかテストできます。

## ドキュメントを追加する

多くのプロジェクトには、古くなった情報や不足しているドキュメントがあります。こうした技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメントの作成を支援できるため、このタスクを cloud agent に割り当てられます。後の演習で作業をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択して Issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

   ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

   ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの、新しく生成された pull request (PR) を開きます。一覧に PR がない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が作業項目のリストを作成します。

> [!NOTE]
> Copilot の作業項目が PR に表示されるまで数分かかる場合があります。前述のワークフローを実行して環境を作成し、プロジェクトを分析して、問題への最適な取り組み方を判断しています。

13. 作業項目と実行予定のタスクを確認します。
14. pull request のタイムラインを下へスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するために、ブラウザーを更新する必要がある場合があります。

16. ライブ セッションをスクロールし、Copilot が問題を解決する様子を確認します。コードを調査して状態を把握し、計画を考えて判断し、コードを作成する過程が表示されます。

この作業には数分かかる場合があります。Copilot cloud agent の主な目的は、非同期にタスクを実行して、ほかの作業に集中できるようにすることです。この利点を活かすため、もう 1 つのタスクも cloud agent に割り当ててから、アプリケーションに機能を追加する作業を進めます。

## ゲーム詳細ページに関連ゲームのセクションを追加する

GitHub Copilot cloud agent の利点の 1 つは、作業を分けられることです。デザイン チーム向けの関連ゲームのセクションは短時間で実装できる場合でも、その時間を別の作業に使えます。cloud agent に割り当ててみましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. 空のテンプレートを使うため、**Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

   ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことを確認できます。

![目の絵文字で Issue の作業中を示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent はソフトウェア エンジニアのように作業するため、常時監視する必要はありません。完了後に確認できます。次は、カスタム エージェントの作成と使用を見てみましょう。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。Issue を Copilot に割り当てると、非同期に作業できます。技術的負債への対応、新機能の作成、別のフレームワークからのコード移行などに活用できます。

次の概念を確認しました。

- コード生成環境をカスタマイズする。
- 操作を安全に実行する。
- Issue のスコープを明確にする重要性。
- Issue を Copilot に割り当てる。

Cloud agent がバックグラウンドで作業している間に、カスタム エージェントの作成と使用に進みます。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム instruction にも対応しています。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
