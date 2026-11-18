# Visão geral

O período tem **duas sprints e uma semana de melhorias**. As histórias do [Product Backlog](Product-Backlog) seguem a ordem de prioridade, com as funções centrais primeiro. A Sprint 1 já coloca o vendedor no mapa e o consumidor consegue vê-lo. A Sprint 2 completa o contato pelo WhatsApp, a posição em tempo real e os itens à venda.

| Etapa | Período | Histórias |
|---|---|---|
| Sprint 1 | 15/10 a 27/10 | US04, US06, US03, US01, US02 |
| Sprint 2 | 05/11 a 17/11 | US07, US08, US05, US10, US09 |
| [Semana de Melhorias](Semana-de-Melhorias) | 18/11 a 24/11 | US18, US19, US14, US20, US21, US11, US16, US12, US13, US17, US15 |

| Sprint | Período | Histórias |
|---|---|---|
| 1 | 15/10 a 27/10 | US04, US06, US03, US01, US02 |
| 2 | 05/11 a 17/11 | US07, US08, US05, US10, US09 |

As histórias US11 a US17 ficam para depois do período.

# Sprint 2

### Informações da sprint

| Descrição | Valor |
|---|---|
| Data de início | 05/11/2026 |
| Data de término | 17/11/2026 |
| Duração | 13 dias |
| Líder da sprint | [João Marcelo](https://github.com/joaozin3661) |
| Total de pontos planejados | 39 |
| Pontos entregues | 39 de 39 |
| Release | [v0.2.0](https://github.com/ES2-UFPI/UniVendas/releases/tag/v0.2.0) |
| Quadro | [GitHub Project UniVendas](https://github.com/orgs/ES2-UFPI/projects/132) |

### Meta da sprint

Ao fim da sprint, **o vendedor acompanha e desliga a própria presença, cadastra os itens que vende, e o estudante vê o perfil do vendedor e o chama no WhatsApp**. A sprint também cumpre as ações da retrospectiva da Sprint 1: a branch `dev` e a conferência do fluxo completo no app publicado.

### Equipe

| Membro |
|---|
| [Maria Eduarda](https://github.com/DudaGomes) |
| [Antonio Inácio](https://github.com/antonioinaciodev) |
| [João Marcelo](https://github.com/joaozin3661) |

### Planejamento da Sprint 2

| História de usuário | Atividades planejadas na sprint | Pontos | Responsável(is) |
|---|---|---:|---|
| US07 - Chamar o vendedor no WhatsApp ou por telefone [#12](https://github.com/ES2-UFPI/UniVendas/issues/12) | [#101](https://github.com/ES2-UFPI/UniVendas/issues/101) Criar os links de contato (WhatsApp e telefone), com testes (1 pt)<br>[#102](https://github.com/ES2-UFPI/UniVendas/issues/102) Mostrar os botões WhatsApp e Ligar no balão do marcador (2 pts) | 3 | [Antonio Inácio](https://github.com/antonioinaciodev) |
| US08 - Cadastrar os itens à venda [#14](https://github.com/ES2-UFPI/UniVendas/issues/14) | [#103](https://github.com/ES2-UFPI/UniVendas/issues/103) Criar as tabelas `categorias` e `itens`, com as regras de acesso (3 pts)<br>[#104](https://github.com/ES2-UFPI/UniVendas/issues/104) Criar o domínio `Item` e o `ItemRepository` com o `SupabaseItemRepository` (3 pts)<br>[#105](https://github.com/ES2-UFPI/UniVendas/issues/105) Validar nome, preço e categoria folha no `useItensViewModel` (2 pts)<br>[#106](https://github.com/ES2-UFPI/UniVendas/issues/106) Criar a tela "Meus itens", com a lista e o botão de remover (2 pts)<br>[#107](https://github.com/ES2-UFPI/UniVendas/issues/107) Criar o formulário de criar e editar item, com a foto comprimida (3 pts) | 13 | [Maria Eduarda](https://github.com/DudaGomes) |
| US05 - Acompanhar a posição e desligar a presença [#10](https://github.com/ES2-UFPI/UniVendas/issues/10) | [#108](https://github.com/ES2-UFPI/UniVendas/issues/108) Ajustar `registrar_presenca` para o ponto fixo e criar `desligar_presenca` (3 pts)<br>[#109](https://github.com/ES2-UFPI/UniVendas/issues/109) Criar o `pg_cron` que desliga quem fica 30 minutos sem sinal (2 pts)<br>[#110](https://github.com/ES2-UFPI/UniVendas/issues/110) Incluir `desligar` e `enviarSinal` no `PresencaRepository` (1 pt)<br>[#111](https://github.com/ES2-UFPI/UniVendas/issues/111) Acompanhar o GPS e enviar um sinal a cada 2 minutos ou 25 m (3 pts)<br>[#112](https://github.com/ES2-UFPI/UniVendas/issues/112) Escolher o ponto fixo no mapa, dentro do campus (3 pts)<br>[#113](https://github.com/ES2-UFPI/UniVendas/issues/113) Reativar sozinho ao reabrir o app no campus e avisar quando o perímetro desligar (2 pts)<br>[#114](https://github.com/ES2-UFPI/UniVendas/issues/114) Colocar o botão "Desligar" no painel do vendedor (1 pt) | 15 | [João Marcelo](https://github.com/joaozin3661), [Antonio Inácio](https://github.com/antonioinaciodev) |
| US10 - Ver o perfil do vendedor [#16](https://github.com/ES2-UFPI/UniVendas/issues/16) | [#115](https://github.com/ES2-UFPI/UniVendas/issues/115) Criar `buscarPerfil(id)` com contatos, itens e presença (2 pts)<br>[#116](https://github.com/ES2-UFPI/UniVendas/issues/116) Criar a tela do perfil do vendedor, com a rota e a marca "fora do campus agora" (3 pts)<br>[#117](https://github.com/ES2-UFPI/UniVendas/issues/117) Colocar o link "Ver perfil" no balão do marcador (1 pt) | 6 | [Antonio Inácio](https://github.com/antonioinaciodev) |
| US09 - Marcar item como esgotado [#15](https://github.com/ES2-UFPI/UniVendas/issues/15) | [#118](https://github.com/ES2-UFPI/UniVendas/issues/118) Alternar disponível e esgotado com um toque na tela "Meus itens" (1 pt)<br>[#119](https://github.com/ES2-UFPI/UniVendas/issues/119) Mostrar o item esgotado riscado e com a marca "Esgotado" (1 pt) | 2 | [Maria Eduarda](https://github.com/DudaGomes) |

Cada atividade é uma issue do tipo Task, ligada como sub-issue da sua história e marcada com o milestone Sprint 2, com os pontos estimados no Planning Poker (Fibonacci). Também entram duas tarefas de base, sem história e sem pontos, que cumprem as ações da retrospectiva da Sprint 1: [#120](https://github.com/ES2-UFPI/UniVendas/issues/120) Criar a branch `dev` como padrão e ajustar o CI, o Netlify e o modelo de PR; [#121](https://github.com/ES2-UFPI/UniVendas/issues/121) Conferir o fluxo completo no app publicado antes da release v0.2.0.

Rodízio de revisão: João revisa Antonio, Duda revisa João, Antonio revisa Duda. Testes (preferencialmente TDD) e CI fazem parte de cada tarefa, conforme a [Definition of Done](Definition-of-Done).

# Sprint Review

### O que foi planejado?

As cinco histórias da tabela acima, em ordem de prioridade, somando 39 pontos: o estudante chama o vendedor no WhatsApp (US07); o vendedor cadastra os itens que vende (US08), acompanha e desliga a própria presença (US05) e marca item como esgotado (US09); e o estudante vê o perfil do vendedor (US10). A sprint também cumpre as ações da retrospectiva da Sprint 1, com as tarefas de base [#120](https://github.com/ES2-UFPI/UniVendas/issues/120) (branch `dev`) e [#121](https://github.com/ES2-UFPI/UniVendas/issues/121) (conferência do fluxo no app publicado).

### O que foi implementado?

As cinco histórias foram concluídas e publicadas na release [v0.2.0](https://github.com/ES2-UFPI/UniVendas/releases/tag/v0.2.0) e em https://univendas-ufpi.netlify.app. As 19 tarefas das cinco histórias (#101 a #119) foram entregues, e a sprint terminou com 357 testes automatizados em 37 arquivos.

| História | Entregue | O que a pessoa consegue fazer |
|---|---|---|
| US07 [#12](https://github.com/ES2-UFPI/UniVendas/issues/12) | sim | O estudante toca no marcador e chama o vendedor pelo botão "WhatsApp" (com mensagem pronta) ou "Ligar". |
| US08 [#14](https://github.com/ES2-UFPI/UniVendas/issues/14) | sim | O vendedor abre "Meus itens" e cria, edita e remove itens com nome, preço, categoria e foto comprimida no celular. |
| US05 [#10](https://github.com/ES2-UFPI/UniVendas/issues/10) | sim | O vendedor liga a presença (com ponto fixo no mapa, se quiser), o app acompanha o GPS e envia sinal a cada 2 minutos ou 25 m, e ele pode desligar. Ao reabrir o app no campus a presença volta sozinha, e quem fica 30 minutos sem sinal sai do mapa. |
| US10 [#16](https://github.com/ES2-UFPI/UniVendas/issues/16) | sim | O estudante abre o perfil pelo link "Ver perfil" do balão e vê foto, nome, descrição, contatos, itens com preço e "No campus agora" ou "Fora do campus agora". |
| US09 [#15](https://github.com/ES2-UFPI/UniVendas/issues/15) | sim | Com um toque, o vendedor marca o item como esgotado ou disponível. No perfil, o esgotado aparece riscado e com a marca "Esgotado". |

Burndown (pontos restantes): 39 em 05/11, 27 em 10/11, 18 em 12/11, 11 em 16/11 e 0 em 17/11.

### Feedback do Product Owner

O professor cobrou duas sugestões da [Sprint Review da Sprint 1](Sprint-1#feedback-do-product-owner) que a equipe não colocou no Product Backlog, e fez uma observação nova:

- **Chat dentro do app.** O consumidor deve poder falar com o vendedor pelo próprio app.
- **Ocultar o número.** Por privacidade, o vendedor que preferir falar só pelo chat deve poder esconder o número.
- **Consumidor em vez de estudante.** Chamar quem compra de "estudante" deixa de fora professores, funcionários e outras pessoas da instituição. Os usuários passam a ser **consumidores** e **vendedores**.

Os três pontos entraram no [Product Backlog](Product-Backlog) como US18 (chat) e US19 (ocultar números), e a troca de "estudante" por "consumidor" foi feita nas histórias, nas regras e nos textos do app. Todos fazem parte da [Semana de Melhorias](Semana-de-Melhorias) (18/11 a 24/11).

### Sprint Retrospective

#### O que funcionou

- As ações da retrospectiva da Sprint 1 foram cumpridas: a branch `dev` virou a padrão, a `main` só recebe releases, e o Netlify parou de publicar a cada merge.
- As branches `dev` e `main` ficaram protegidas (1 aprovação e o check `verificar` obrigatórios), então nada entrou sem revisão e sem CI verde.
- Os testes automatizados passaram de 173 para 357, e cada membro escreveu testes nas próprias tarefas (ver [Evidência de testes por integrante](#evidência-de-testes-por-integrante)).
- O padrão Strategy, que estava só na arquitetura, entrou no código com os canais de contato.
- A meta da sprint foi cumprida: todas as histórias planejadas foram entregues.

#### Problemas

1. **Conflitos entre PRs paralelos.** "Meus itens" (#134, #135) e o perfil do vendedor (#137, #138) mexeram no mesmo repositório de vendedores e nas mesmas rotas, e os dois PRs do perfil precisaram resolver conflito antes do merge.
2. **PRs empilhados.** #135 dependia do #134, #138 do #137, #140 do #139 e #144 do #143, o que obrigou a mergear em ordem e atrasou revisões.
3. **Teste do app só em preview local.** Como o Netlify só publica a `main`, a conferência do fluxo (#121) foi feita com o build local da `dev`, e parte dela só pode ser repetida no app publicado depois da release.

#### Ações para a próxima sprint

1. Antes de começar tarefas que mexem nos mesmos arquivos (repositórios e rotas), combinar na reunião diária quem entra primeiro.
2. Ligar os Deploy Previews do Netlify só para PRs de release, para conferir o app publicado antes do merge na `main`.

### Avaliação da equipe

A pontuação normaliza a nota de cada integrante: a equipe tem 3 pontos para distribuir entre os 3 integrantes, e 1,0 significa que a pessoa trabalhou tanto quanto as outras.

| Integrante | Atividades desenvolvidas na Sprint 2 | Pontuação |
|---|---|---:|
| [Maria Eduarda](https://github.com/DudaGomes) | Responsável pela US08 (itens à venda, 13 pts): tabelas `categorias` e `itens` com RLS (#103), domínio `Item` e `SupabaseItemRepository` (#104), validações no `useItensViewModel` (#105), tela "Meus itens" com lista e remover (#106) e formulário de criar e editar com foto comprimida (#107), mais o novo visual do login (#129), em 6 PRs ([#123](https://github.com/ES2-UFPI/UniVendas/pull/123), [#124](https://github.com/ES2-UFPI/UniVendas/pull/124), [#128](https://github.com/ES2-UFPI/UniVendas/pull/128), [#131](https://github.com/ES2-UFPI/UniVendas/pull/131), [#134](https://github.com/ES2-UFPI/UniVendas/pull/134), [#135](https://github.com/ES2-UFPI/UniVendas/pull/135)). Revisou os PRs [#125](https://github.com/ES2-UFPI/UniVendas/pull/125), [#130](https://github.com/ES2-UFPI/UniVendas/pull/130) e [#133](https://github.com/ES2-UFPI/UniVendas/pull/133) do João. Ficou indisponível no fim da sprint, e as tarefas #118 e #119 da US09, planejadas para ela, foram assumidas pelo João. 13 pontos de tarefas. | 1,0 |
| [Antonio Inácio](https://github.com/antonioinaciodev) | Responsável pela US07 (3 pts), pela US10 (6 pts) e por parte da US05: links de contato (#101) e botões no balão (#102), `pg_cron` dos 30 minutos (#109), ponto fixo no mapa (#112), `buscarPerfil` (#115), tela do perfil (#116) e link "Ver perfil" (#117), além da branch `dev` com o CI e o Netlify (#120), em 8 PRs ([#122](https://github.com/ES2-UFPI/UniVendas/pull/122), [#127](https://github.com/ES2-UFPI/UniVendas/pull/127), [#132](https://github.com/ES2-UFPI/UniVendas/pull/132), [#136](https://github.com/ES2-UFPI/UniVendas/pull/136), [#137](https://github.com/ES2-UFPI/UniVendas/pull/137), [#138](https://github.com/ES2-UFPI/UniVendas/pull/138), [#143](https://github.com/ES2-UFPI/UniVendas/pull/143), [#144](https://github.com/ES2-UFPI/UniVendas/pull/144)). Revisou os 6 PRs da Duda e os 4 mais recentes do João ([#139](https://github.com/ES2-UFPI/UniVendas/pull/139) a [#142](https://github.com/ES2-UFPI/UniVendas/pull/142)). 14 pontos de tarefas. | 1,0 |
| [João Marcelo](https://github.com/joaozin3661) | Líder da sprint: planejamento, quadro, burndown, reuniões diárias, wiki e release v0.2.0. Responsável pela maior parte da US05 e por duas tarefas da US09: `desligar_presenca` (#108), `desligar` e `enviarSinal` no repositório (#110), acompanhar o GPS com sinal a cada 2 minutos ou 25 m (#111, regra no domínio com testes escritos primeiro), religar sozinho e avisar (#113) e botão "Desligar" no painel (#114), além de alternar disponível e esgotado (#118) e mostrar o item esgotado no perfil (#119), em 7 PRs ([#125](https://github.com/ES2-UFPI/UniVendas/pull/125), [#130](https://github.com/ES2-UFPI/UniVendas/pull/130), [#133](https://github.com/ES2-UFPI/UniVendas/pull/133), [#139](https://github.com/ES2-UFPI/UniVendas/pull/139), [#140](https://github.com/ES2-UFPI/UniVendas/pull/140), [#141](https://github.com/ES2-UFPI/UniVendas/pull/141), [#142](https://github.com/ES2-UFPI/UniVendas/pull/142)). Revisou os 9 PRs do Antonio. 12 pontos de tarefas. | 1,0 |
| **Total** | | **3,0** |

### Integração contínua e testes

O workflow [CI](https://github.com/ES2-UFPI/UniVendas/actions/workflows/ci.yml) roda em todo PR e em todo push nas branches `dev` e `main`. O job `verificar` faz, em ordem:

1. `npm ci`;
2. `npm run lint` (ESLint);
3. `npm run format:check` (Prettier);
4. `npm test` (Vitest com Testing Library);
5. `npm run build` (TypeScript e Vite).

O check `verificar` é obrigatório nas regras de proteção da `dev` e da `main`: sem ele verde, o PR não pode ser mergeado. Na Sprint 2 todos os PRs passaram pelo CI. Ao fim da sprint são **357 testes em 37 arquivos** (eram 173 na v0.1.0), todos passando ([execução do CI no último PR](https://github.com/ES2-UFPI/UniVendas/actions/runs/44012329212)).

Os testes seguem a arquitetura: as regras de domínio são testadas direto (`validacoesItem`, `RegraSinal`, `ContatoService`), os repositórios com um cliente do Supabase falso, os ViewModels com repositórios falsos e as telas com a Testing Library.

### Evidência de testes por integrante

Integração contínua e testes são requisitos desta iteração. Cada PR roda lint, formatação, testes (Vitest) e build no GitHub Actions (job `verificar`), e só entra na `dev` com o CI verde. A tabela mostra, para cada integrante, tarefas em que escreveu testes.

| Integrante | Issue | PR | Testes escritos |
|---|---|---|---|
| Maria Eduarda | [#105](https://github.com/ES2-UFPI/UniVendas/issues/105) Validar nome, preço e categoria folha | [#124](https://github.com/ES2-UFPI/UniVendas/pull/124) | `validacoesItem.test.ts`, `useItensViewModel.test.ts` |
| Maria Eduarda | [#104](https://github.com/ES2-UFPI/UniVendas/issues/104) Domínio `Item` e `SupabaseItemRepository` | [#128](https://github.com/ES2-UFPI/UniVendas/pull/128) | `SupabaseItemRepository.test.ts` |
| Maria Eduarda | [#106](https://github.com/ES2-UFPI/UniVendas/issues/106) e [#107](https://github.com/ES2-UFPI/UniVendas/issues/107) Tela "Meus itens" e formulário | [#134](https://github.com/ES2-UFPI/UniVendas/pull/134), [#135](https://github.com/ES2-UFPI/UniVendas/pull/135) | `MeusItensPage.test.tsx`, `useItensViewModel.lista.test.ts`, `useItensViewModel.formulario.test.ts`, `Categoria.test.ts` |
| Antonio Inácio | [#101](https://github.com/ES2-UFPI/UniVendas/issues/101) Links de contato | [#127](https://github.com/ES2-UFPI/UniVendas/pull/127) | `ContatoService.test.ts` |
| Antonio Inácio | [#115](https://github.com/ES2-UFPI/UniVendas/issues/115) `buscarPerfil(id)` | [#137](https://github.com/ES2-UFPI/UniVendas/pull/137) | `SupabaseVendedorRepository.perfil.test.ts` |
| Antonio Inácio | [#116](https://github.com/ES2-UFPI/UniVendas/issues/116) Tela do perfil | [#138](https://github.com/ES2-UFPI/UniVendas/pull/138) | `PerfilVendedorPage.test.tsx` |
| Antonio Inácio | [#112](https://github.com/ES2-UFPI/UniVendas/issues/112) Ponto fixo no mapa | [#144](https://github.com/ES2-UFPI/UniVendas/pull/144) | `usePainelVendedorViewModel.test.ts`, `PainelVendedorPage.test.tsx`, `MarcaPresencaAtiva.test.ts` |
| João Marcelo | [#111](https://github.com/ES2-UFPI/UniVendas/issues/111) GPS com sinal a cada 2 min ou 25 m | [#139](https://github.com/ES2-UFPI/UniVendas/pull/139) | `RegraSinal.test.ts` (TDD: escrito antes da regra), `localizacaoService.test.ts`, `usePainelVendedorViewModel.test.ts` |
| João Marcelo | [#113](https://github.com/ES2-UFPI/UniVendas/issues/113) Religar sozinho e avisar | [#140](https://github.com/ES2-UFPI/UniVendas/pull/140) | `MarcaPresencaAtiva.test.ts`, `usePainelVendedorViewModel.test.ts` |
| João Marcelo | [#110](https://github.com/ES2-UFPI/UniVendas/issues/110) `desligar` e `enviarSinal` no repositório | [#130](https://github.com/ES2-UFPI/UniVendas/pull/130) | `SupabasePresencaRepository.test.ts` |
| João Marcelo | [#118](https://github.com/ES2-UFPI/UniVendas/issues/118) e [#119](https://github.com/ES2-UFPI/UniVendas/issues/119) Esgotado | [#141](https://github.com/ES2-UFPI/UniVendas/pull/141), [#142](https://github.com/ES2-UFPI/UniVendas/pull/142) | `SupabaseItemRepository.test.ts`, `useItensViewModel.lista.test.ts`, `ItemDoPerfil.test.tsx` |

Ao fim da sprint, o CI da `dev` roda 357 testes em 37 arquivos.
