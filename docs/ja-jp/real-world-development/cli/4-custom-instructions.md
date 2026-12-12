---
title: "レッスン 4 - カスタム instruction で Copilot をガイドする"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行する必要がある場合、そのガイダンスを Copilot が利用できるようにします。[Instruction file][instruction-files] では、必要なコードだけでなく、その構成方法も説明できます。フィルタリング機能を実装したので、Copilot が使用した instruction を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパス単位の instruction file がエージェントに適用される仕組みを確認します。
- コーディング標準に従うよう instruction file を更新します。
- instruction file がコードに与える影響を確認します。

## シナリオ

優れた開発チームと同じように、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。次のような内容です。

- コメントでは、コードを言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を付けます。`db` 引数を注入する場合は、その引数についても記述します。
- 再利用可能な Astro コンポーネントでは `Props` の契約を説明し、関連コードが変更された場合はコメントも更新します。
- 既存の書式設定と lint のガイダンスを維持します。

Instruction file を使うと、Copilot がこうしたプラクティスに沿ってタスクを実行できるよう、適切な情報を提供できます。

## Instruction file

カスタム instruction を使うと、コンテキストや設定を Copilot に渡し、コーディング スタイルや要件を理解させられます。これは提案やコード スニペットをより適切なものにするための強力な機能です。好みのコーディング規約、ライブラリ、コメントの種類などを指定できます。リポジトリ全体に適用する instruction と、特定のファイル種別に適用するタスク レベルの instruction を作成できます。

Instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。ほとんどのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスク向けのガイドラインを記載します。

> [!NOTE]
> ほかの instruction 形式への対応状況は、環境によって異なります。特定の形式を利用する前に、[カスタム instruction のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム instruction file を確認する

変更による影響を確認する前に、スターター プロジェクトに含まれる instruction file を見てみましょう。

1. Codespace に戻ります。
2. Codespaces エディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡潔な説明とコーディング ガイダンスを確認します。この instruction は、このリポジトリで Copilot と行うすべてのやりとりに適用されます。
4. `.github/instructions` フォルダーを開いてファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの instruction が含まれています。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、instruction の適用対象を決める glob を設定していることを確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file とプロジェクト内の既存ファイルへのリンクを確認します。これにより、大きな instruction セットを小さく再利用しやすい単位に分け、Copilot に参照してほしい例を示せます。

## チームのガイダンスに合わせて instruction file を更新する

既存のファイルはよい出発点ですが、追加すべき内容があります。中心となる `copilot-instructions.md` を変更し、新しく生成される TypeScript に TSDoc コメントが付くようにします。

1. `.github/copilot-instructions.md` で **Code formatting guidance** というセクションを探します。35 行目付近にあります。
2. 最後の箇条書きとして、次の Markdown 行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを適用する

Copilot CLI は会話を始めるときに、リポジトリの instruction を読み込みます。フィルタリングの会話コンテキストを失わずに、新しいガイダンスを読み込ませるため、会話を終了して再開します。

1. フィルタリングの会話がまだ開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチでリポジトリのルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められた場合は、フィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力して変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI がこのプロジェクトの instruction file からコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。具体的には、次のことを行いました。

- リポジトリの instruction とパス単位の instruction file がエージェントに適用される仕組みを確認しました。
- コーディング標準に従うよう instruction file を更新しました。
- instruction file がコードに与える影響を確認しました。

次は、再利用可能な `quality-checks` スキルを[カスタマイズして実行します][next-lesson]。

## リソース

- [Copilot CLI 用のカスタム instruction を追加する][instruction-files]
- [カスタム instruction のサポート][custom-instructions-support]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
