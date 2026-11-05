# Definition of Done

Combinado da equipe sobre quando um trabalho está pronto. Vale para todas as tarefas e histórias a partir da Sprint 1.

## Tarefa pronta

Uma tarefa (issue do tipo Task, título `[USxx] ...` ou `[BASE] ...`) está pronta quando:

1. Faz o que pede o "Pronto quando" da issue.
2. Está numa branch própria (`tipo/numero-descricao`, a partir da `dev` atualizada) com pull request para a `dev`.
3. O pull request tem o título igual ao da tarefa e `Closes #N` na descrição, sendo N o número da tarefa.
4. `npm run lint`, `npm run format:check`, `npm test` e `npm run build` passam na máquina de quem fez e no CI do GitHub Actions.
5. Regras de negócio novas (pastas `domain` e view models) têm testes no Vitest.
6. Se mexeu no banco, tem uma migração nova em `supabase/migrations` e os tipos foram gerados de novo com `npm run db:types`.
7. Não tem chave nem segredo no código, nos commits ou nas issues.
8. Outro membro revisou, rodou o projeto na própria máquina e aprovou. Rodízio: João revisa Antonio, Duda revisa João, Antonio revisa Duda.
9. Foi feito o merge na `dev` e a tarefa foi para Done no quadro.

## História pronta

Uma história (`USxx - ...`) está pronta quando:

1. Todas as sub-issues estão em Done.
2. Os critérios de aceitação do [[Product Backlog|Product Backlog]] foram conferidos no app rodando a partir da `dev` (`npm run build` e `npm run preview`) e, depois da release, de novo no app publicado no Netlify.
3. A história foi fechada no GitHub. O GitHub não fecha a história sozinho.

## Branches e releases

- `dev` é a branch padrão: todo pull request de tarefa aponta para ela.
- `main` só recebe o pull request de release (`dev` → `main`, título `Release vX.Y.Z`) no fim da sprint. O Netlify publica só a `main`.
- Depois do merge da release: tag e release `vX.Y.Z` no GitHub e conferência do app publicado.

## Regras do quadro

- Quadro: https://github.com/orgs/ES2-UFPI/projects/132
- Status: Backlog → Sprint Backlog → In Progress → In Review → Done.
- Pegou uma tarefa: coloque seu nome em Assignees e mova para **In Progress**.
- Abriu o pull request: mova a tarefa para **In Review**. No merge, o `Closes #N` fecha a tarefa e ela vai para Done sozinha.
- Nova tarefa: **Create sub-issue** na história, título `[USxx] o que fazer`, tipo Task, uma etiqueta de área (`frontend`, `backend`, `infra` ou `documentation`) e o milestone `Sprint N`.
- Descartar uma tarefa: tire da história (**Remove sub-issue**) e do milestone antes de fechar como **Close as not planned**.
- Não mexa em Priority nem em Estimate das histórias sem combinar com o líder da sprint.

## Onde está no repositório

- O checklist do pull request (`.github/pull_request_template.md`) aparece sozinho em todo pull request novo e repete os itens da tarefa pronta.
- O [CONTRIBUTING.md](https://github.com/ES2-UFPI/UniVendas/blob/main/CONTRIBUTING.md) tem a mesma lista, junto com o padrão de branches e commits.
