---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、ユーザー体験の改善と機能追加に関する 3つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視できることも重要です。

GitHub.com の[エージェントページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがあります。この Mission control では、プルリクエスト（PR）が開いているすべてのエージェントタスクを確認できます。実行された操作を確認し、進行中のセッションに追加の指示を与えて案内することもできます。

このレッスンでは、次を行います。

- エージェントページで cloud agent のタスクを監視します。
- 実行中のセッションに追加機能を依頼します。

## シナリオ

高コントラストモードを作成するエージェントを割り当てた後、チームはライトモードも追加するとよいと判断しました。サイトのスタイル更新と切り替え機能の追加をすでに行っているため、ライトモードも含めるのが自然です。エージェントに追加の指示を与え、高コントラストモードとライトモードの両方を追加させます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの状態を確認します。

1. [Copilot エージェントページ](https://github.com/copilot/agents)を開きます。
2. メインペインと左ペインに表示されるタスク一覧を確認します。次のようなタスクが表示されます。
   - コードベースのドキュメントを更新
   - ゲームを変更する API を生成
   - Web サイトに高コントラストモードを追加
3. 実行中のタスクを 1つ選択し、Copilot が実行した操作を確認します。次の操作が含まれる場合があります。
   - リポジトリのコードをチェックアウト
   - Copilot の作業環境を作成
   - MCP サーバーをセットアップ
   - 割り当てられたタスクを完了するための各ステップを実行

> [!NOTE]
> 表示されるステップは、Copilot の進捉状況と採用した方法によって異なります。

4. 右側に表示されるプルリクエスト（PR）ペインも確認します。監視を補助するため、PR と変更されたファイルを確認できます。

## cloud agent を操作する

実行中のタスクを確認したら、高コントラストモードの作成中にライトモードの切り替えも追加するよう Copilot に依頼します。

1. 高コントラストモードを追加するセッションを選択します。タイトルは Copilot が使用した名前と作業状態によって異なります。

    ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業を開始したことが表示されるまで、セッションを数分間確認します。次のようなメッセージが表示されれば作業を開始しています。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェントページの cloud agent タスクで、実行中セッション操作ダイアログを表示した画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がリクエストを認識し、作業の流れに反映することを確認します。

## Copilot に作業を任せる

前回と同様に、Copilot が更新されたタスクに取り組みます。メッセージ送信時に実行中だったステップを完了した後、新しいリクエストを作業フローに組み込みます。

作業には数分かかるため、その間にここまで学んだ内容を振り返ることもできます。

## まとめと次のステップ

GitHub Copilot cloud agent のタスクを監視および案内する中心的な場所である Copilot エージェントページを確認しました。この Mission control を使うと、進行中または完了したすべてのタスクを追跡し、実行内容を確認し、進行中のタスクに追加指示を与えることができます。

この演習では、次を確認しました。

- Mission control とエージェントページを使って cloud agent のタスクを監視する方法
- 実行中のセッションに追加機能を依頼する方法

Copilot がアクセシビリティ機能の実装を完了したら、[Copilot が作成したプルリクエストを繰り返し改善する][next-lesson]方法に進みます。

## リソース

- [Copilot エージェントページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を繰り返し改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
