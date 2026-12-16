---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de começar os exercícios do VS Code, prepare tudo. Você criará sua própria cópia do repositório Tailspin Toys, iniciará um [codespace][codespaces] e confirmará que o GitHub Copilot Chat está ativo no editor.

## Configurar o repositório do laboratório

Crie uma instância a partir do [modelo][template-repository]. A nova instância conterá todos os arquivos necessários para o laboratório.

1. Em uma nova janela do navegador, acesse o [modelo Tailspin Toys][tailspin-template].
2. Selecione **Use this template** na página do repositório e depois **Create a new repository**.

    ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando de um evento liderado pelo GitHub ou Microsoft, siga as instruções dos mentores. Caso contrário, crie o repositório em uma organização em que tenha acesso ao GitHub Copilot.

    ![Configurações do repositório criado a partir do modelo](../../../_images/ex0-repository-settings.png)

4. Anote o caminho do repositório criado (**organization-or-user-name/repository-name**).

> [!NOTE]
> **Seu backlog está pronto**
>
> Ao criar o repositório a partir do modelo, um backlog de issues do GitHub é criado automaticamente. Você trabalhará com essas issues durante todo o workshop.

## Criar um codespace

O [GitHub Codespaces][codespaces] é um ambiente de desenvolvimento baseado em nuvem que permite escrever, executar e depurar código no navegador.

1. Acesse o repositório recém-criado.
2. Selecione o botão verde **Code**.
3. Selecione **Codespaces** e depois o botão **+** para criar um codespace.


> [!CAUTION]
> Deixe o codespace aberto em uma guia do navegador até precisar dele em outro exercício.

> [!NOTE]
> Este workshop pode ser executado em um codespace ou em um [dev container][dev-containers] local.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Usar o GitHub Copilot Chat e o modo agente

Para usar o modo agente do Copilot Chat, a extensão GitHub Copilot Chat já deve estar instalada no codespace.

> [!TIP]
> Se não estiver instalada, [instale-a pelo Marketplace do Visual Studio Code][copilot-chat-extension]. Também é possível abrir a visualização **Extensions**, pesquisar **GitHub Copilot Chat** e selecionar **Install**.

1. Volte ao codespace.
2. Se o Copilot Chat não estiver visível à direita, selecione o ícone **Copilot Chat** na parte superior.
3. Digite uma mensagem como "Hello world" na janela do Copilot Chat e pressione Enter.
4. Se solicitado, autentique-se com sua conta do GitHub.

    ![Exemplo de prompt de autenticação do Copilot Chat](../../../_images/ex1-copilot-authentication.png)

## Resumo

Parabéns, você criou uma cópia do repositório do laboratório e iniciou a configuração do codespace.

## Próximo passo

Vamos colocar o Copilot em ação no [Exercício 1 - Instruções personalizadas][next-lesson].

## Recursos

- [Visão geral do GitHub Codespaces][codespaces]
- [Criar um repositório a partir de um modelo][template-repository]
- [Começar a usar o Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
