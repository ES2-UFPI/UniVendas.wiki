## Planejamento das sprints

### Visão geral

As histórias do [Product Backlog](Product-Backlog) são distribuídas em sprints de uma semana, seguindo a ordem de prioridade. A Sprint 1 permite criar conta, entrar e virar vendedor. A Sprint 2 coloca o vendedor no mapa, que é o objetivo central do app.

| Sprint | Período | Histórias |
|---|---|---|
| 1 | 15/10 a 22/10 | US01, US02, US03 |
| 2 | a definir | US04, US05, US06, US07 |

As histórias US08 a US17 ainda não têm sprint.

## Sprint 1

### Informações da sprint

| Descrição | Valor |
|---|---|
| Data de início | 15/10/2026 |
| Data de término | 22/10/2026 |
| Duração | 1 semana |
| Líder da sprint | [Antonio Inácio](https://github.com/antonioinaciodev) |
| Total de pontos planejados | 9 |
| Quadro | [GitHub Project UniVendas](https://github.com/orgs/ES2-UFPI/projects/132) |

### Meta da sprint

Ao fim da sprint, o UniVendas está publicado e qualquer pessoa consegue **criar uma conta, entrar e se tornar vendedora**, cadastrando nome, descrição, foto e contato.

### Equipe

| Membro |
|---|
| [Maria Eduarda](https://github.com/DudaGomes) |
| [Antonio Inácio](https://github.com/antonioinaciodev) |
| [João Marcelo](https://github.com/joaozin3661) |

### Planejamento da Sprint 1

| História de usuário | Atividades planejadas na sprint | Pontos | Responsável(is) |
|---|---|---:|---|
| US01 - Criar conta com e-mail e senha [#5](https://github.com/ES2-UFPI/UniVendas/issues/5) | [#50](https://github.com/ES2-UFPI/UniVendas/issues/50) Criar o projeto no Supabase e conectar o app<br>[#51](https://github.com/ES2-UFPI/UniVendas/issues/51) Criar a tabela `perfis` e o trigger que cria o perfil no cadastro<br>[#52](https://github.com/ES2-UFPI/UniVendas/issues/52) Criar o repositório de autenticação com o cadastro<br>[#53](https://github.com/ES2-UFPI/UniVendas/issues/53) Validar e-mail e senha<br>[#54](https://github.com/ES2-UFPI/UniVendas/issues/54) Criar a tela de cadastro | 2 | _a definir_ |
| US02 - Entrar e sair da conta [#6](https://github.com/ES2-UFPI/UniVendas/issues/6) | [#55](https://github.com/ES2-UFPI/UniVendas/issues/55) Implementar entrar e sair no repositório de autenticação<br>[#56](https://github.com/ES2-UFPI/UniVendas/issues/56) Criar a tela de login e o botão de sair<br>[#57](https://github.com/ES2-UFPI/UniVendas/issues/57) Manter a sessão ao reabrir o app<br>[#58](https://github.com/ES2-UFPI/UniVendas/issues/58) Bloquear as telas internas para quem não está logado | 2 | _a definir_ |
| US03 - Criar perfil de vendedor ambulante [#7](https://github.com/ES2-UFPI/UniVendas/issues/7) | [#59](https://github.com/ES2-UFPI/UniVendas/issues/59) Criar as tabelas `vendedores` e `contatos`, com as regras de acesso<br>[#60](https://github.com/ES2-UFPI/UniVendas/issues/60) Criar o bucket de fotos no Storage, com as regras de acesso<br>[#61](https://github.com/ES2-UFPI/UniVendas/issues/61) Salvar o perfil com a `VendedorFactory` e o repositório de vendedores<br>[#62](https://github.com/ES2-UFPI/UniVendas/issues/62) Validar nome, contato e telefone (55 + DDD)<br>[#63](https://github.com/ES2-UFPI/UniVendas/issues/63) Criar a tela "Quero vender", com a foto comprimida no celular | 5 | _a definir_ |

Cada atividade é uma issue do tipo Task, ligada como sub-issue da sua história e marcada com o milestone Sprint 1. Também entram na sprint três tarefas de base, que preparam o projeto e não pertencem a uma história: [#64](https://github.com/ES2-UFPI/UniVendas/issues/64) Criar o projeto React + TypeScript e o padrão de branches; [#65](https://github.com/ES2-UFPI/UniVendas/issues/65) Configurar o CI e a publicação no Netlify; [#66](https://github.com/ES2-UFPI/UniVendas/issues/66) Definir a Definition of Done da equipe.

Os pontos foram estimados pela equipe com Planning Poker, na escala 1, 2, 3, 5, 8 e 13.

### Sprint Review

A preencher no fechamento da sprint.

### Retrospectiva da sprint

A preencher no fechamento da sprint.
