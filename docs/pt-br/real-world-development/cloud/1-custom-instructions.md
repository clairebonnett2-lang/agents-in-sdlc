---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisa ser feita de uma forma específica — ou há informações de contexto que o Copilot deve conhecer — você deve garantir que esse contexto esteja acessível. Os [arquivos de instruções][instruction-files] são a forma de fornecer essa orientação, para que o Copilot compreenda não apenas *o que* você deseja que ele faça, mas *como* deseja que seja feito.

Neste exercício, você:

- explorará como contexto específico do projeto, diretrizes de codificação e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo de caminho.
- adicionará um novo padrão global ao arquivo `.github/copilot-instructions.md`.

> [!NOTE]
> Diferente das trilhas do VS Code e da CLI, você não executará um prompt de antes/depois aqui — o agente de nuvem do Copilot trabalha de forma assíncrona em issues do GitHub, portanto o impacto é mais difícil de demonstrar lado a lado em tempo real. Você verá a influência do arquivo de instruções mais adiante nesta trilha, ao revisar os pull requests produzidos pelo agente de nuvem.

## Arquivos de instruções

### Cenário

Como toda boa empresa de desenvolvimento, a Tailspin Toys tem um conjunto de diretrizes e requisitos para suas práticas de desenvolvimento. Eles incluem:

- A camada de dados deve sempre ter testes unitários.
- A interface deve usar modo escuro e uma aparência moderna.
- A documentação deve ser adicionada ao código na forma de comentários TSDoc.
- Um bloco de comentários deve ser adicionado no início de cada arquivo, descrevendo o que o arquivo faz.

Com os arquivos de instruções, você garante que o Copilot tenha as informações certas para executar as tarefas alinhadas às práticas destacadas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele compreenda melhor seu estilo de codificação e seus requisitos. É possível especificar convenências de codificação, bibliotecas e até os tipos de comentários preferidos.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em **toda** solicitação feita ao repositório.
- Arquivos `.github/instructions/*.instructions.md`, criados para tarefas ou tipos de arquivo específicos.

> [!NOTE]
> No IDE, os arquivos de instruções são usados para geração de código no Copilot Chat, mas não para conclusões ou sugestões de próxima edição.

## Explore os arquivos de instruções personalizadas deste projeto

Leia os arquivos de instruções fornecidos pelo repositório: há um arquivo central `.github/copilot-instructions.md` e uma coleção de arquivos `*.instructions.md`.

1. Abra `.github/copilot-instructions.md`.
2. Observe a descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra a pasta `.github/instructions` e examine os arquivos.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início e veja como ele limita as instruções a arquivos de teste TypeScript.
5. Abra `.github/instructions/drizzle.instructions.md` e examine os links para outros arquivos de instruções e arquivos existentes do projeto.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de codificação do projeto, mas ainda não exige documentação no código.

## Adicione um novo padrão ao repositório

Crie uma branch e adicione uma regra global exigindo comentários TSDoc e cabeçalhos de arquivo:

1. No terminal do codespace, crie e selecione uma nova branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Reabra `.github/copilot-instructions.md`.
3. Na seção **Code formatting requirements**, adicione imediatamente abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

## Faça commit, envie e mescle a atualização das instruções

O agente de nuvem lê os arquivos de instruções da branch usada pela issue. Quando atribuir uma issue ao Copilot no próximo exercício, ele começará em `main`, portanto suas alterações precisam estar em `main`.

1. Prepare e faça o commit:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra um pull request de `custom-instructions-cloud` para `main` no github.com e faça o merge.

> [!TIP]
> Para simplificar, você pode trabalhar diretamente em `main`; a branch existe para refletir o fluxo usado em um projeto real.

## Resumo e próximos passos

Você explorou como o Copilot recebe contexto dos arquivos de instruções deste projeto e adicionou um novo padrão global a `.github/copilot-instructions.md`. Esse padrão será usado nos pull requests gerados pelo agente de nuvem ao longo desta trilha.

Em seguida, você [atribuirá sua primeira issue ao agente de nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
