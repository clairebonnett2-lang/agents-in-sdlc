---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Os agentes personalizados][custom-agents-concept] no GitHub Copilot permitem criar assistentes especializados para tarefas ou domínios específicos. Ao defini-los por meio de arquivos Markdown na pasta `.github/agents`, você fornece instruções focadas, melhores práticas e padrões de codificação.

Os arquivos têm frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento e a expertise do agente.

> [!NOTE]
> Não há uma única forma correta de criar um agente personalizado. Teste e faça iterações para encontrar o que funciona melhor.

## Cenário

A Tailspin Toys quer garantir que sua plataforma seja acessível a todos os usuários. A equipe solicitou um modo de alto contraste que possa ser ativado e desativado. Neste exercício, você revisará o agente de acessibilidade existente e o usará no Copilot Chat.

## Revise o agente personalizado de acessibilidade

1. Volte ao codespace e crie uma branch a partir de `main`:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abra `.github/agents/accessibility.md`.
3. Observe os campos YAML `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` são obrigatórios.

4. Examine as responsabilidades principais, melhores práticas, exemplos de HTML/CSS/JavaScript e armadilhas comuns.

## Use o agente personalizado no Copilot Chat

O VS Code mostra os agentes personalizados definidos em `.github/agents` no seletor de agentes do Copilot Chat.

1. Selecione **Agent** no seletor do chat.
2. Selecione **Accessibility agent** na lista.
3. Envie o prompt:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. O Copilot explorará o código, proporá alterações e aplicará edições aos arquivos.
5. Revise as alterações à medida que aparecerem e observe o indicador **Files changed**.

## Resumo e próximos passos

Nesta lição, você revisou e usou um agente personalizado de acessibilidade no Copilot Chat.

Em seguida, você [monitorará e direcionará o trabalho do agente][next-lesson], incluindo a adição de um modo claro.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]

---

| [← Lição anterior: Testar o recurso com o Playwright MCP][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
