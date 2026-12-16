---
title: "演習 1 - カスタム指示（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を利用する際はコンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に共有すべき背景情報がある場合は、そのコンテキストに確実にアクセスできるようにします。[指示ファイル][instruction-files]を使うと、Copilot に実行内容だけでなく実行方法も伝えられます。

この演習では、次を行います。

- リポジトリカスタム指示とパススコープの指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に届く仕組みを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code と CLI のワークショップとは異なり、この演習では変更前後を比較するプロンプトは実行しません。Copilot cloud agent は GitHub Issue を非同期に処理するため、リアルタイムの並べて比較が難しいためです。このワークショップの後半で cloud agent が作成した PR をレビューするときに、指示ファイルの効果を確認できます。

## 指示ファイル

### シナリオ

優れた開発チームには、開発プラクティスに関するガイドラインと要件があります。Tailspin Toys では、次のルールを想定します。

- データ層には常に単体テストを含める。
- UI はダークモードでモダンなデザインにする。
- コードには TSDoc ドキュメントコメントを追加する。
- 各ファイルの先頭に、ファイルの目的を説明するコメントブロックを追加する。

指示ファイルを使うことで、Copilot がこれらのプラクティスに沿って作業するために必要な情報を提供できます。

### カスタム指示

カスタム指示は、Copilot にコンテキストと設定を提供し、コーディングスタイルや要件を理解させます。コーディング規約、ライブラリ、含めたいコメントの種類を指定できます。リポジトリ全体または特定のファイルに適用する指示を作成できます。

指示ファイルには次の 2種類があります。

- `.github/copilot-instructions.md` は、リポジトリの**すべて**の Copilot リクエストに送られる単一の指示ファイルです。プロジェクト全体の情報や、多くのリクエストに共通するコンテキストを記述します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルタイプ向けの指示を提供します。TypeScript や Astro などの言語、UI コンポーネントの作成、単体テストの作成などに利用できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使用され、コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルを使用します。
>
> Copilot は AGENTS.md や CLAUDE.md を含む、ほかの標準を使用した指示ファイルも[サポートしています][custom-instructions-support]。

### 指示ファイル管理のベストプラクティス

指示ファイルの作成について詳しく説明するとワークショップの範囲を超えるため、サンプルプロジェクトにある代表的な例を確認します。

- `copilot-instructions.md` には、プロジェクトの説明、構造、全体的なコーディング標準など、プロジェクトレベルのガイドラインを記述します。
- `*.instructions.md` には、単体テスト、Astro コンポーネント、データ層などのファイルタイプ別指示や特定タスクの指示を記述します。
- 自然言語を使い、明確に記述し、推奨するコード例と避けるべきコード例を示します。

指示ファイルの作成方法や AI の利用方法に唯一の正解はありません。実験を通じてプロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトには、体系的な指示ファイルが必要です。[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスクの指示ファイルがあります。
>
> Copilot に指示ファイルの作成を依頼することもできます。環境によって操作方法は異なります。たとえば VS Code の **Configure Chat → Generate Agent Instructions** または Copilot CLI の `/init` が利用できます。
>
> テンプレートを探す場合は、指示ファイル、カスタムエージェント、その他のリソースがある [awesome-copilot][awesome-copilot] リポジトリを確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム指示ファイルを確認する

リポジトリには、中心となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルが含まれています。エディターまたは GitHub Web UI で開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** の指示も確認します。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ層、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、リポジトリルートからの glob で適用対象を指定します。`**/*.test.ts` に一致する TypeScript テストファイルに適用されます。
5. このプロジェクトで単体テストを作成するための指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。他の指示ファイルやプロジェクト内ファイルへのリンクがあり、大きな指示セットを再利用可能な小さなファイルに分割し、Copilot が参照する例を示せることを確認します。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準がありますが、コード内ドキュメントの要件はまだありません。次のステップで TSDoc ドキュメントコメントとファイルヘッダーコメントのルールを追加します。

## 新しいリポジトリ標準を追加する

次のステップは、この演習で行う唯一の編集です。ドキュメントをコード内の TSDoc ドキュメントコメントとファイルレベルのコメントヘッダーとして追加するプロジェクト全体のルールを指定します。

作業ブランチを作成します。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md` はプロジェクトレベルの情報を Copilot に提供するために設計されています。リポジトリのコーディング標準を文書化し、コード提案を改善します。

1. `.github/copilot-instructions.md` を再度開きます。
2. 約 27行目付近にある **Code formatting requirements** セクションを探します。
3. 次の Markdown を既存の標準の直下に追加し、ファイルヘッダーと TSDoc ドキュメントコメントを追加させます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンと同様に、指示ファイルはリポジトリレベルの `.github/copilot-instructions.md` または特定の言語、ファイルタイプ、タスク向けの `*.instructions.md` として作成できます。ドキュメントコメントルールなどのプロジェクト全体の標準にはリポジトリレベルのファイルが適しています。

## 指示の更新をコミット、プッシュ、マージする

cloud agent は Issue が対象とするブランチの指示ファイルを読みます。次の演習で Issue を Copilot に割り当てると `main` ブランチから作業ブランチが作成されるため、変更を `main` に反映する必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開いてマージします。次の演習で Issue を割り当てると、cloud agent がこの指示を使用します。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。この標準が cloud agent が生成する PR に反映されることを確認します。

次に、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズ用指示ファイル][instruction-files]
- [カスタム指示の作成に関するベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善するためのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルとその他リソースのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
