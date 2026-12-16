---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、環境を準備します。Tailspin Toys リポジトリのコピーを作成し、指示ファイルの編集と cloud agent が生成した作業のレビューに使用できる [Codespace][codespaces] を起動します。

## ラボリポジトリをセットアップする

作成したコードを保存するリポジトリのコピーを作るには、[テンプレート][template-repository]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれており、演習を進める間に使用します。

1. 新しいブラウザウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. ラボリポジトリのページで **Use this template** ボタンを選択し、リポジトリのコピーを作成します。続いて **Create a new repository** を選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントでワークショップを受講している場合は、メンターから提供された手順に従います。それ以外の場合は、GitHub Copilot を利用できる組織に新しいリポジトリを作成します。

    ![リポジトリテンプレートの設定](../../../_images/ex0-repository-settings.png)

4. 後で参照するため、作成したリポジトリのパス（**organization-or-user-name/repository-name**）をメモします。

## Codespace を作成する

続いて Codespace を使用してラボの演習を進めます。

[GitHub Codespaces][codespaces] はブラウザー上でコードの作成、実行、デバッグができるクラウド型の開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする機能豊富な IDE を提供します。

1. 新しく作成したリポジトリを開きます。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンで新しい Codespace を作成します。

    ![新しい Codespace を作成](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかりますが、すべてのサービスを手動でインストールする場合よりもずっと速いです。この間に GitHub Copilot の他の機能を確認して構いません。

> [!CAUTION]
> 後の演習でこの Codespace を使用します。今はブラウザーのタブで開いたままにしておいてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] 内で実行できます。どちらでもスムーズに進められるよう必要な前提環境が揃います。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、プロンプトが表示されたら **Reopen in Container** を選択します。VS Code は Codespace と同じ dev container を構築します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## まとめ

ラボリポジトリのコピーと Codespace を作成しました。これから Copilot cloud agent と連携して作業を進めます。

## 次のステップ

cloud agent が従うカスタム指示を追加します。[演習 1 - カスタム指示][next-lesson]に進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
