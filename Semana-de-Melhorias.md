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
| Release | v1.0.0 (a publicar) |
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

(Preencher no fim da semana.)

### O que foi implementado?

(Preencher no fim da semana.)

### Feedback do Product Owner

(Preencher depois da apresentação.)

### Retrospectiva

#### O que funcionou

#### Problemas

### Avaliação da equipe

A pontuação normaliza a nota de cada integrante: a equipe tem 3 pontos para distribuir entre os 3 integrantes, e 1,0 significa que a pessoa trabalhou tanto quanto as outras.

| Integrante | Atividades desenvolvidas na Semana de Melhorias | Pontuação |
|---|---|---:|
| [Maria Eduarda](https://github.com/DudaGomes) | | |
| [Antonio Inácio](https://github.com/antonioinaciodev) | | |
| [João Marcelo](https://github.com/joaozin3661) | | |
| **Total** | | **3,0** |
