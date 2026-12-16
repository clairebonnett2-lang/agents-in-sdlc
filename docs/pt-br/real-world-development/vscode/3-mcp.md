---
title: "Exercício 3 - Testar o recurso com o servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você criou o recurso de filtragem no modo agente. Antes de abrir um pull request, confirme que ele funciona no navegador. Conecte o **servidor Playwright MCP** e deixe o Copilot controlar um navegador real para testar o recurso e publicar a branch.

Neste exercício, você:

- aprenderá o que é o Model Context Protocol (MCP);
- adicionará o servidor Playwright MCP ao workspace;
- pedirá ao Copilot que teste manualmente a filtragem em um navegador;
- publicará a branch e abrirá um pull request.

## O que é o Model Context Protocol (MCP)?

O modo agente fica muito mais poderoso quando pode acessar recursos fora do editor. O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) permite que o Copilot se comunique com ferramentas e serviços externos.

Esses recursos são acessados por meio de um servidor MCP, que atua como ponte entre o agente e as ferramentas externas. Alguns servidores populares são:

- **[Servidor GitHub MCP](https://github.com/github/github-mcp-server)**: gerencia repositórios, issues e pull requests.
- **[Servidor Playwright MCP](https://github.com/microsoft/playwright-mcp)**: oferece automação de navegador.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência. Revise o código-fonte, confirme o publicador e considere as implicações de segurança antes de conceder acesso.

## Revise a configuração MCP

O arquivo `.vscode/mcp.json` configura os servidores disponíveis no workspace.

1. Abra `.vscode/mcp.json`.
2. Confirme que o servidor `github` já está configurado:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

## Adicione o servidor Playwright MCP

1. Adicione uma entrada `playwright` ao lado de `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Salve o arquivo.
3. Em `.vscode/mcp.json`, selecione **Start** acima da entrada `playwright` e confirme que confia no servidor.

## Teste o recurso de filtragem

Com o servidor conectado e o aplicativo em execução, peça ao Copilot que teste a filtragem:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot navegará pelas páginas, aplicará os filtros e apresentará um relatório. Compare o resultado com os critérios da issue.

> [!NOTE]
> O aplicativo deve estar disponível em `http://localhost:4321`. Se o servidor tiver sido interrompido, reinicie-o antes de enviar o prompt.

## Publique a branch e crie um pull request

1. No painel **Source Control**, revise as alterações.
2. Prepare as alterações selecionando **+**.
3. Gere uma mensagem de commit com o botão **Sparkle**.
4. Selecione **Publish** para enviar a branch.
5. No Copilot Chat, selecione **New Chat** e confirme que **Agent** está ativo.
6. Peça ao Copilot que encontre a issue de filtragem e crie o PR.
7. Abra o link gerado e revise o pull request, mas não faça o merge ainda.

## Resumo e próximos passos

Nesta lição, você:

- aprendeu o que é MCP e como servidores MCP ampliam o Copilot;
- adicionou o Playwright MCP ao workspace;
- testou a filtragem em um navegador;
- publicou a branch e abriu um pull request.

Em seguida, [crie um agente personalizado][next-lesson] para tarefas focadas como revisões de acessibilidade.

## Recursos

- [O que é MCP?][mcp-blog-post]
- [Servidor Microsoft Playwright MCP][playwright-mcp-server]
- [Servidor GitHub MCP][github-mcp-server]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
