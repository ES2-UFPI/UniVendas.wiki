## Planejamento das sprints

### Visão geral

O período tem **duas sprints**. As histórias do [Product Backlog](Product-Backlog) seguem a ordem de prioridade, com as funções centrais primeiro. A Sprint 1 já coloca o vendedor no mapa e o estudante consegue vê-lo. A Sprint 2 completa o contato pelo WhatsApp, a posição em tempo real e os itens à venda.

| Sprint | Período | Histórias |
|---|---|---|
| 1 | 15/10 a 27/10 | US04, US06, US03, US01, US02 |
| 2 | a definir | US07, US08, US05, US10, US09 |

As histórias US11 a US17 ficam para depois do período.

## Sprint 1

### Informações da sprint

| Descrição | Valor |
|---|---|
| Data de início | 15/10/2026 |
| Data de término | 27/10/2026 |
| Duração | 1 semana e meia |
| Líder da sprint | [Antonio Inácio](https://github.com/antonioinaciodev) |
| Total de pontos planejados | 38 (39 com a #99, que entrou durante a sprint) |
| Pontos entregues | 39 de 39 (100%) |
| Release | [v0.1.0](https://github.com/ES2-UFPI/UniVendas/releases/tag/v0.1.0) |
| Quadro | [GitHub Project UniVendas](https://github.com/orgs/ES2-UFPI/projects/132) |

### Meta da sprint

Ao fim da sprint, o UniVendas está publicado, **o vendedor liga "Estou no campus" e o estudante o vê no mapa do campus**. Para isso, a sprint também entrega o mínimo de conta, login e perfil de vendedor, sem os quais ninguém aparece no mapa.

### Equipe

| Membro |
|---|
| [Maria Eduarda](https://github.com/DudaGomes) |
| [Antonio Inácio](https://github.com/antonioinaciodev) |
| [João Marcelo](https://github.com/joaozin3661) |

### Planejamento da Sprint 1

| História de usuário | Atividades planejadas na sprint | Pontos | Responsável(is) |
|---|---|---:|---|
| US04 - Ficar visível no mapa ("Estou no campus") [#9](https://github.com/ES2-UFPI/UniVendas/issues/9) | [#67](https://github.com/ES2-UFPI/UniVendas/issues/67) Criar a tabela `presenca` e a função `registrar_presenca`, com a regra do perímetro (3 pts)<br>[#68](https://github.com/ES2-UFPI/UniVendas/issues/68) Criar o repositório de presença com o método `registrar` (1 pt)<br>[#69](https://github.com/ES2-UFPI/UniVendas/issues/69) Pedir a permissão de localização e ler a posição atual (2 pts)<br>[#70](https://github.com/ES2-UFPI/UniVendas/issues/70) Criar o painel do vendedor com o botão "Estou no campus" (2 pts)<br>[#99](https://github.com/ES2-UFPI/UniVendas/issues/99) Dar uma rota ao painel do vendedor (1 pt, entrou em 26/10) | 9 | [João Marcelo](https://github.com/joaozin3661), [Antonio Inácio](https://github.com/antonioinaciodev) (#99) |
| US06 - Ver os vendedores no mapa do campus [#11](https://github.com/ES2-UFPI/UniVendas/issues/11) | [#71](https://github.com/ES2-UFPI/UniVendas/issues/71) Criar a tela do mapa centrada no campus, com `react-leaflet` e OpenStreetMap (2 pts)<br>[#72](https://github.com/ES2-UFPI/UniVendas/issues/72) Listar os vendedores ativos e observar as mudanças com o Supabase Realtime (3 pts)<br>[#73](https://github.com/ES2-UFPI/UniVendas/issues/73) Mostrar o nome e a referência ao tocar no marcador (1 pt) | 6 | [João Marcelo](https://github.com/joaozin3661), [Maria Eduarda](https://github.com/DudaGomes) |
| US03 - Criar perfil de vendedor ambulante [#7](https://github.com/ES2-UFPI/UniVendas/issues/7) | [#59](https://github.com/ES2-UFPI/UniVendas/issues/59) Criar as tabelas `vendedores` e `contatos`, com as regras de acesso (3 pts)<br>[#60](https://github.com/ES2-UFPI/UniVendas/issues/60) Criar o bucket de fotos no Storage, com as regras de acesso (1 pt)<br>[#61](https://github.com/ES2-UFPI/UniVendas/issues/61) Salvar o perfil com a `VendedorFactory` e o repositório de vendedores (3 pts)<br>[#62](https://github.com/ES2-UFPI/UniVendas/issues/62) Validar nome, contato e telefone (55 + DDD) (1 pt)<br>[#63](https://github.com/ES2-UFPI/UniVendas/issues/63) Criar a tela "Quero vender", com a foto comprimida no celular (3 pts) | 11 | [Maria Eduarda](https://github.com/DudaGomes) |
| US01 - Criar conta com e-mail e senha [#5](https://github.com/ES2-UFPI/UniVendas/issues/5) | [#50](https://github.com/ES2-UFPI/UniVendas/issues/50) Criar o projeto no Supabase e conectar o app (1 pt)<br>[#51](https://github.com/ES2-UFPI/UniVendas/issues/51) Criar a tabela `perfis` e o trigger que cria o perfil no cadastro (2 pts)<br>[#52](https://github.com/ES2-UFPI/UniVendas/issues/52) Criar o repositório de autenticação com o cadastro (1 pt)<br>[#53](https://github.com/ES2-UFPI/UniVendas/issues/53) Validar e-mail e senha (1 pt)<br>[#54](https://github.com/ES2-UFPI/UniVendas/issues/54) Criar a tela de cadastro (2 pts) | 7 | [Antonio Inácio](https://github.com/antonioinaciodev) |
| US02 - Entrar e sair da conta [#6](https://github.com/ES2-UFPI/UniVendas/issues/6) | [#55](https://github.com/ES2-UFPI/UniVendas/issues/55) Implementar entrar e sair no repositório de autenticação (1 pt)<br>[#56](https://github.com/ES2-UFPI/UniVendas/issues/56) Criar a tela de login e o botão de sair (2 pts)<br>[#57](https://github.com/ES2-UFPI/UniVendas/issues/57) Manter a sessão ao reabrir o app (1 pt)<br>[#58](https://github.com/ES2-UFPI/UniVendas/issues/58) Bloquear as telas internas para quem não está logado (2 pts) | 6 | [Antonio Inácio](https://github.com/antonioinaciodev) |

Cada atividade é uma issue do tipo Task, ligada como sub-issue da sua história e marcada com o milestone Sprint 1. Também entram na sprint três tarefas de base, que preparam o projeto e não pertencem a uma história: [#64](https://github.com/ES2-UFPI/UniVendas/issues/64) Criar o projeto React + TypeScript e o padrão de branches; [#65](https://github.com/ES2-UFPI/UniVendas/issues/65) Configurar o CI e a publicação no Netlify; [#66](https://github.com/ES2-UFPI/UniVendas/issues/66) Definir a Definition of Done da equipe.

Os pontos ficam em cada atividade (sub-issue), estimados com Planning Poker na escala Fibonacci (1, 2, 3, 5, 8, 13), e cada história vale a soma dos pontos das suas atividades. Assim o burndown cai a cada atividade concluída, e não só quando a história inteira termina. As tarefas de base não têm pontos, porque não entregam uma história. A estimativa inicial era por história (19 pontos) e foi refeita por atividade em 22/10/2026, por orientação do professor.

### Sprint Review

Realizada em 27/10/2026, em sala de aula, com o professor (Product Owner).

#### Planejado

As cinco histórias da tabela acima, em ordem de prioridade, somando 38 pontos: o vendedor liga "Estou no campus" (US04) e aparece no mapa do campus (US06); para isso, ele precisa de um perfil de vendedor (US03), de uma conta (US01) e de login (US02).

#### Entregue

Todas as cinco histórias foram concluídas e publicadas na release [v0.1.0](https://github.com/ES2-UFPI/UniVendas/releases/tag/v0.1.0) e em https://univendas-ufpi.netlify.app.

| História | Entregue | O que a pessoa consegue fazer |
|---|---|---|
| US04 [#9](https://github.com/ES2-UFPI/UniVendas/issues/9) | sim | O vendedor abre o Painel e toca em "Estou no campus"; o app lê a posição e só aceita se ela estiver dentro do perímetro da UFPI (regra conferida também no banco). |
| US06 [#11](https://github.com/ES2-UFPI/UniVendas/issues/11) | sim | O estudante vê o mapa centrado no campus, com os vendedores ativos aparecendo e sumindo em tempo real; ao tocar no marcador, vê o nome e a referência. |
| US03 [#7](https://github.com/ES2-UFPI/UniVendas/issues/7) | sim | Qualquer pessoa logada cria o seu perfil de vendedor com nome, descrição, foto (comprimida no celular) e contato com 55 + DDD. |
| US01 [#5](https://github.com/ES2-UFPI/UniVendas/issues/5) | sim | Criar conta com e-mail e senha, com validação na tela; a conta já entra logada. |
| US02 [#6](https://github.com/ES2-UFPI/UniVendas/issues/6) | sim | Entrar, sair e continuar logado ao reabrir o app; as telas internas pedem login. |

Burndown (pontos restantes): 38 em 15/10, 25 em 20/10, 12 em 22/10 e 0 em 26/10. A sprint foi estendida de 22/10 para 27/10. Durante a conferência de 26/10, a equipe viu que o painel do vendedor não tinha rota, o que impedia qualquer vendedor de aparecer no mapa; a correção virou a tarefa [#99](https://github.com/ES2-UFPI/UniVendas/issues/99) (1 ponto) e entrou no mesmo dia.

#### Feedback do Product Owner

A preencher depois da reunião: o que o professor pediu para adicionar, remover ou mudar no Product Backlog.

### Retrospectiva da sprint

A preencher no fechamento da sprint.

### Avaliação da equipe

A pontuação normaliza a nota de cada integrante: a equipe tem 3 pontos para distribuir entre os 3 integrantes, e 1,0 significa que a pessoa trabalhou tanto quanto as outras.

| Integrante | Atividades desenvolvidas na Sprint 1 | Pontuação |
|---|---|---:|
| [Maria Eduarda](https://github.com/DudaGomes) | Responsável pela US03 (perfil de vendedor, 11 pts) e pelas telas do mapa da US06: tabelas `vendedores` e `contatos` com RLS (#59), bucket de fotos (#60), salvar o perfil com a `VendedorFactory` (#61), validações (#62), tela "Quero vender" com foto comprimida (#63), tela do mapa (#71) e balão do marcador (#73), em 7 PRs ([#80](https://github.com/ES2-UFPI/UniVendas/pull/80), [#81](https://github.com/ES2-UFPI/UniVendas/pull/81), [#82](https://github.com/ES2-UFPI/UniVendas/pull/82), [#83](https://github.com/ES2-UFPI/UniVendas/pull/83), [#84](https://github.com/ES2-UFPI/UniVendas/pull/84), [#88](https://github.com/ES2-UFPI/UniVendas/pull/88), [#97](https://github.com/ES2-UFPI/UniVendas/pull/97)). Revisou os 6 PRs do João e 3 do Antonio. 14 pontos de tarefas. | 1,0 |
| [Antonio Inácio](https://github.com/antonioinaciodev) | Líder da sprint: planejamento, quadro, wiki, burndown e reuniões diárias. Responsável pela US01 e pela US02 (13 pts): Supabase (#50), tabela `perfis` (#51), repositório de autenticação (#52, #55), validações (#53), telas de cadastro e login (#54, #56), sessão (#57) e rotas protegidas (#58), além do projeto base (#64), da Definition of Done da equipe (#66), da correção da migração (#87) e da rota do painel (#99), em 13 PRs ([#74](https://github.com/ES2-UFPI/UniVendas/pull/74) a [#77](https://github.com/ES2-UFPI/UniVendas/pull/77), [#86](https://github.com/ES2-UFPI/UniVendas/pull/86), [#87](https://github.com/ES2-UFPI/UniVendas/pull/87), [#90](https://github.com/ES2-UFPI/UniVendas/pull/90), [#91](https://github.com/ES2-UFPI/UniVendas/pull/91), [#93](https://github.com/ES2-UFPI/UniVendas/pull/93) a [#96](https://github.com/ES2-UFPI/UniVendas/pull/96), [#100](https://github.com/ES2-UFPI/UniVendas/pull/100)). Revisou PRs da Duda e criou a release v0.1.0. 14 pontos de tarefas. | 1,0 |
| [João Marcelo](https://github.com/joaozin3661) | Responsável pela US04 (presença, 8 pts) e pelo tempo real da US06: serviço de localização (#69), tabela `presenca` e função `registrar_presenca` com o perímetro (#67), repositório de presença (#68), painel "Estou no campus" (#70) e lista de vendedores ativos com Supabase Realtime (#72), além do CI e do deploy no Netlify (#65), em 6 PRs ([#78](https://github.com/ES2-UFPI/UniVendas/pull/78), [#79](https://github.com/ES2-UFPI/UniVendas/pull/79), [#85](https://github.com/ES2-UFPI/UniVendas/pull/85), [#89](https://github.com/ES2-UFPI/UniVendas/pull/89), [#92](https://github.com/ES2-UFPI/UniVendas/pull/92), [#98](https://github.com/ES2-UFPI/UniVendas/pull/98)). Revisou os 13 PRs do Antonio. 11 pontos de tarefas. | 1,0 |
| **Total** | | **3,0** |
