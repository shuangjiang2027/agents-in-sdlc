---
title: "演習 2 - Copilot Agent mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの最も簡単な更新でも、通常は複数のファイルを変更し、テストを実行する必要があります。開発者は、関連ファイルを探し、変更を行い、テストを実行し、問題をデバッグし、変更し忘れたファイルを見つけて、さらに更新することがあります。作業は続いていきます。

ここで Copilot Agent mode を活用できます。

Copilot Agent mode は、IDE 内でより自律的に作業します。開発者と同様に既存のプロジェクト構成を調べ、必要な変更を行い、テストなどのタスクを実行して、見つかった問題を自動的に修正します。Agent mode を使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる体験向けに作られています。Agent mode は IDE 内で動作し、すばやいフィードバックとやりとりができます。Cloud agent はチームメンバーのように非同期で作業し、Issue と pull request を通じて連携します。

この演習では、次のことを学びます。

- Copilot Agent mode がプロジェクトを調査し、関連ファイルを特定して、複数ファイルにわたる変更を調整する方法。
- GitHub Copilot Agent mode で UI とデータ レイヤーにまたがる機能を実装する方法。
- コードベースにマージする前に、Copilot Agent mode が生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、利用者がカテゴリと発行元でゲームを絞り込めるようにします。前の演習では発行元を取得する helper を追加しました。残りのデータ レイヤー、UI、テストを Copilot Agent mode で実装します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを確認し、現在の機能を理解しましょう。

この Web サイトは、開発者をテーマにしたボード ゲームのクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示します。単一の Astro アプリで、ビルド時にページを静的 HTML として生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接参照します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス helper は `src/lib/` に置き、インタラクティブな機能は標準 DOM API を使う小さなスコープ付き Astro `<script>` で追加します。

### Web サイトを起動する

Web サイトを実行しやすくするため、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順を実行します。

1. Codespace に戻ります。前の演習の後、`main` にいるはずです。
2. Codespace 内で新しいターミナルを開きます。<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL を示すメッセージが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` のブラウザー ウィンドウを開くか尋ねるダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルで Astro サーバーのアドレス `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは Codespace の Web サーバーをホストするためのプライベート トンネルです。

### Web サイトを確認する

Web サイトを起動したら、機能を確認します。主なページは次のとおりです。

- **ホームページ**: タイトル、画像、説明を含むボード ゲームの一覧が表示されます。
- **ゲーム詳細ページ**: ゲームを選択すると、そのタイトル、説明、発行元、カテゴリなどの詳細が表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

Web サイトの初期実装は動作しますが、さらに機能を追加したいと考えています。最初にバックログを確認します。テンプレートからプロジェクトをセットアップすると Issue のバックログが自動的に作成されるため、GitHub Copilot に内容を表示してもらいます。

1. Chat ビューのエージェント ドロップダウンから **Agent** を選択します。**Agent** はファイルにまたがる変更の計画と実装、ターミナル コマンドの実行、ツールの使用を自律的に行います。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨するものではありません。ワークショップを作成した際に Claude Sonnet 4.5 を使ったため、比較的一貫した体験になることを期待して手順に含めています。ただし、LLM は確率的に動作するため、ここで説明する内容と異なる提案が表示される場合があります。これは正常な動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot は別の MCP コマンドを使う場合がありますが、タスクは同様に完了できます。

3. 次のプロンプトを Copilot に送信して、バックログの Issue を確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot が利用者にとって役立つと思われるものを基準に、優先順位も付けていることを確認してください。

## Instruction file を確認する

Copilot にコードを生成させる前に、作業のコンテキストを提供する instruction file を確認します。Web サイトへの機能追加方法を説明する [UI instruction file](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加のガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要
   - コンポーネント設計、テスト容易性、アクセシビリティの原則
   - 次のようなファイル種別ごとの instruction file へのリンク
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> Instruction file から、ほかの instruction file やプロジェクト内のファイルを参照できます。パスは instruction file の場所からの相対パスです。これにより、複雑な instruction を小さく再利用しやすい単位に分け、例やテンプレートを示せます。

## フィルタリング機能を実装する

フィルタリングには、少なくとも次の 3 つの変更が必要です。

- データ レイヤー (`src/lib/`) のフィルタリング ロジックを追加または調整する。
- フィルタリングの動作を確認するテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

コードベースにマージする前にテストを実行し、すべて成功する必要があります。Copilot Agent mode にこれらを依頼しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択して、使用する instruction file を追加します。

   ![UI instruction file を選択する画面](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント ドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関連するファイルを特定する様子を確認します。データ レイヤーの helper、UI、テストを見つけ、ファイルの編集とテストを始めます。

   ![Copilot がプロジェクト ファイルを調査する様子](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調査し、ファイルを変更してテストを実行します。タスクやコードベースによって数分かかる場合があります。作業中、コード エディターに **Keep** と **Undo** が表示されることがあります。作業完了後に各変更の **Keep** または **Undo** を選べるため、処理中に選択する必要はありません。

7. Copilot から求められたら **Continue** を選択し、テストを実行します。

   ![Copilot Chat ペインでテスト実行の許可を求めるダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりする場合があります。問題ありません。Copilot はコード生成とテストを繰り返し、エラーが見つからなくなるまで作業します。

   ![Copilot Agent mode の Chat セッションが完了した画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やほかの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新しい機能を確認します。
11. 動作とコードのレビューが完了したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

この演習では、GitHub Copilot Agent mode を使って Tailspin Toys の Web サイトに機能を追加しました。次のことを学びました。

- GitHub Copilot Agent mode で UI とデータ レイヤーにまたがる機能を実装する方法。
- Copilot Agent mode がプロジェクトを調査し、関連ファイルを特定して、複数ファイルにまたがる変更を調整する方法。
- コードベースにマージする前に、Copilot Agent mode が生成した変更とテストをレビューする方法。

次は[Playwright MCP サーバーで機能をテスト][next-lesson]し、pull request を作成します。

### 追加の探索演習 - ページネーションを実装する

ゲームの一覧が増えたら、ページネーションが必要になります。この演習で学んだことを使い、Copilot にサイトへのページネーション追加を依頼してみましょう。

- 既存の instruction file を含め、プロジェクトのベスト プラクティスに従います。
- ページサイズを利用者が選択できるようにするか、固定にするかを検討します。
- 希望する実装を Copilot が理解できるよう、プロンプトに必要なガイダンスを含めます。
- 必要に応じて Copilot に変更やコンテキストを追加で伝え、反復します。これは Copilot と作業する通常の流れです。

## リソース

- [Copilot の ask、edit、agent mode: 機能と使い分け][choose-mode]
- [VS Code の Agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
