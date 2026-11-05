# Visão geral

O período tem **duas sprints**. As histórias do [Product Backlog](Product-Backlog) seguem a ordem de prioridade, com as funções centrais primeiro. A Sprint 1 já coloca o vendedor no mapa e o estudante consegue vê-lo. A Sprint 2 completa o contato pelo WhatsApp, a posição em tempo real e os itens à venda.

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
| Pontos entregues | |
| Release | |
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

### O que foi implementado?

### Feedback do Product Owner

### Sprint Retrospective

#### O que funcionou

#### Problemas

#### Ações para a próxima sprint

### Avaliação da equipe

A pontuação normaliza a nota de cada integrante: a equipe tem 3 pontos para distribuir entre os 3 integrantes, e 1,0 significa que a pessoa trabalhou tanto quanto as outras.

| Integrante | Atividades desenvolvidas na Sprint 2 | Pontuação |
|---|---|---:|
| [Maria Eduarda](https://github.com/DudaGomes) | | |
| [Antonio Inácio](https://github.com/antonioinaciodev) | | |
| [João Marcelo](https://github.com/joaozin3661) | | |
| **Total** | | **3,0** |
