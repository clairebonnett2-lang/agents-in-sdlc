---
title: "レッスン 12 - GitHub Pages でサイトを公開する"
description: "GitHub Copilot app を使用して Pages ワークフローを構成し、プルリクエストをレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz を公開し、誰でも利用できるサイトを作ります。Copilot はワークフローの準備と公開作業を案内できますが、変更内容のレビューとサイトの公開確認はユーザーの責任です。

このレッスンでは、次の作業を行います。

- Copilot に GitHub Pages の公開設定を依頼する。
- マージ前にワークフローとプルリクエストをレビューする。
- 公開処理を確認し、公開サイトを検証する。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、利用者が簡単に試せる公開方法が必要です。GitHub Pages を使って単一ファイルのサイトを公開すると、サーバーやランタイムの依存関係を追加せずに、公開 URL から利用できます。

## Copilot に公開準備を依頼する

> [!WARNING]
> プルリクエストの作成によって、コードがコミットおよびプッシュされる場合があります。このプロンプトを送信する前に、承認設定と対象リポジトリを確認してください。**Approve all** を選択している場合は、別の確認プロンプトが表示されるとは限りません。

`space-quiz` の Copilot app セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストをレビューする

1. リポジトリに README がない場合にのみ README が追加されることを確認します。
2. ワークフローのビルド手順、公開手順、トリガー、権限を含め、プルリクエストの変更内容をレビューします。
3. ワークフローが未マージのプルリクエストではなく、デフォルトブランチから公開することを確認します。
4. 必要な修正を依頼し、更新された差分をレビューします。マージを承認する前に、必須のプルリクエストチェックが通過するまで待ちます。

## マージと公開を承認する

> [!WARNING]
> 次のプロンプトは、エージェントにレビュー済みのプルリクエストのマージ、リポジトリの Pages 設定変更、サイトの公開を承認する内容です。レビューとリポジトリおよびプルリクエストの確認が完了してから送信してください。承認設定によっては、確認プロンプトなしでこれらの操作が実行される場合があります。

`<PR_NUMBER>` をレビューしたプルリクエスト番号に置き換えて、別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされた Space Quiz のプルリクエスト、Build website、Upload artifact、Deploy to Pages の各ステップが成功した GitHub Actions の Deploy website 実行、および公開された Space Quiz を示す 3 段階図。](../../../_images/first-steps-app-pages-deploy.svg)

## 公開を確認する

1. GitHub Actions の公開実行が成功するまで進捗を確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages を有効化またはプルリクエストをマージできない場合は、エージェントが提示する具体的な手順に従います。公開が成功してサイトが読み込まれるまで、タスクは完了したとはみなさないでください。

## まとめと次のステップ

Space Quiz を公開サイトとして利用できるようになり、エージェントの報告だけに頼らず公開処理を確認しました。[レッスン 13: レビューと次のステップ][next-lesson]に進みます。

[next-lesson]: ../13-review/
