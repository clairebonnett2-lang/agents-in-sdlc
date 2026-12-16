---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは？

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフローの特定のタスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルでエージェントを定義すると、Copilot が特定の作業を効果的に実行するための集中した指示、ベストプラクティス、コーディングパターン、ドメイン固有の知識を提供できます。チームは専門知識を再利用可能なエージェントとして整理できます。たとえば、[WCAG][wcag]への準拣を強制するアクセシビリティエージェントや、一貫したテストパターンを維持するテストエージェントなどがあります。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダーまたはグローバルの `~/.copilot/agents` フォルダーにある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門知識、指示を定義する Markdown プロンプトがあります。

### カスタムエージェントとエージェントスキルの比較

カスタムエージェントと[エージェントスキル][agent-skills-concept]には一部役割が重なる部分があります。どちらも主に Markdown ファイルで定義し、AI に操作方法を指示します。区別する簡単な方法は、**カスタムエージェントを作業者、スキルをツール**と考えることです。

カスタムエージェントには独自のコンテキストウィンドウがあり、作業の一環としてスキルや他のエージェントを連携させるために作られています。この演習のアクセシビリティカスタムエージェントは、アクセシビリティガイドラインに沿ってサイトをレビューおよび更新します。その過程でプルリクエストワークフロースキルやテスト実行スキルを呼び出すことがあります。

> [!NOTE]
> カスタムエージェントを作成する唯一の正解はありません。AI の利用と同様に、テストと反復を通じて環境やシナリオに合う方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

カスタムエージェントでは、次の点を確認します。

- カスタムエージェントを定義する方法
- カスタムエージェントにタスクを割り当てる方法

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを利用できるよう取り組んでいます。最近のフィードバックでは、テキストと背景のコントラストが十分でないため、一部のユーザーには現在のダークテーマが読みにくいという指摘がありました。デザインチームは、ユーザーが切り替えできる高コントラストモードの実装を依頼しました。

アクセシビリティは重要な要件なので、できるだけ速く実装します。カスタムエージェントを活用して機能を生成します。

## アクセシビリティカスタムエージェントをレビューする

アクセシビリティ用のカスタムエージェントはすでに用意されています。内容をレビューし、Copilot をどのように案内するか確認します。

Codespace に戻り、アクセシビリティカスタムエージェントファイルをレビューします。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` の frontmatter が必要です。

3. 続くセクションで、次の内容を確認します。
   - アクセシブルな Web サイトのコードを生成する際の主要な責任
   - アクセシビリティのベストプラクティス
   - HTML、CSS、JavaScript のコード例
   - 一般的な落とし穴とよくある誤り

## Issue を作成して割り当てる

Mission control は、環境内のすべてのエージェントを操作する中心的な場所です。Copilot cloud agent にタスクを割り当て、進捗を監視し、追加の指示を送ることができます。まず、高コントラストモードの作成タスクを割り当てます。

1. リポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次を入力します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。
9. カスタムエージェント一覧から **Accessibility agent** を選択します。

    ![カスタムエージェントとアクセシビリティが表示された cloud agent の割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクを処理します。

## まとめと次のステップ

GitHub Copilot の[カスタムエージェント][custom-agents]は、特定のタスクや領域に特化した AI アシスタントです。カスタムエージェントを使うと、チームの専門知識と標準を再利用可能な形で定義し、Copilot に特定の作業をより効果的に実行させることができます。

この演習では、次を確認しました。

- カスタムエージェントの定義方法
- カスタムエージェントへのタスクの割り当て方法

Copilot が高コントラストモードを実装している間に、Mission control から[エージェントセッションを監視して操作する][next-lesson]方法を確認します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使用する準備][org-custom-agents]
- [Enterprise でカスタムエージェントを使用する準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
