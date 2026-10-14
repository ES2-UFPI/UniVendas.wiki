## Sprint 1: planejamento

| | |
|---|---|
| **Período** | 15/10/2026 a 22/10/2026 (1 semana) |
| **Líder da sprint** | [Antonio Inácio](https://github.com/antonioinaciodev) |
| **Equipe** | [Maria Eduarda](https://github.com/DudaGomes), [Antonio Inácio](https://github.com/antonioinaciodev), [João Marcelo](https://github.com/joaozin3661) |
| **Capacidade** | Cerca de 1h30 por pessoa por dia útil, em 6 dias úteis: aproximadamente 27 horas da equipe |
| **Quadro** | [GitHub Project UniVendas](LINK_DO_QUADRO) |
| **Backlog** | [Product Backlog](Product-Backlog) |

### Meta da sprint

Ao fim da sprint, o UniVendas está publicado no Netlify e qualquer pessoa consegue **criar uma conta, entrar e se tornar vendedora**, cadastrando nome, descrição, foto e contato. É a base sobre a qual a Sprint 2 constrói a presença em tempo real e o mapa.

### Itens selecionados

As histórias seguem a ordem de prioridade do [Product Backlog](Product-Backlog) e somam 21 pontos. O trabalho técnico que toda a equipe precisa para começar (configurar o projeto, o banco e a publicação no Netlify) entrou como atividades da US01, que é a primeira história que depende dele. Por isso a US01 é a maior da sprint. A presença no campus (US04), que é a história de maior valor, depende das três e por isso fica para a Sprint 2.

| Prioridade | ID | História | Pontos | Issue |
|---|---|---|---|---|
| 1 | US01 | Criar conta com e-mail e senha | 8 | [#5](https://github.com/ES2-UFPI/UniVendas/issues/5) |
| 2 | US02 | Entrar e sair da conta | 5 | [#6](https://github.com/ES2-UFPI/UniVendas/issues/6) |
| 3 | US03 | Criar perfil de vendedor ambulante | 8 | [#7](https://github.com/ES2-UFPI/UniVendas/issues/7) |

### Atividades

Cada história foi quebrada em atividades menores. Cada atividade é uma sub-issue da história no GitHub. A coluna **Estimativa** é preenchida no Planning Poker.

**US01. Criar conta com e-mail e senha**

| # | Atividade | Estimativa | Responsável | Issue |
|---|---|---|---|---|
| US01.1 | Criar o projeto com Vite (template React + TypeScript) e a estrutura de pastas `core/` e `features/` | | | [#24](https://github.com/ES2-UFPI/UniVendas/issues/24) |
| US01.2 | Instalar e configurar o Tailwind CSS | | | [#25](https://github.com/ES2-UFPI/UniVendas/issues/25) |
| US01.3 | Configurar ESLint e Prettier | | | [#26](https://github.com/ES2-UFPI/UniVendas/issues/26) |
| US01.4 | Configurar Vitest e Testing Library, com um teste de exemplo | | | [#27](https://github.com/ES2-UFPI/UniVendas/issues/27) |
| US01.5 | Configurar o `vite-plugin-pwa` (manifest, ícones e nome do app) | | | [#28](https://github.com/ES2-UFPI/UniVendas/issues/28) |
| US01.6 | Criar os workflows do GitHub Actions: lint, testes e build em PRs e na `main`, e uma consulta agendada a cada 3 dias que impede o Supabase gratuito de pausar | | | [#29](https://github.com/ES2-UFPI/UniVendas/issues/29) |
| US01.7 | Ligar o repositório ao Netlify, cadastrar as variáveis de ambiente do Supabase e criar o arquivo `_redirects` | | | [#30](https://github.com/ES2-UFPI/UniVendas/issues/30) |
| US01.8 | Criar o projeto no Supabase e configurar o Supabase CLI no repositório | | | [#31](https://github.com/ES2-UFPI/UniVendas/issues/31) |
| US01.9 | Escrever a migração da tabela `perfis`, com a política RLS e o trigger que cria o perfil quando um usuário se cadastra | | | [#33](https://github.com/ES2-UFPI/UniVendas/issues/33) |
| US01.10 | Gerar `types/database.types.ts` com `supabase gen types typescript` (gerar de novo a cada migração) | | | [#36](https://github.com/ES2-UFPI/UniVendas/issues/36) |
| US01.11 | Implementar o `SupabaseService` (Singleton) lendo as variáveis de ambiente | | | [#37](https://github.com/ES2-UFPI/UniVendas/issues/37) |
| US01.12 | Criar a interface `AuthRepository` e o método `cadastrar` no `SupabaseAuthRepository` | | | [#41](https://github.com/ES2-UFPI/UniVendas/issues/41) |
| US01.13 | Criar o `useAuthViewModel` com as validações de e-mail e senha, e seus testes | | | [#42](https://github.com/ES2-UFPI/UniVendas/issues/42) |
| US01.14 | Criar a tela de cadastro | | | [#43](https://github.com/ES2-UFPI/UniVendas/issues/43) |

**US02. Entrar e sair da conta**

| # | Atividade | Estimativa | Responsável | Issue |
|---|---|---|---|---|
| US02.1 | Configurar as rotas com React Router, incluindo a rota protegida que exige login | | | [#38](https://github.com/ES2-UFPI/UniVendas/issues/38) |
| US02.2 | Criar o layout base mobile, com a barra de navegação | | | [#39](https://github.com/ES2-UFPI/UniVendas/issues/39) |
| US02.3 | Criar a store de sessão com Zustand e o tratamento padrão de erros | | | [#40](https://github.com/ES2-UFPI/UniVendas/issues/40) |
| US02.4 | Implementar `entrar`, `sair` e `aoMudarUsuario` no repositório | | | [#44](https://github.com/ES2-UFPI/UniVendas/issues/44) |
| US02.5 | Criar a tela de login e o botão de sair, com a sessão mantida ao reabrir o app | | | [#45](https://github.com/ES2-UFPI/UniVendas/issues/45) |

**US03. Criar perfil de vendedor ambulante**

| # | Atividade | Estimativa | Responsável | Issue |
|---|---|---|---|---|
| US03.1 | Escrever a migração das tabelas `vendedores` e `contatos`, com as restrições | | | [#32](https://github.com/ES2-UFPI/UniVendas/issues/32) |
| US03.2 | Escrever as políticas RLS de `vendedores` e `contatos` | | | [#34](https://github.com/ES2-UFPI/UniVendas/issues/34) |
| US03.3 | Criar o bucket de fotos no Storage, com a política de acesso (só o dono envia, só imagens de até 2 MB) | | | [#35](https://github.com/ES2-UFPI/UniVendas/issues/35) |
| US03.4 | Criar no domínio as classes `Vendedor`, `VendedorAmbulante`, `Contato` e `VendedorFactory` (Simple Factory), com testes da fábrica | | | [#46](https://github.com/ES2-UFPI/UniVendas/issues/46) |
| US03.5 | Criar a interface `VendedorRepository` e o `SupabaseVendedorRepository` (criar perfil, contatos e enviar foto) | | | [#47](https://github.com/ES2-UFPI/UniVendas/issues/47) |
| US03.6 | Criar o `useCadastroVendedorViewModel` com as validações (nome, ao menos um contato, telefone no formato 55 + DDD), e seus testes | | | [#48](https://github.com/ES2-UFPI/UniVendas/issues/48) |
| US03.7 | Criar a tela "Quero vender", com o formulário e a compressão da foto | | | [#49](https://github.com/ES2-UFPI/UniVendas/issues/49) |

### Como estimar (Planning Poker)

1. A equipe usa a escala 1, 2, 3, 5, 8 e 13, com cartas ou um site gratuito de Planning Poker.
2. Para cada atividade, todos votam ao mesmo tempo, sem mostrar antes.
3. Quem deu o maior e o menor voto explica o motivo, e a equipe vota de novo até convergir.
4. O valor final vai para a coluna **Estimativa** e para a issue.

### Ordem de execução

US01.1 (projeto Vite) e US01.8 (projeto Supabase) não dependem de nada e começam no primeiro dia, em paralelo. As migrações da US03 (US03.1 a US03.3) dependem só da US01.8 e também podem começar cedo. Os repositórios, ViewModels e telas da US02 e da US03 dependem do `SupabaseService` (US01.11).

### Definição de pronto

Uma atividade só está pronta quando:

- o código está num pull request revisado e aprovado por outro membro da equipe;
- o pipeline (lint, testes e build) passou;
- o critério de aceitação do item foi conferido no app publicado no Netlify;
- a wiki foi atualizada, se a mudança alterou a arquitetura.

### Riscos

| Risco | O que fazer |
|---|---|
| A equipe ainda está aprendendo React, TypeScript e Supabase | Seguir os [Tutoriais](Tutoriais) e começar pelas atividades de configuração da US01, que servem de exemplo para as demais |
| A semana é curta | Se faltar tempo, a US03 passa para a Sprint 2, e a meta mínima vira "criar conta e entrar no app publicado" |
| O código gerado por LLM pode ser difícil de explicar | Todo PR é revisado por outro membro, que precisa entender e conseguir explicar o código antes de aprovar |
