---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos exercícios anteriores, você pediu ao agente de nuvem do Copilot que assumisse três tarefas separadas para melhorar a experiência do usuário e adicionar funcionalidades. Embora o agente de nuvem seja projetado para operar de forma assíncrona e autônoma, monitorar essas tarefas continua sendo importante.

Há várias ferramentas disponíveis para gerenciar tarefas atribuídas ao agente de nuvem, incluindo a [página de agentes][agents-page] no GitHub.com. Nesse central de controle, você pode ver todas as tarefas de agentes com pull requests (PRs) abertos, examinar as operações realizadas e até direcionar uma sessão em andamento.

Nesta lição, você:

- explorará a página de agentes para monitorar tarefas do agente de nuvem.
- direcionará uma sessão em andamento para solicitar funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a criação de um modo de alto contraste, a equipe decidiu que seria um bom momento para adicionar também um modo claro. Como o trabalho já estava atualizando o estilo do site e adicionando controles, pareceria lógico incluir essa funcionalidade. Você direcionará o trabalho do agente para que ele adicione o modo claro junto ao alto contraste.

## Revise as tarefas do agente de nuvem do Copilot

Vamos verificar o status atual de todas as tarefas atribuídas ao agente de nuvem do Copilot.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Você deverá ver as tarefas atribuídas ao Copilot, incluindo:
   - Atualização da documentação do código.
   - Geração de APIs para modificar jogos.
   - Adição de um modo de alto contraste ao site.
3. Selecione uma das tarefas em execução e revise as operações realizadas pelo Copilot.

> [!NOTE]
> As etapas exibidas variam conforme o estado do trabalho e a abordagem adotada pelo Copilot.

4. Observe também o painel de pull request (PR) à direita. Ele permite ver o PR e os arquivos alterados para monitoramento adicional.

## Direcione o agente de nuvem

Agora que você viu as tarefas ativas, vamos pedir ao Copilot que inclua o modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão relacionada à adição do modo de alto contraste. O título exato varia conforme o nome usado pelo Copilot e o estado do trabalho.

    ![Sessão de acessibilidade no central de controle](../../../_images/ex6-accessibility-session.png)

2. Observe a sessão por alguns minutos, até indicar que concluiu a configuração e iniciou o trabalho.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione o seguinte prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Tarefa do agente de nuvem com a caixa de diálogo de direção destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e o incorpora ao fluxo.

## Deixe o Copilot trabalhar

Como antes, o Copilot trabalhará na tarefa atualizada! Ele incorporará a nova solicitação ao fluxo depois de concluir a etapa específica em que estava trabalhando quando você enviou a mensagem.

## Resumo e próximos passos

Esta lição apresentou a página de agentes do Copilot, seu central para monitorar e orientar tarefas do agente de nuvem do GitHub Copilot. Com esse central de controle, você pode acompanhar todas as tarefas ativas e concluídas, revisar o trabalho realizado e redirecionar tarefas em andamento.

Você explorou:

- o central de controle e a página de agentes para monitorar tarefas do agente de nuvem.
- como redirecionar uma sessão em andamento para solicitar funcionalidade adicional.

Com o Copilot concluindo o trabalho nos recursos de acessibilidade, podemos voltar a atenção para [iterar nos pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
