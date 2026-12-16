---
title: "実世界の開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成されたアプリケーション、共有バックログを使いながら、ソフトウェア開発ライフサイクル全体で GitHub Copilot を確認します。変更の計画、コードの作成、動作のテスト、プルリクエストのレビュー、エージェントを使った作業管理を反復的に行います。

## シナリオ

ボードゲームのクラウドファンディングを開発者向けテーマで提供する架空の企業 Tailspin Toys に、新しい開発者として所属します。チームのバックログは GitHub Issues に登録済みで、すぐに作業を選べます。フィルターやページネーションなどの機能改善に加え、アクセシビリティやコーディング規約などの品質改善も含まれています。

## 環境を選択する

GitHub Copilot は作業環境を問いません。構築方法に合った環境を選択してください。各ワークショップはそれぞれ独立したセットアップで始まり、共有の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使用します。Plan モードと Autopilot モード、指示、スキル、カスタムエージェント、Playwright MCP、Agent Merge、実用的なスラッシュコマンドを活用します。

### [GitHub Copilot app][app]

並列エージェントセッションを実行し、セッションモードを切り替え、キャンバスで共同作業し、デスクトップアプリから GitHub Issues とプルリクエストを管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub Issues を非同期エージェントに割り当て、作業をガイドし、進捗を監視し、エージェントが作成するプルリクエストをレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使用します。エディターを離れることなく、Copilot Chat のエージェントモード、MCP サーバー、カスタムエージェントを活用します。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
