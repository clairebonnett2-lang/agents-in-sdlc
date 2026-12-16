---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に苦しんでいる組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能要求などがあります。GitHub Copilot cloud agent は、コードの更新や機能追加などを自律的に実行できます。作業が完了すると、レビュー可能なドラフト PR を作成します。これにより、面倒なタスクを任せ、開発者がより重要な作業に集中できます。

この演習では、Copilot cloud agent を使って次を確認します。

- コード生成環境をカスタマイズする方法。
- 操作を安全に実行する方法。
- 範囲が明確な Issue の重要性。
- Issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys には解消すべき技術的負債があります。初期のサイト作成を依頼した外部チームがドキュメントを十分に整備しなかったため、まずアプリケーションのエクスポートされた関数すべてに TSDoc ドキュメントコメントを追加します。

デザインチームはゲームの発見体験を改善しようとしています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示したいと考えています。洗練された実装は不要で、UX の受け入れテストに使える状態を求めています。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる][assign-issue]ことで作業を依頼します。割り当てられると、進捗を追跡するドラフト PR を作成し、環境をセットアップして作業を開始します。

## 明確な指示の重要性

GitHub Copilot に魔法はありません。複雑な作業はレイヤーを一つずつ確認する必要があります。[Copilot cloud agent に割り当てるタスクの範囲は慎重に定義][cloud-agent-best-practices]してください。AI ペアプログラマーとして段階的に作業し、学習と実験を繰り返してください。

## リポジトリのカスタム指示

前の演習では、カスタム指示と Copilot を案内する仕組みを確認しました。リポジトリの指示ファイルを読み、Copilot cloud agent に作業を割り当てる前にその効果を把握します。

GitHub Web UI または Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript規約と TSDoc ドキュメントコメントを確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter が `**/*.test.ts` ファイルを対象としていることを確認します。

## Copilot cloud agent の開発環境をセットアップする

コード作成には適切な環境とセットアップスクリプトが必要です。Copilot にタスクを割り当てる場合も同じです。

cloud agent は作業環境として [GitHub Actions][github-actions]を使用します。[特別なセットアップワークフロー][setup-workflow]を `.github/workflows/copilot-setup-steps.yml` に設定すると、作業前に必要なツールと依存関係を準備できます。

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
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
      - name: Set up the database
        run: npm run db:setup
```

このワークフローには、次の重要な点があります。

- `copilot-setup-steps`という単一ジョブが含まれます。
- Copilot が PR の作業を開始する前に GitHub Actions で実行されます。
- `workflow_dispatch` により、リポジトリの **Actions** タブから手動で実行できます。

## ドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、プロジェクトのドキュメントは古いか存在しません。この技術的負債を解消するには、Copilot cloud agent がバックグラウンドで必要なドキュメントを生成できます。

1. 新しいブラウザタブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と設定します。
6. **Description** に次を設定します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択します。
8. **Assign to Copilot** を選択します。
9. **Assign** を選択します。

## ゲーム詳細ページに関連ゲームセクションを追加する

Copilot cloud agent の利点は作業を分担できることです。デザインチーム向けの関連ゲームセクションを別のタスクとして割り当て、別の作業に集中できます。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と設定します。
6. **Description** に次を設定します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択します。
8. **Assign to Copilot** を選択します。
9. **Assign** を選択します。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents]を確認しました。cloud agent に Issue を割り当てると、非同期に作業を実行できます。技術的負債の解消、新機能の作成、フレームワーク間のコード移行などに活用できます。

次に、カスタムエージェントの作成と使用に進みます。[Copilot cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、前の演習で確認したカスタム指示を利用できます。

## リソース

- [Copilot cloud agentについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
