---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

No modo agente, o Copilot explora o código, propõe alterações, edita arquivos e executa comandos. O Copilot Chat no VS Code mostra cada chamada de ferramenta e cada alteração de arquivo. Você pode revisar cada diff, aceitar ou rejeitar alterações individuais e direcionar a conversa.

Neste exercício, você:

- monitorará o trabalho do agente de acessibilidade em tempo real;
- revisará e aceitará edições propostas;
- direcionará o agente para adicionar um modo claro junto ao modo de alto contraste.

## Cenário

O agente personalizado está implementando o modo de alto contraste. Enquanto o trabalho está em andamento, a equipe de design solicita também um modo claro. Em vez de iniciar uma nova conversa, você direcionará a sessão existente.

## Monitore o progresso do Copilot

1. Volte à visualização do Copilot Chat.
2. Observe as leituras de arquivo, chamadas de ferramenta e edições propostas.
3. Para cada diff:
   - selecione **Keep** para aceitar;
   - selecione **Undo** para reverter.
4. Abra o indicador **Files changed** para ver todos os arquivos modificados.

> [!NOTE]
> Se uma ferramenta pedir permissão para executar um comando no terminal, aprove somente comandos confiáveis.

## Direcione o agente para adicionar o modo claro

1. No campo de entrada do Copilot Chat, envie:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. O agente continuará a partir do trabalho existente e proporá alterações para o modo claro.
3. Revise cada novo diff e use **Keep** ou **Undo**.
4. Se o agente seguir uma direção indesejada, use **Stop** e envie uma instrução mais clara.

## Revise o conjunto de alterações

Antes de fazer o commit:

1. Abra a visualização **Source Control**.
2. Revise todos os arquivos alterados.
3. Verifique atributos ARIA, navegação por teclado, HTML semântico e persistência no armazenamento local.
4. Quando estiver satisfeito, prepare e faça o commit das alterações.

## Resumo e próximos passos

Você monitorou e direcionou uma sessão em andamento, revisou edições de arquivo e enviou prompts de acompanhamento sem perder o contexto.

Nesta lição, você explorou:

- monitoramento em tempo real;
- aceitação e rejeição de edições;
- direção de uma sessão com prompts de acompanhamento.

Na [próxima lição][next-lesson], você publicará o trabalho de acessibilidade como pull request e revisará as alterações do agente.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
