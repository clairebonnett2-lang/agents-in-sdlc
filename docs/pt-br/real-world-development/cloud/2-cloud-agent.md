---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Poucas organizações, ou nenhuma, não enfrentam dívidas técnicas. Isso pode incluir problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de recursos que ficaram no backlog por falta de tempo. O agente de nuvem do GitHub Copilot foi criado para realizar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Quando o agente conclui o trabalho, ele gera um PR em rascunho pronto para revisão humana.

Você explorará os seguintes conceitos com o agente de nuvem do Copilot:

- personalizar o ambiente usado para gerar código;
- garantir que as operações sejam realizadas com segurança;
- a importância de issues claramente delimitadas;
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys deseja resolver parte da dívida técnica. Os contratantes que criaram a primeira versão deixaram a documentação em péssimo estado — ela está completamente ausente. Como primeiro passo, a equipe deseja que comentários TSDoc sejam adicionados a todas as funções exportadas da aplicação.

Além disso, a equipe de design quer melhorar a descoberta de jogos. Cada página de detalhes deve mostrar jogos relacionados — outros títulos da mesma categoria — para que as pessoas continuem navegando.

## Apresentação do agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, como um desenvolvedor humano. Você pode atribuir uma [issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria um pull request em rascunho, configura um ambiente e começa a trabalhar.

## A importância de instruções bem delimitadas

Não há mágica no GitHub Copilot: você não pode deixar de pensar. Até operações aparentemente simples têm complexidade. [Delimite bem as tarefas][cloud-agent-best-practices] e trate o agente como um par programador de IA.

## Instruções personalizadas neste repositório

Exercícios anteriores apresentaram instruções personalizadas e como elas orientam o Copilot. Antes de atribuir trabalho ao agente de nuvem, faça uma leitura rápida dos arquivos de instruções já incluídos no repositório:

- `.github/copilot-instructions.md`
- `.github/instructions/unit-tests.instructions.md`

Observe como o campo `applyTo` limita as instruções a arquivos de teste específicos.

## Configurar o ambiente de desenvolvimento

Criar código exige um ambiente específico e scripts de configuração. O agente de nuvem usa o [GitHub Actions][github-actions]. Um [workflow de configuração especial][setup-workflow] pode ser configurado em `.github/workflows/copilot-setup-steps.yml` para executar antes de o agente começar.

## Adicionar documentação

A documentação é uma forma comum de dívida técnica. Para atribuir uma issue ao agente de nuvem:

1. Acesse seu repositório no github.com.
2. Selecione **Issues** e depois **New issue**.
3. Selecione **Blank issue**.
4. Defina o título como `Code lacks documentation`.
5. Defina a descrição com o requisito de incluir comentários TSDoc em funções e métodos úteis.
6. Selecione **Create**.
7. À direita, selecione **Assign to Copilot**.
8. Selecione **Assign**.

Na página do pull request, acompanhe o progresso do agente e selecione **View session** para examinar a sessão ao vivo.

## Adicionar uma seção de jogos relacionados

Enquanto o agente trabalha na documentação, você pode atribuir outra tarefa:

1. Acesse o repositório no github.com.
2. Crie uma nova issue em branco.
3. Defina o título como `Show related games on the game details page`.
4. Use uma descrição com estes requisitos:
   - adicionar um auxiliar de acesso a dados em `src/lib/` que retorne outros jogos da mesma categoria, excluindo o jogo atual;
   - mostrar uma seção **Related games** na página de detalhes;
   - tratar o caso em que não há jogos relacionados;
   - criar testes unitários para o novo auxiliar;
   - garantir que todos os testes passem antes da criação do PR.
5. Atribua a issue ao Copilot.

## Resumo e próximos passos

Esta lição apresentou o [agente de nuvem do GitHub Copilot][copilot-agents]. Com ele, você pode atribuir issues para execução assíncrona e tratar dívidas técnicas, criar novos recursos ou migrar código.

Com o agente trabalhando em segundo plano, vamos voltar a atenção para a criação e o uso de agentes personalizados. [O agente de nuvem também pode usar servidores MCP][cloud-agent-mcp].

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
