## Sprint 1: planejamento

| | |
|---|---|
| **Período** | 15/10/2026 a 22/10/2026 (1 semana) |
| **Líder da sprint** | [Antonio Inácio](https://github.com/antonioinaciodev) |
| **Equipe** | [Maria Eduarda](https://github.com/DudaGomes), [Antonio Inácio](https://github.com/antonioinaciodev), [João Marcelo](https://github.com/joaozin3661) |
| **Capacidade** | Cerca de 1h30 por pessoa por dia útil, em 6 dias úteis: aproximadamente 27 horas da equipe |
| **Quadro** | _link do GitHub Project (a criar)_ |
| **Backlog** | [Product Backlog](Product-Backlog) |

### Meta da sprint

Ao fim da sprint, o UniVendas está publicado no Netlify e qualquer pessoa consegue **criar uma conta, entrar e se tornar vendedora**, cadastrando nome, descrição, foto e contato. É a base sobre a qual a Sprint 2 constrói a presença em tempo real e o mapa.

### Itens selecionados

Os itens seguem a ordem de prioridade do [Product Backlog](Product-Backlog). Somam 20 pontos, o que cabe na capacidade de uma equipe iniciante numa semana. A presença no campus (US04), que é o item de maior valor, depende de todos eles e por isso fica para a Sprint 2.

| Prioridade | ID | Item | Pontos | Issues |
|---|---|---|---|---|
| 1 | T01 | Configurar o projeto | 3 | _a criar_ |
| 2 | T02 | Integração e entrega contínuas | 2 | _a criar_ |
| 3 | T03 | Banco de dados da Sprint 1 | 3 | _a criar_ |
| 4 | T04 | Módulo Core | 3 | _a criar_ |
| 5 | US01 | Criar conta com e-mail e senha | 2 | _a criar_ |
| 6 | US02 | Entrar e sair da conta | 2 | _a criar_ |
| 7 | US03 | Criar perfil de vendedor ambulante | 5 | _a criar_ |

### Atividades

Cada item foi quebrado em atividades menores. Cada atividade vira uma issue no GitHub, ligada ao item no quadro. A coluna **Estimativa** é preenchida no Planning Poker.

**T01. Configurar o projeto**

| # | Atividade | Estimativa | Responsável | Issue |
|---|---|---|---|---|
| T01.1 | Criar o projeto com Vite (template React + TypeScript) e a estrutura de pastas `core/` e `features/` | | | |
| T01.2 | Instalar e configurar o Tailwind CSS | | | |
| T01.3 | Configurar ESLint e Prettier | | | |
| T01.4 | Configurar Vitest e Testing Library, com um teste de exemplo | | | |
| T01.5 | Configurar o `vite-plugin-pwa` (manifest, ícones e nome do app) | | | |

**T02. Integração e entrega contínuas**

| # | Atividade | Estimativa | Responsável | Issue |
|---|---|---|---|---|
| T02.1 | Criar o workflow do GitHub Actions que roda lint, testes e build em PRs e na `main` | | | |
| T02.2 | Ligar o repositório ao Netlify, cadastrar as variáveis de ambiente do Supabase e criar o arquivo `_redirects` | | | |

**T03. Banco de dados da Sprint 1**

| # | Atividade | Estimativa | Responsável | Issue |
|---|---|---|---|---|
| T03.1 | Criar o projeto no Supabase e configurar o Supabase CLI no repositório | | | |
| T03.2 | Escrever a migração das tabelas `perfis`, `vendedores` e `contatos`, com as restrições | | | |
| T03.3 | Criar o trigger que gera o registro em `perfis` quando um usuário se cadastra | | | |
| T03.4 | Escrever as políticas RLS das três tabelas | | | |
| T03.5 | Criar o bucket de fotos no Storage, com a política de acesso (só o dono envia, só imagens de até 2 MB) | | | |
| T03.6 | Gerar `types/database.types.ts` com `supabase gen types typescript` | | | |

**T04. Módulo Core**

| # | Atividade | Estimativa | Responsável | Issue |
|---|---|---|---|---|
| T04.1 | Implementar o `SupabaseService` (Singleton) lendo as variáveis de ambiente | | | |
| T04.2 | Configurar as rotas com React Router, incluindo a rota protegida que exige login | | | |
| T04.3 | Criar o layout base mobile, com a barra de navegação | | | |
| T04.4 | Criar a store de sessão com Zustand e o tratamento padrão de erros | | | |

**US01. Criar conta com e-mail e senha**

| # | Atividade | Estimativa | Responsável | Issue |
|---|---|---|---|---|
| US01.1 | Criar a interface `AuthRepository` e o método `cadastrar` no `SupabaseAuthRepository` | | | |
| US01.2 | Criar o `useAuthViewModel` com as validações de e-mail e senha, e seus testes | | | |
| US01.3 | Criar a tela de cadastro | | | |

**US02. Entrar e sair da conta**

| # | Atividade | Estimativa | Responsável | Issue |
|---|---|---|---|---|
| US02.1 | Implementar `entrar`, `sair` e `aoMudarUsuario` no repositório | | | |
| US02.2 | Criar a tela de login e o botão de sair, com a sessão mantida ao reabrir o app | | | |

**US03. Criar perfil de vendedor ambulante**

| # | Atividade | Estimativa | Responsável | Issue |
|---|---|---|---|---|
| US03.1 | Criar no domínio as classes `Vendedor`, `VendedorAmbulante`, `Contato` e `VendedorFactory` (Simple Factory), com testes da fábrica | | | |
| US03.2 | Criar a interface `VendedorRepository` e o `SupabaseVendedorRepository` (criar perfil, contatos e enviar foto) | | | |
| US03.3 | Criar o `useCadastroVendedorViewModel` com as validações (nome, ao menos um contato, telefone no formato 55 + DDD), e seus testes | | | |
| US03.4 | Criar a tela "Quero vender", com o formulário e a compressão da foto | | | |

### Como estimar (Planning Poker)

1. A equipe usa a escala 1, 2, 3, 5, 8 e 13, com cartas ou um site gratuito de Planning Poker.
2. Para cada atividade, todos votam ao mesmo tempo, sem mostrar antes.
3. Quem deu o maior e o menor voto explica o motivo, e a equipe vota de novo até convergir.
4. O valor final vai para a coluna **Estimativa** e para a issue.

### Ordem de execução

T01 e T03 não dependem de nada e podem começar no primeiro dia, em paralelo. T02 e T04 dependem de T01. As histórias US01 a US03 dependem de T03 e T04.

### Definição de pronto

Uma atividade só está pronta quando:

- o código está num pull request revisado e aprovado por outro membro da equipe;
- o pipeline (lint, testes e build) passou;
- o critério de aceitação do item foi conferido no app publicado no Netlify;
- a wiki foi atualizada, se a mudança alterou a arquitetura.

### Riscos

| Risco | O que fazer |
|---|---|
| A equipe ainda está aprendendo React, TypeScript e Supabase | Seguir os [Tutoriais](Tutoriais) e começar pelos itens técnicos, que servem de exemplo para os demais |
| A semana é curta | Se faltar tempo, a US03 passa para a Sprint 2, e a meta mínima vira "criar conta e entrar no app publicado" |
| O código gerado por LLM pode ser difícil de explicar | Todo PR é revisado por outro membro, que precisa entender e conseguir explicar o código antes de aprovar |
