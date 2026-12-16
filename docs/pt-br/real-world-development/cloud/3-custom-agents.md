---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Os agentes personalizados][custom-agents-concept] no GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou domínios específicos dentro do fluxo de desenvolvimento. Ao definir agentes por meio de arquivos Markdown na pasta `.github/agents` do repositório, você pode fornecer ao Copilot instruções focadas, melhores práticas, padrões de codificação e conhecimento específico do domínio para orientar determinados tipos de trabalho com mais eficácia.

Os agentes personalizados são definidos por arquivos Markdown na pasta `.github/agents` do projeto ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento, a expertise e as instruções do agente.

### Agentes personalizados comparados a habilidades de agente

Há certa sobreposição entre agentes personalizados e [habilidades de agente][agent-skills-concept]. Ambos são definidos principalmente com arquivos Markdown e indicam à IA como realizar operações. A divisão mais clara é: um **agente personalizado** é o trabalhador, e as **habilidades** são ferramentas.

Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site com base em diretrizes de acessibilidade.

> [!NOTE]
> Não existe uma única forma “correta” de criar um agente personalizado. Como em tudo relacionado à IA, teste e faça iterações para encontrar o que funciona melhor em seus ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

## Cenário

A Tailspin Toys está comprometida em garantir que sua plataforma de financiamento coletivo seja acessível a todos os usuários, independentemente de suas habilidades ou preferências visuais. A equipe de design solicitou um modo de alto contraste que os usuários possam ativar e desativar.

Como a acessibilidade é crítica, você quer garantir que isso seja implementado rapidamente. Usará um agente personalizado para gerar a funcionalidade.

## Revise o agente personalizado de acessibilidade

Um agente personalizado já foi criado para acessibilidade. Vamos revisar seu conteúdo para entender como ele orientará o Copilot.

1. Volte ao codespace e revise o arquivo `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> O frontmatter com `name` e `description` é obrigatório para agentes personalizados.

3. Examine as seções seguintes, que destacam:
   - Responsabilidades principais ao gerar código para um site acessível.
   - Melhores práticas de acessibilidade.
   - Exemplos de código em HTML, CSS e JavaScript.
   - Lista de armadilhas e erros comuns.

## Crie e atribua uma issue

O Mission Control é o local central para trabalhar com todos os agentes do seu ambiente. Você pode atribuir tarefas ao Copilot cloud agent, monitorá-las e redirecioná-las.

1. Acesse seu repositório.
2. Selecione a guia Issues.
3. Selecione **New issue** para abrir a caixa de diálogo.
4. Selecione **Blank issue**.
5. Defina o título como `Add high contrast mode to website`.
6. Defina a descrição como:

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.
9. Selecione **Accessibility agent** na lista de agentes personalizados.
10. Selecione **Assign**.
11. O Copilot começa a executar a tarefa em segundo plano.

## Resumo e próximos passos

Esta lição apresentou os [agentes personalizados][custom-agents] no GitHub Copilot: assistentes de IA especializados adaptados a tarefas e domínios específicos. Com agentes personalizados, você pode codificar a expertise e os padrões da equipe em agentes reutilizáveis.

Você explorou:

- como agentes personalizados são definidos.
- como atribuir uma tarefa a um agente personalizado.

Agora você pode voltar a atenção para [monitorar e direcionar a sessão do agente][next-lesson] no Mission Control.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar o uso de agentes personalizados em sua organização][org-custom-agents]
- [Preparar o uso de agentes personalizados em sua empresa][enterprise-custom-agents]

---

| [← Lição anterior: Agente de nuvem do GitHub Copilot][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
