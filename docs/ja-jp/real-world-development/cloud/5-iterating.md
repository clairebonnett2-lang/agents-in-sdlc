---
title: "演習 5: GitHub Copilot の作業を繰り返し改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善や機能追加に関する複数のタスクで GitHub Copilot を利用しました。コードへのドキュメント追加、デザインチーム向けの関連ゲーム機能、高コントラストモードとライトモードを含むアクセシビリティ機能の実装を依頼しました。コード変更を確認し、必要に応じて Copilot にフィードバックを送って改善します。

### シナリオ

生成 AI が加わっても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードは常にレビューし、通常の DevOps プロセスを実行する必要があります。チーム全体にレビューを依頼する前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について Copilot の提案を確認しましょう。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は監督なしで非同期にタスクを実行するため、安全性を確保するセキュリティ制約が設けられています。

- Copilot はリポジトリに対する読み取り権限を持ち、コードに使用するブランチにのみ書き込み権限を持ちます。
- cloud agent は GitHub Actions 内で、作業用の一時的な環境を個別に作成します。
- GitHub Actions ワークフローを実行するには、人間による承認が必要です。
- MCP サーバーを含む[外部リソースへのアクセスはデフォルトで制限されます][agent-firewall]。

## 生成されたドキュメントをレビューする

まず、GitHub Copilot cloud agent が生成した最初のプルリクエスト（PR）、コードへのドキュメント追加を確認します。github.com の標準的な PR インターフェースを使用します。

> [!NOTE]
> PR の確認中に、GitHub Copilot がファイアウォールによりブロックされているという警告が表示される場合があります。外部 MCP サーバーへの呼び出しを含め、外部リソースへのアクセスはデフォルトで制限されるため、これは想定された動作です。必要に応じて、[Copilot cloud agent のファイアウォールを構成または無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して PR 一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR に **[WIP]** フラグが表示されます。その場合は Copilot が作業を完了するまで待ちます。数分かかることがあります。

4. PR が準備できたら、**Files changed** タブを選択して変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しい TSDoc ドキュメントコメントなどを含む更新コードを確認します。正確な変更はタスクによって異なります。
6. 更新内容を確認し問題がなければ、**Conversation** タブに戻って下へスクロールします。
7. 承認待ちのワークフローがあることを示す表示を確認します。
8. 承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローの承認と実行](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄でワークフローがキューに入ることを確認します。すべて問題なければ、単一の Astro アプリに対するプロジェクトチェックが通過します。

## GitHub Copilot に変更を依頼する

Copilot とのプルリクエスト作業は一方的ではありません。PR のコメントまたはコードのインラインコメントで、チームメンバーと同様に **@copilot** をタグ付けできます。Copilot がコメントを読み取り、新しいセッションを開始して対応します。

変更依頼の例：

- 各コードファイルの先頭に目的を簡潔に説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc ドキュメントコメントを追加する。
- Astro アプリの構造を説明する README を作成する。

1. ドキュメントに関する変更依頼をコメントとして追加し、**@copilot** をタグ付けします。
2. **View Session** を選択して Copilot の作業を確認します。
3. Copilot が変更を完了したら、**Files changed** タブで変更をレビューします。

満足するまで繰り返し改善できます。問題がなければ、ドラフト PR をレビュー可能な状態に変更し、`main` ブランチにマージします。

![PR をレビュー可能な状態に変更](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルの PR を選択します。
4. **Files changed** タブで生成されたコードをレビューします。
5. 問題がなければ、**Conversation** タブに戻ります。
6. 承認待ちのワークフローがあれば、**Approve and run workflows** を選択します。
7. 必要に応じて、Codespace で Copilot が作成したブランチに切り替え、関連ゲーム機能を手動でテストします。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

## アクセシビリティ機能をレビューする

最後に、アクセシビリティカスタムエージェントで実装した機能をレビューします。この PR には、演習 3 で依頼した高コントラストモードと、演習 4 で追加を依頼したライトモードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルの PR を選択します。
4. **Files changed** タブで生成されたコードをレビューします。
5. 特に次の点を確認します。
   - モードを切り替えるトグル UI
   - ユーザー設定を保持するローカルストレージ
   - 高コントラストモードとライトモードの CSS またはスタイル
   - アクセシビリティ属性（ARIA ラベル、キーボードナビゲーションなど）
   - モード切り替えを管理する JavaScript または TypeScript コード

問題や改善点があれば、前の PR と同様にコメントで **@copilot** をタグ付けして更新を依頼できます。

## 選択演習 —委任を続ける

cloud agent には実際のバックログ項目を任せ、ほかの作業に集中できます。習慣づけとして、リポジトリに Issue をいくつか作成し、Copilot に割り当てます。

- ゲーム詳細ページに支援者の関心登録フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ワークショップを完了しました。これまでのレッスンで次を行いました。

- リポジトリに含まれるカスタム指示ファイルを確認し、cloud agent の出力への影響を確認しました。
- Issue を Copilot cloud agent に割り当て、環境のセットアップ、計画、非同期実行を確認しました。
- アクセシビリティ用カスタムエージェントを作成して、高コントラストモードとライトモードの切り替えを追加しました。
- Copilot エージェントページを Mission control として使用し、アクセシビリティセッションを監視・操作しました。
- cloud agent の PR をレビューして繰り返し改善し、`@copilot` に変更を依頼してワークフローを承認しました。

## レビューと次のステップ

Cloud agent ワークショップを完了しました。引き続き学習する場合は、ほかのワークショップを利用できます。

- 🖥️ **[VS Code ワークショップ](../../vscode/)** — IDE で Copilot Chat のエージェントモードと MCP 統合を確認します。
- 💻 **[CLI ワークショップ](../../cli/)** — Plan モード、Autopilot モード、エージェントスキル、カスタム QA エージェント、Playwright MCP、Agent Merge を使ってターミナルから変更をレビューします。

自分のリポジトリでは、次のアイデアを試してください。

- リファクタリングやテストカバレッジの Issue を cloud agent に割り当てます。
- 別の領域用のカスタムエージェントを作成します。
- 別のスタック用に `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent ファイアウォールの構成][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
