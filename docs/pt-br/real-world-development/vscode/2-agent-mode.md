---
title: "Exercício 2 - Adicionar novas funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Atualizações simples em um aplicativo podem exigir alterações em vários arquivos e a execução de testes. O modo agente do Copilot atua de forma mais autônoma no IDE: explora a estrutura do projeto, realiza atualizações, executa tarefas como testes e corrige erros encontrados.

> [!NOTE]
> O modo agente do Copilot funciona no IDE, permitindo ciclos rápidos de feedback e interação. O agente de nuvem trabalha de forma assíncrona por meio de issues e pull requests.

Neste exercício, você aprenderá como o modo agente pode:

- explorar o projeto e identificar arquivos relevantes;
- implementar recursos na interface e na camada de dados;
- revisar alterações e testes antes do merge.

## Cenário

À medida que a lista de jogos cresce, os usuários precisam filtrar por categoria e editora. Você já adicionou um auxiliar de editoras no exercício anterior e agora concluirá o restante da camada de dados, da interface e dos testes.

## Executar o site Tailspin Toys

1. Volte ao codespace. Você deve estar em `main`.
2. Abra um terminal e crie uma branch:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicie o site:

   ```bash
   npm run dev
   ```

4. Abra o endereço `http://localhost:4321` no terminal. Em um codespace, o endereço local será encaminhado para uma URL privada.

## Explore o backlog com o Copilot

1. Selecione **Agent** no seletor de agentes do Copilot Chat.
2. Selecione o modelo indicado no exercício disponível no seu ambiente.
3. Peça ao Copilot que liste e priorize o backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

## Revise os arquivos de instruções

Revise `.github/instructions/ui.instructions.md` para entender a arquitetura, os princípios de design, testabilidade e acessibilidade e os links para instruções específicas.

## Implementar a funcionalidade de filtragem

O recurso exigirá:

- adicionar ou ajustar a lógica de filtragem em `src/lib/`;
- adicionar ou atualizar testes;
- atualizar a página de listagem de jogos.

1. Selecione **Add Context** → **Instructions** → **ui**.
2. Confirme que **Agent** está selecionado.
3. Peça ao Copilot que implemente o recurso:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

4. Observe o Copilot explorar o projeto, localizar os arquivos, modificar o código e executar testes.
5. Selecione **Continue** quando solicitado para executar testes.
6. Explore o código gerado e revise possíveis problemas.
7. Confirme o recurso no navegador e selecione **Keep** no Copilot Chat.

## Resumo e próximos passos

Nesta lição, você viu como o modo agente do Copilot pode implementar recursos entre interface, camada de dados e testes.

Agora [teste o recurso com o servidor Playwright MCP][next-lesson] e abra um pull request.

## Exercício opcional — implementar paginação

Usando o que aprendeu, peça ao Copilot que implemente paginação na lista de jogos. Defina se o usuário poderá escolher o tamanho da página ou se ele será fixo e siga as instruções existentes.

## Recursos

- [Modos perguntar, editar e agente do Copilot][choose-mode]
- [Modo agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
