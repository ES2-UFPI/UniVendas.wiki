# Visão geral

O período tem **duas sprints e uma semana de melhorias**. As histórias do [Product Backlog](Product-Backlog) seguem a ordem de prioridade, com as funções centrais primeiro. A Sprint 1 já coloca o vendedor no mapa e o consumidor consegue vê-lo. A Sprint 2 completa o contato pelo WhatsApp, a posição em tempo real e os itens à venda. A Semana de Melhorias atende ao feedback do Product Owner (chat, ocultar números e consumidor em vez de estudante) e termina o backlog.

| Etapa | Período | Histórias |
|---|---|---|
| [Sprint 1](Sprint-1) | 15/10 a 27/10 | US04, US06, US03, US01, US02 |
| [Sprint 2](Sprint-2) | 05/11 a 17/11 | US07, US08, US05, US10, US09 |
| [Semana de Melhorias](Semana-de-Melhorias) | 18/11 a 24/11 | US18, US19, US14, US20, US21, US11, US16, US12, US13, US17, US15 |

# Semana de Melhorias

### Informações

| Descrição | Valor |
|---|---|
| Data de início | 18/11/2026 |
| Data de término | 24/11/2026 |
| Duração | 7 dias |
| Líder | [Antonio Inácio](https://github.com/antonioinaciodev) |
| Total de pontos planejados | 51 |
| Release | [v1.0.0](https://github.com/ES2-UFPI/UniVendas/releases/tag/v1.0.0) |
| Quadro | [GitHub Project UniVendas](https://github.com/orgs/ES2-UFPI/projects/132) |

Depois das duas sprints, o período tem uma semana de melhorias e ajustes finais. Ela não é uma sprint nova: serve para atender ao feedback do Product Owner na [Sprint Review da Sprint 2](Sprint-2#feedback-do-product-owner), terminar as histórias que ficaram no [Product Backlog](Product-Backlog) e deixar o UniVendas com cara e uso de aplicativo.

### Meta da semana

Ao fim da semana, **o consumidor conversa com o vendedor pelo chat do app, e o vendedor escolhe quais números mostrar**. O app ganha navegação de aplicativo, com as telas do consumidor separadas das telas do vendedor, e o mesmo visual em todas as telas.

### O que muda com o feedback do Product Owner

1. **Chat dentro do app (US18).** Sugerido na Sprint Review da Sprint 1 e cobrado na da Sprint 2.
2. **Ocultar o número (US19).** Por privacidade, o vendedor escolhe quais números ficam ocultos. Se todos ficarem ocultos, o contato é feito só pelo chat.
3. **Consumidor em vez de estudante.** Quem compra no campus não é só estudante: professores, funcionários e visitantes também compram. As histórias, as regras e os textos do app passam a falar em **consumidor**. A conta continua única (RN02): toda conta é de consumidor e vira vendedora ao criar o perfil de vendedor.

### Equipe

| Membro |
|---|
| [Maria Eduarda](https://github.com/DudaGomes) |
| [Antonio Inácio](https://github.com/antonioinaciodev) |
| [João Marcelo](https://github.com/joaozin3661) |

### Planejamento da Semana de Melhorias

Em ordem de prioridade. As três primeiras atendem ao feedback do Product Owner. A US14 vem logo depois porque a tela "Meu perfil" é onde o vendedor oculta os números.

| História de usuário | Atividades planejadas | Pontos | Responsável(is) |
|---|---|---:|---|
| US18 - Conversar com o vendedor pelo chat do app [#148](https://github.com/ES2-UFPI/UniVendas/issues/148) | [#152](https://github.com/ES2-UFPI/UniVendas/issues/152) Criar as tabelas `conversas` e `mensagens`, com as regras de acesso e o tempo real (3 pts)<br>[#153](https://github.com/ES2-UFPI/UniVendas/issues/153) Criar o domínio `Conversa` e `Mensagem` e o `ChatRepository` com o `SupabaseChatRepository` (3 pts)<br>[#154](https://github.com/ES2-UFPI/UniVendas/issues/154) Criar a tela da conversa, com o envio e as mensagens chegando na hora (3 pts)<br>[#155](https://github.com/ES2-UFPI/UniVendas/issues/155) Criar a tela "Conversas", com a lista das conversas (2 pts)<br>[#156](https://github.com/ES2-UFPI/UniVendas/issues/156) Colocar o botão "Chat" no balão do marcador e no perfil do vendedor (1 pt) | 12 | [Antonio Inácio](https://github.com/antonioinaciodev) |
| US19 - Ocultar meus números [#149](https://github.com/ES2-UFPI/UniVendas/issues/149) | [#157](https://github.com/ES2-UFPI/UniVendas/issues/157) Guardar se cada contato está visível e não enviar os contatos ocultos para os outros usuários (2 pts)<br>[#158](https://github.com/ES2-UFPI/UniVendas/issues/158) Escolher na tela "Meu perfil" quais números ficam ocultos (2 pts)<br>[#159](https://github.com/ES2-UFPI/UniVendas/issues/159) Mostrar só os contatos visíveis no balão e no perfil, e só o "Chat" quando todos estiverem ocultos (1 pt) | 5 | [Antonio Inácio](https://github.com/antonioinaciodev) |
| US14 - Editar perfil e contatos [#20](https://github.com/ES2-UFPI/UniVendas/issues/20) | [#160](https://github.com/ES2-UFPI/UniVendas/issues/160) Incluir `atualizarPerfil` e os contatos no `VendedorRepository` (1 pt)<br>[#161](https://github.com/ES2-UFPI/UniVendas/issues/161) Criar a tela "Meu perfil", para editar nome, descrição, foto e contatos com as validações da US03 (2 pts) | 3 | [João Marcelo](https://github.com/joaozin3661) |
| US20 - Usar o app como consumidor ou como vendedor [#150](https://github.com/ES2-UFPI/UniVendas/issues/150) | [#162](https://github.com/ES2-UFPI/UniVendas/issues/162) Trocar o menu por uma barra de navegação inferior, com cabeçalho fixo (3 pts)<br>[#163](https://github.com/ES2-UFPI/UniVendas/issues/163) Separar as abas do consumidor (Mapa, Buscar, Conversas) das do vendedor (Painel, Meus itens, Meu perfil, Conversas), com a troca de modo para quem é vendedor (3 pts) | 6 | [João Marcelo](https://github.com/joaozin3661) |
| US21 - Visual novo das telas [#151](https://github.com/ES2-UFPI/UniVendas/issues/151) | [#164](https://github.com/ES2-UFPI/UniVendas/issues/164) Criar os componentes visuais comuns (botões, cartões, campos, avisos) no tema do Tailwind (2 pts)<br>[#165](https://github.com/ES2-UFPI/UniVendas/issues/165) Aplicar o visual nas telas do consumidor: mapa, perfil do vendedor, busca e conversas (3 pts)<br>[#166](https://github.com/ES2-UFPI/UniVendas/issues/166) Aplicar o visual nas telas do vendedor: painel, meus itens, quero vender e meu perfil (3 pts) | 8 | [Maria Eduarda](https://github.com/DudaGomes) |
| US11 - Buscar produtos e vendedores [#17](https://github.com/ES2-UFPI/UniVendas/issues/17) | [#167](https://github.com/ES2-UFPI/UniVendas/issues/167) Buscar por nome de produto ou de vendedor no servidor, ignorando maiúsculas e acentos (2 pts)<br>[#168](https://github.com/ES2-UFPI/UniVendas/issues/168) Criar a tela de busca, com os disponíveis primeiro e os esgotados riscados depois (2 pts) | 4 | [Maria Eduarda](https://github.com/DudaGomes) |
| US16 - Instalar o app no celular [#22](https://github.com/ES2-UFPI/UniVendas/issues/22) | [#169](https://github.com/ES2-UFPI/UniVendas/issues/169) Ajustar o manifesto do PWA (nome, ícones, tela cheia, cores) e testar a instalação no Android e no iOS (1 pt) | 1 | [Antonio Inácio](https://github.com/antonioinaciodev) |
| US12 - Navegar pelas categorias [#18](https://github.com/ES2-UFPI/UniVendas/issues/18) | [#170](https://github.com/ES2-UFPI/UniVendas/issues/170) Buscar os itens de uma categoria, incluindo as categorias filhas (1 pt)<br>[#171](https://github.com/ES2-UFPI/UniVendas/issues/171) Navegar pela árvore de categorias na tela de busca (2 pts) | 3 | [Maria Eduarda](https://github.com/DudaGomes) |
| US13 - Ver a lista de quem está no campus [#19](https://github.com/ES2-UFPI/UniVendas/issues/19) | [#172](https://github.com/ES2-UFPI/UniVendas/issues/172) Mostrar os vendedores no campus agora em lista, com a mesma fonte de dados do mapa (2 pts) | 2 | [João Marcelo](https://github.com/joaozin3661) |
| US17 - Excluir a conta e os dados [#23](https://github.com/ES2-UFPI/UniVendas/issues/23) | [#173](https://github.com/ES2-UFPI/UniVendas/issues/173) Criar a função no servidor que exclui a conta e os dados em cascata (2 pts)<br>[#174](https://github.com/ES2-UFPI/UniVendas/issues/174) Colocar "Excluir minha conta", com confirmação, na tela "Meu perfil" (1 pt) | 3 | [João Marcelo](https://github.com/joaozin3661) |
| US15 - Recuperar a senha [#21](https://github.com/ES2-UFPI/UniVendas/issues/21) | [#175](https://github.com/ES2-UFPI/UniVendas/issues/175) Configurar um provedor de e-mail (SMTP) próprio no Supabase (2 pts)<br>[#176](https://github.com/ES2-UFPI/UniVendas/issues/176) Criar as telas "Esqueci a senha" e "Nova senha" (2 pts) | 4 | [João Marcelo](https://github.com/joaozin3661) |

Cada atividade é uma issue do tipo Task, ligada como sub-issue da sua história e marcada com o milestone Semana de Melhorias. Também entram duas tarefas de base, sem história e sem pontos: [#177](https://github.com/ES2-UFPI/UniVendas/issues/177) **[BASE] Trocar "estudante" por "consumidor" nos textos do app e na documentação** (Antonio Inácio); [#178](https://github.com/ES2-UFPI/UniVendas/issues/178) **[BASE] Conferir o fluxo completo no app publicado antes da release v1.0.0** (Antonio Inácio).

Pontos por integrante: Antonio 18 (US18, US19, US16), João 18 (US14, US20, US13, US17, US15) e Maria Eduarda 15 (US21, US11, US12). A US14 do João vem primeiro na fila dele, porque a US19 usa a tela "Meu perfil"; a US11 da Duda vem antes da US12, que usa a tela de busca.

Rodízio de revisão: João revisa Antonio, Duda revisa João, Antonio revisa Duda. Testes (preferencialmente TDD) e CI fazem parte de cada tarefa, conforme a [Definition of Done](Definition-of-Done).

# Revisão da semana

### O que foi planejado?

As onze histórias da tabela acima, em ordem de prioridade, somando 51 pontos: as três respostas ao feedback do Product Owner (chat no app, ocultar números e consumidor em vez de estudante), a navegação e o visual de aplicativo (US20, US21) e as histórias que restavam no Product Backlog (US11 a US17). Também entraram as tarefas de base [#177](https://github.com/ES2-UFPI/UniVendas/issues/177) (consumidor nos textos e na documentação) e [#178](https://github.com/ES2-UFPI/UniVendas/issues/178) (conferência do fluxo e release).

### O que foi implementado?

As onze histórias foram concluídas e publicadas na release [v1.0.0](https://github.com/ES2-UFPI/UniVendas/releases/tag/v1.0.0) e em https://univendas-ufpi.netlify.app. As 25 tarefas (#152 a #176) e as duas tarefas de base foram entregues, e a semana terminou com 655 testes automatizados em 69 arquivos (eram 357 na v0.2.0). O fluxo completo foi conferido no build da `dev` antes da release e repetido no app publicado depois dela ([#178](https://github.com/ES2-UFPI/UniVendas/issues/178)).

| História | Entregue | O que a pessoa consegue fazer |
|---|---|---|
| US18 [#148](https://github.com/ES2-UFPI/UniVendas/issues/148) | sim | O consumidor toca em "Chat" no balão do marcador ou no perfil do vendedor e conversa com ele dentro do app. As mensagens chegam na hora e ficam guardadas, e a tela "Conversas" lista as conversas com a última mensagem. |
| US19 [#149](https://github.com/ES2-UFPI/UniVendas/issues/149) | sim | Em "Meu perfil", o vendedor desliga o "Mostrar" de cada número. O número oculto não chega a nenhum outro usuário (regra no banco), e com todos ocultos o balão e o perfil mostram só o "Chat". |
| US14 [#20](https://github.com/ES2-UFPI/UniVendas/issues/20) | sim | O vendedor edita nome, descrição, foto e contatos na tela "Meu perfil". |
| US20 [#150](https://github.com/ES2-UFPI/UniVendas/issues/150) | sim | Barra de navegação embaixo no celular, com cabeçalho fixo. Quem é vendedor troca entre o modo Consumidor (Mapa, Buscar, Conversas) e o modo Vendedor (Painel, Meus itens, Meu perfil, Conversas). |
| US21 [#151](https://github.com/ES2-UFPI/UniVendas/issues/151) | sim | Todas as telas do consumidor e do vendedor usam os mesmos componentes visuais (botões, cartões, campos e avisos) do tema do Tailwind. |
| US11 [#17](https://github.com/ES2-UFPI/UniVendas/issues/17) | sim | O consumidor busca por nome de produto ou de vendedor, sem diferenciar maiúsculas e acentos, com os disponíveis primeiro e os esgotados riscados. |
| US16 [#22](https://github.com/ES2-UFPI/UniVendas/issues/22) | sim | O app pode ser instalado na tela inicial do Android e do iPhone, com o ícone e o nome UniVendas, e abre em tela cheia. |
| US12 [#18](https://github.com/ES2-UFPI/UniVendas/issues/18) | sim | Na busca, o consumidor filtra pelos atalhos com foto e navega pela árvore de categorias, com os itens das categorias filhas. |
| US13 [#19](https://github.com/ES2-UFPI/UniVendas/issues/19) | sim | Além do mapa, o consumidor vê em lista quem está no campus agora. |
| US17 [#23](https://github.com/ES2-UFPI/UniVendas/issues/23) | sim | Em "Meu perfil", "Excluir minha conta", com confirmação, apaga a conta e todos os dados dela no servidor. |
| US15 [#21](https://github.com/ES2-UFPI/UniVendas/issues/21) | sim | Quem esqueceu a senha recebe um e-mail e define uma senha nova. |

Burndown (pontos restantes): 51 em 18/11, 51 em 20/11, 44 em 21/11, 9 em 23/11 e 0 em 24/11.

### Feedback do Product Owner

(Preencher depois da apresentação.)

### Retrospectiva

#### O que funcionou

- As três respostas ao feedback do Product Owner da Sprint 2 (chat, ocultar números e consumidor) foram entregues, junto com todo o restante do Product Backlog.
- A regra de privacidade dos números ficou no banco (RLS): o número oculto nem sai do servidor para os outros usuários, em vez de ser só escondido na tela.
- Os testes automatizados passaram de 357 para 655, e cada integrante escreveu testes nas próprias tarefas (ver [Evidência de testes por integrante](#evidência-de-testes-por-integrante)).
- O rodízio de revisão funcionou: nenhum PR entrou na `dev` sem a aprovação de outro integrante e sem o CI verde.

#### Problemas

1. **PRs empilhados mergeados na branch errada.** O [#186](https://github.com/ES2-UFPI/UniVendas/pull/186) (tela da conversa) e o [#189](https://github.com/ES2-UFPI/UniVendas/pull/189) (botão Chat) tinham como base a branch do PR anterior. Como essa branch não foi apagada depois do merge, os dois entraram na branch do PR anterior e não na `dev`, e precisaram ser reenviados ([#188](https://github.com/ES2-UFPI/UniVendas/pull/188) e [#192](https://github.com/ES2-UFPI/UniVendas/pull/192)).
2. **Conflitos no layout e nas rotas.** O chat, o "Meu perfil", a barra de navegação e o visual novo mexeram no `Layout.tsx` e no `App.tsx` na mesma semana, e alguns PRs precisaram resolver conflito antes do merge.
3. **Concentração no fim.** O visual novo (US21) dependia da navegação (US20) e do "Meu perfil" (US14), e só entrou no último dia, junto com a release.

#### Ações para os próximos trabalhos

1. PR que depende de outro abre com base `dev` direto, e não com a branch do PR anterior. Até o primeiro entrar, ele mostra os commits dos dois.
2. Depois do merge, apagar a branch do PR ("Delete branch").
3. Combinar na reunião diária quem mexe primeiro nos arquivos comuns (`App.tsx`, `Layout.tsx`, rotas).

### Avaliação da equipe

A pontuação normaliza a nota de cada integrante: a equipe tem 3 pontos para distribuir entre os 3 integrantes, e 1,0 significa que a pessoa trabalhou tanto quanto as outras.

| Integrante | Atividades desenvolvidas na Semana de Melhorias | Pontuação |
|---|---|---:|
| [Maria Eduarda](https://github.com/DudaGomes) | Responsável pela US21 (visual novo, 8 pts), pela US11 (busca, 4 pts) e pela US12 (categorias, 3 pts): busca no servidor sem diferenciar maiúsculas e acentos (#167), tela de busca (#168), itens das categorias filhas (#170), árvore de categorias (#171), componentes visuais comuns (#164) e o visual nas telas do consumidor (#165) e do vendedor (#166), em 7 PRs ([#198](https://github.com/ES2-UFPI/UniVendas/pull/198), [#199](https://github.com/ES2-UFPI/UniVendas/pull/199), [#200](https://github.com/ES2-UFPI/UniVendas/pull/200), [#201](https://github.com/ES2-UFPI/UniVendas/pull/201), [#203](https://github.com/ES2-UFPI/UniVendas/pull/203), [#204](https://github.com/ES2-UFPI/UniVendas/pull/204), [#205](https://github.com/ES2-UFPI/UniVendas/pull/205)). Revisou os PRs [#179](https://github.com/ES2-UFPI/UniVendas/pull/179), [#181](https://github.com/ES2-UFPI/UniVendas/pull/181), [#182](https://github.com/ES2-UFPI/UniVendas/pull/182) e [#183](https://github.com/ES2-UFPI/UniVendas/pull/183) do João. 15 pontos de tarefas. | 1,0 |
| [Antonio Inácio](https://github.com/antonioinaciodev) | Líder da semana: planejamento, quadro, wiki e release v1.0.0. Responsável pela US18 (chat, 12 pts), pela US19 (ocultar números, 5 pts) e pela US16 (instalar no celular, 1 pt): tabelas `conversas` e `mensagens` com RLS e tempo real (#152), domínio e `ChatRepository` (#153), tela da conversa (#154), tela "Conversas" (#155), botão "Chat" (#156), coluna `visivel` com a regra no banco (#157), interruptor "Mostrar" em "Meu perfil" (#158), só os contatos visíveis no balão e no perfil (#159) e o manifesto do PWA (#169), além das tarefas de base #177 e #178, em 11 PRs ([#184](https://github.com/ES2-UFPI/UniVendas/pull/184), [#185](https://github.com/ES2-UFPI/UniVendas/pull/185), [#187](https://github.com/ES2-UFPI/UniVendas/pull/187), [#188](https://github.com/ES2-UFPI/UniVendas/pull/188), [#192](https://github.com/ES2-UFPI/UniVendas/pull/192), [#193](https://github.com/ES2-UFPI/UniVendas/pull/193), [#194](https://github.com/ES2-UFPI/UniVendas/pull/194), [#195](https://github.com/ES2-UFPI/UniVendas/pull/195), [#196](https://github.com/ES2-UFPI/UniVendas/pull/196), [#206](https://github.com/ES2-UFPI/UniVendas/pull/206), [#207](https://github.com/ES2-UFPI/UniVendas/pull/207)). Revisou os 7 PRs da Duda e 5 do João ([#180](https://github.com/ES2-UFPI/UniVendas/pull/180), [#190](https://github.com/ES2-UFPI/UniVendas/pull/190), [#191](https://github.com/ES2-UFPI/UniVendas/pull/191), [#197](https://github.com/ES2-UFPI/UniVendas/pull/197), [#202](https://github.com/ES2-UFPI/UniVendas/pull/202)). 18 pontos de tarefas. | 1,0 |
| [João Marcelo](https://github.com/joaozin3661) | Responsável pela US14 (editar perfil, 3 pts), US20 (navegação, 6 pts), US13 (lista no campus, 2 pts), US17 (excluir conta, 3 pts) e US15 (recuperar senha, 4 pts): `atualizarPerfil` (#160), tela "Meu perfil" (#161), barra de navegação inferior (#162), modos consumidor e vendedor (#163), lista de quem está no campus (#172), função que exclui a conta em cascata (#173), "Excluir minha conta" (#174), provedor SMTP (#175) e telas de senha (#176), em 9 PRs ([#179](https://github.com/ES2-UFPI/UniVendas/pull/179), [#180](https://github.com/ES2-UFPI/UniVendas/pull/180), [#181](https://github.com/ES2-UFPI/UniVendas/pull/181), [#182](https://github.com/ES2-UFPI/UniVendas/pull/182), [#183](https://github.com/ES2-UFPI/UniVendas/pull/183), [#190](https://github.com/ES2-UFPI/UniVendas/pull/190), [#191](https://github.com/ES2-UFPI/UniVendas/pull/191), [#197](https://github.com/ES2-UFPI/UniVendas/pull/197), [#202](https://github.com/ES2-UFPI/UniVendas/pull/202)). Revisou os PRs do Antonio. 18 pontos de tarefas. | 1,0 |
| **Total** | | **3,0** |

### Integração contínua e testes

O workflow [CI](https://github.com/ES2-UFPI/UniVendas/actions/workflows/ci.yml) roda em todo PR e em todo push nas branches `dev` e `main`. O job `verificar` faz `npm ci`, `npm run lint` (ESLint), `npm run format:check` (Prettier), `npm test` (Vitest com Testing Library) e `npm run build` (TypeScript e Vite). Ele é obrigatório nas regras de proteção da `dev` e da `main`. Ao fim da semana são **655 testes em 69 arquivos**, todos passando ([execução do CI na release](https://github.com/ES2-UFPI/UniVendas/actions/runs/45317753102)).

As migrações novas (chat, contatos ocultos, busca e excluir conta) foram testadas também num PostgreSQL local, com cenários de quem pode e quem não pode ler e gravar cada tabela, antes de rodar no Supabase.

### Evidência de testes por integrante

| Integrante | Issue | PR | Testes escritos |
|---|---|---|---|
| Maria Eduarda | [#167](https://github.com/ES2-UFPI/UniVendas/issues/167) Busca no servidor | [#198](https://github.com/ES2-UFPI/UniVendas/pull/198) | `SupabaseBuscaRepository.test.ts` |
| Maria Eduarda | [#168](https://github.com/ES2-UFPI/UniVendas/issues/168) Tela de busca | [#199](https://github.com/ES2-UFPI/UniVendas/pull/199) | `BuscaPage.test.tsx`, `useBuscaViewModel.test.ts` |
| Maria Eduarda | [#171](https://github.com/ES2-UFPI/UniVendas/issues/171) Árvore de categorias | [#201](https://github.com/ES2-UFPI/UniVendas/pull/201) | `navegacaoCategorias.test.ts` |
| Maria Eduarda | [#164](https://github.com/ES2-UFPI/UniVendas/issues/164) Componentes visuais | [#203](https://github.com/ES2-UFPI/UniVendas/pull/203) | `componentes.test.tsx` |
| Maria Eduarda | [#165](https://github.com/ES2-UFPI/UniVendas/issues/165) Visual do consumidor | [#204](https://github.com/ES2-UFPI/UniVendas/pull/204) | `atalhos.test.ts`, `situacaoDoItem.test.ts`, `ItemDetalhePage.test.tsx`, `contagemNoCampus.test.ts` |
| Antonio Inácio | [#153](https://github.com/ES2-UFPI/UniVendas/issues/153) Domínio e `ChatRepository` | [#185](https://github.com/ES2-UFPI/UniVendas/pull/185) | `SupabaseChatRepository.test.ts`, `Conversa.test.ts`, `validacoesMensagem.test.ts` |
| Antonio Inácio | [#154](https://github.com/ES2-UFPI/UniVendas/issues/154) Tela da conversa | [#188](https://github.com/ES2-UFPI/UniVendas/pull/188) | `ConversaPage.test.tsx`, `useConversaViewModel.test.ts` |
| Antonio Inácio | [#155](https://github.com/ES2-UFPI/UniVendas/issues/155) Tela "Conversas" | [#187](https://github.com/ES2-UFPI/UniVendas/pull/187) | `ConversasPage.test.tsx`, `useConversasViewModel.test.ts`, `formatarQuando.test.ts` |
| Antonio Inácio | [#156](https://github.com/ES2-UFPI/UniVendas/issues/156) Botão "Chat" | [#192](https://github.com/ES2-UFPI/UniVendas/pull/192) | `BotaoChat.test.tsx`, `PerfilVendedorPage.test.tsx`, `useMapaViewModel.test.ts` |
| Antonio Inácio | [#158](https://github.com/ES2-UFPI/UniVendas/issues/158) Ocultar números em "Meu perfil" | [#194](https://github.com/ES2-UFPI/UniVendas/pull/194) | `useMeuPerfilViewModel.test.ts`, `MeuPerfilPage.test.tsx`, `SupabaseVendedorRepository.atualizar.test.ts` |
| João Marcelo | [#161](https://github.com/ES2-UFPI/UniVendas/issues/161) Tela "Meu perfil" | [#180](https://github.com/ES2-UFPI/UniVendas/pull/180) | `MeuPerfilPage.test.tsx`, `useMeuPerfilViewModel.test.ts` |
| João Marcelo | [#172](https://github.com/ES2-UFPI/UniVendas/issues/172) Lista de quem está no campus | [#181](https://github.com/ES2-UFPI/UniVendas/pull/181) | `ListaNoCampus.test.tsx`, `VisaoDoCampus.test.tsx`, `tempoDesdeSinal.test.ts` |
| João Marcelo | [#176](https://github.com/ES2-UFPI/UniVendas/issues/176) Telas de senha | [#183](https://github.com/ES2-UFPI/UniVendas/pull/183) | `EsqueciSenhaPage.test.tsx`, `NovaSenhaPage.test.tsx`, `useEsqueciSenhaViewModel.test.ts`, `useNovaSenhaViewModel.test.ts` |
| João Marcelo | [#174](https://github.com/ES2-UFPI/UniVendas/issues/174) Excluir minha conta | [#190](https://github.com/ES2-UFPI/UniVendas/pull/190) | `ExcluirContaSecao.test.tsx`, `useExcluirContaViewModel.test.ts` |
| João Marcelo | [#163](https://github.com/ES2-UFPI/UniVendas/issues/163) Modos consumidor e vendedor | [#197](https://github.com/ES2-UFPI/UniVendas/pull/197) | `modoDeUso.test.ts`, `Layout.test.tsx` |
