---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Os [arquivos de instruções][instruction-files] permitem fornecer orientação sobre a geração de código.

Neste exercício, você:

- explorará como contexto do projeto, diretrizes de codificação e padrões de documentação chegam ao Copilot;
- gerará o primeiro auxílio de dados para filtragem;
- adicionará um novo padrão global em `.github/copilot-instructions.md`;
- repetirá o prompt e observará o código seguir o novo padrão;
- fará commit das instruções e da alteração da filtragem em `main`.

> [!CAUTION]
> O código gerado pode variar entre os padrões definidos. O objetivo é observar a tendência após a atualização das instruções, não obter uma saída idêntica.

## Arquivos de instruções

Como toda boa empresa de desenvolvimento, a Tailspin Toys tem requisitos como:

- A camada de dados deve sempre ter testes unitários.
- A interface deve usar modo escuro e uma aparência moderna.
- A documentação deve ser adicionada ao código na forma de comentários TSDoc.
- Um bloco de comentários deve ser adicionado no início de cada arquivo.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, aplicado a todas as solicitações ao repositório;
- `.github/instructions/*.instructions.md`, aplicados a tarefas ou tipos de arquivo específicos.

> [!NOTE]
> No IDE, os arquivos de instruções são usados na geração de código pelo Copilot Chat, mas não para conclusões ou sugestões de próxima edição.

## Explore os arquivos de instruções

1. Abra `.github/copilot-instructions.md`.
2. Observe a descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
4. Abra `.github/instructions/drizzle.instructions.md` e examine os links para outros arquivos e exemplos existentes.

## Crie uma branch

1. Volte ao codespace.
2. Abra um novo terminal com <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e selecione uma branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Use o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abra o Copilot Chat**
>
> Abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

1. Feche as abas abertas anteriormente.
2. Abra `src/lib/publishers.ts`.
3. Selecione **Agent** no seletor de agentes.
4. Envie este prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explorará o projeto e poderá atualizar o auxiliar e seus testes.
6. Observe se o código fica sem comentários TSDoc ou cabeçalho de arquivo.

## Adicione um novo padrão ao repositório

1. Reabra `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**.
3. Adicione abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

## Repita o prompt e observe a mudança

1. No Copilot Chat, selecione **New Chat**.
2. Clique novamente em `src/lib/publishers.ts`.
3. Envie o mesmo prompt usado anteriormente.
4. Confirme que o novo arquivo inclui um comentário de cabeçalho e um comentário TSDoc no auxiliar.

## Faça commit e envie a branch

1. Abra um novo terminal.
2. Confirme as alterações com `git status`.
3. Prepare e faça o commit das instruções e dos arquivos alterados:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

## Crie e mescle um pull request

No Copilot Chat, peça ao agente para localizar a issue relacionada às instruções, criar um PR da branch atual e mesclá-lo em `main`. Depois, retorne ao `main` local e execute `git pull`.

Você criou e mesclou um pull request com a ajuda do GitHub Copilot.

## Resumo e próximos passos

Você explorou como o Copilot recebe contexto dos arquivos de instruções e viu o efeito da atualização em uma nova geração de código.

Em seguida, coloque essas instruções em ação no [modo agente][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[awesome-copilot]: https://github.com/github/awesome-copilot
