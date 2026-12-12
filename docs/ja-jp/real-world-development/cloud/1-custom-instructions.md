---
title: "演習 1 - カスタム instruction (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにします。[Instruction file][instruction-files]を使うと、何を実行するかだけでなく、どのように実行するかも Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム instruction とパス単位の instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に適用される仕組みを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。

> [!NOTE]
> VS Code や CLI の環境と異なり、この演習ではプロンプトの実行前後を比較しません。Copilot cloud agent は GitHub Issue で非同期に作業するため、影響をリアルタイムで並べて示すのは困難です。cloud agent が作成する pull request をレビューする際に、instruction file の効果を確認します。

## Instruction file

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のとおりです。

- データ レイヤーには、必ずユニット テストを用意します。
- UI はダーク モードを基本にし、モダンな外観にします。
- コードには TSDoc の doc comment 形式でドキュメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

Instruction file を使うと、Copilot がこれらのプラクティスに沿ってタスクを実行できるように、必要な情報を提供できます。

### カスタム instruction

カスタム instruction を使うと、コーディング スタイルや要件に関するコンテキストと設定を Copilot に提供できます。コーディング規約、ライブラリ、コメントの種類などを指定して、Copilot の提案をより適切なものにできます。リポジトリ全体、または特定のファイル種別に対して instruction を作成できます。

Instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、このリポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。技術スタック、開発中のものの概要、ベスト プラクティスなど、ほとんどのチャットや CLI リクエストに関係するプロジェクト全体のコンテキストを記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語ガイドライン、UI コンポーネントの作成やユニット テストの追加などのタスク向けに使用します。

> [!NOTE]
> IDE で作業する場合、instruction file は Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction file と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は、AGENTS.md や CLAUDE.md など、ほかの標準に基づく instruction file にも対応しています。

### Instruction file を管理するためのベスト プラクティス

Instruction file の作成に関する詳しい説明は、このワークショップの範囲外です。サンプル プロジェクトには、一般的なアプローチの例が含まれています。

- `copilot-instructions.md` には、開発中のもの、プロジェクト構成、全体に適用するコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` ファイルは、ユニット テスト、Astro コンポーネント、データ レイヤーなどのファイル種別、または特定のタスク向けの具体的な指示に使います。
- 自然な言葉で、明確に記述します。望ましいコードと望ましくないコードの例も示します。

Instruction file の作成にも AI の使い方にも、唯一の正解はありません。プロジェクトに合った方法を試しながら見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトに、充実した instruction file のセットを用意することをお勧めします。このプロジェクトには [UI の更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot に instruction file を作成してもらうこともできます。VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など、各環境で提供方法が異なります。必要な場合は、各環境のレッスンで説明します。
>
> テンプレートや出発点を探す場合は、instruction file、カスタム エージェントなどのリソースをまとめた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instruction file を確認する

このリポジトリには、中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で、内容を確認してください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の **GitHub Actions Workflows** に関するガイダンスにも注目してください。これらは Copilot とのすべてのやりとりに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ レイヤー、テストなどの instruction が含まれています。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、リポジトリのルートからの相対 glob を指定します。この例では、`**/*.test.ts` に一致する TypeScript のテスト ファイルが対象です。
5. このプロジェクトでユニット テストを作成するための指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾まで確認します。`unit-tests.instructions.md` などの instruction file や、プロジェクト内の既存ファイルへのリンクがあります。大きな instruction セットを小さな再利用可能な単位に分け、コード生成で参照する例を示せます。ここに記載されたパスはリポジトリのルートではなく、instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で TSDoc の doc comment とファイル コメント ヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

この演習で編集するのは、プロジェクト全体でコード内ドキュメントとファイル レベルのコメント ヘッダーを求めるルールです。あとで Issue を割り当てると、cloud agent がこのルールを読み取ります。

編集の前に作業ブランチを作成します。cloud agent は Issue の対象ブランチから instruction を読み込みますが、ここでは変更を個別に commit します。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供するファイルです。コーディング標準を記述して、コード提案の質を高めましょう。

1. `.github/copilot-instructions.md` を開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準は記載されていますが、コード内ドキュメントのルールはありません。
3. 既存の標準の直下に、次の Markdown 行を追加し、ファイル コメント ヘッダーと TSDoc doc comment を Copilot に求めます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリ レベルの `.github/copilot-instructions.md` は全体に適用するガイダンスに、`*.instructions.md` は特定の言語、ファイル種別、タスク向けに使います。今回追加した doc comment のルールのようなプロジェクト全体の標準は、リポジトリ レベルのファイルに記載します。

## Instruction の更新を commit、push、merge する

Cloud agent は Issue が対象とするブランチから instruction file を読み取ります。次の演習では Issue を `main` に割り当てるため、更新した instruction を `main` に取り込む必要があります。

1. 変更をステージして commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` への pull request を作成してマージします。次の演習で Issue を割り当てると、cloud agent がこの instruction を読み込みます。

> [!TIP]
> このワークショップで `main` に直接作業する場合は、ブランチの作成を省略して、変更をそのまま `main` に commit できます。ブランチを作成する手順は、実際のプロジェクトの進め方に近づけるために用意しています。

## まとめと次のステップ

このプロジェクトの instruction file から Copilot がコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加しました。残りの演習で cloud agent が作成する pull request に、この標準が反映されます。

次は、最初の Issue を [Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction file][instruction-files]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム instruction を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
