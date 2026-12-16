---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Nesta trilha, você trabalhou com o GitHub Copilot em várias tarefas para melhorar a experiência do usuário e adicionar funcionalidades. Você pediu ao Copilot que adicionasse documentação ao código, criasse um recurso de jogos relacionados e implementasse recursos de acessibilidade, incluindo modos de alto contraste e claro. Agora você revisará as alterações e, se necessário, fornecerá feedback ao Copilot.

## Segurança e agente de nuvem do Copilot

Como o agente de nuvem executa suas tarefas de forma assíncrona e sem supervisão, certas restrições de segurança foram estabelecidas:

- O Copilot tem acesso de leitura ao repositório e acesso de gravação somente à branch usada para o código.
- O agente de nuvem é executado no GitHub Actions em um ambiente separado e temporário.
- Os workflows do GitHub Actions exigem aprovação humana antes da execução.
- [O acesso a recursos externos é limitado por padrão][agent-firewall].

## Revisar a documentação gerada

Comece examinando o primeiro pull request criado pelo agente de nuvem do Copilot.

1. Volte ao seu repositório no github.com.
2. Selecione **Pull Requests**.
3. Abra o pull request com título semelhante a **Add missing documentation**.
4. Selecione a guia **Files changed** e revise as alterações.
5. Procure comentários TSDoc, convenções de TypeScript e cabeçalhos de comentário. Eles vêm dos arquivos de instruções personalizados.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o pull request conterá o indicador **[WIP]**. Aguarde a conclusão da tarefa.

## Solicitar alterações ao GitHub Copilot

Você pode solicitar alterações marcando o Copilot em comentários ou comentários inline. Exemplos:

- Adicionar cabeçalhos de comentário no início de cada arquivo.
- Adicionar comentários TSDoc a arquivos TypeScript e Astro.
- Criar um README descrevendo a estrutura do aplicativo Astro.

Adicione um comentário, selecione **View Session** para acompanhar o trabalho e revise o novo commit.

## Revisar o recurso de jogos relacionados

1. Volte ao repositório no GitHub.
2. Selecione **Pull Requests**.
3. Abra o PR relacionado a jogos relacionados.
4. Selecione **Files changed** e revise o código gerado.
5. Opcional: troque para a branch no Codespace e execute o aplicativo:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Você pode iterar com o agente solicitando ajustes por meio de comentários na guia **Conversation**.

## Revisar os recursos de acessibilidade

Por fim, revise os recursos implementados pelo agente personalizado de acessibilidade.

1. Volte ao repositório no GitHub.
2. Abra o PR do modo de alto contraste.
3. Verifique:
   - componentes de alternância da interface;
   - uso de armazenamento local para persistir preferências;
   - alterações de CSS para os modos de alto contraste e claro;
   - atributos de acessibilidade, como rótulos ARIA;
   - código JavaScript/TypeScript que gerencia a troca de modos.
4. Revise as alterações e aprovações de workflow necessárias.

## Exercício opcional — continue delegando

Algumas ideias para novas issues:

- criar um formulário de interesse em apoiar um jogo na página de detalhes;
- implementar paginação na lista de jogos;
- adicionar validação de entrada e tratamento de erros aos auxiliares de acesso a dados.

## Resumo

Você concluiu a trilha do agente de nuvem. Ao longo destas lições, você:

- **inspecionou os arquivos de instruções personalizados**;
- **atribuiu issues ao agente de nuvem** e acompanhou o trabalho assíncrono;
- **criou e usou um agente personalizado** para acessibilidade;
- **usou a página de agentes do Copilot** para monitorar e direcionar sessões;
- **revisou e iterou nos pull requests** do agente de nuvem.

## Revisão e próximos passos

Se quiser continuar, as outras trilhas complementam o que você praticou aqui:

- 🖥️ **[Trilha do VS Code](../../vscode/)** — explore o modo agente do Copilot Chat e a integração MCP no IDE.
- 💻 **[Trilha da CLI](../../cli/)** — entregue alterações revisadas pelo terminal.

No seu próprio repositório, experimente atribuir issues de refatoração ou cobertura de testes e configurar `copilot-setup-steps.yml` para outra tecnologia.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas do workflow de configuração do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
