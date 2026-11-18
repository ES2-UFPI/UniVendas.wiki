### Product Backlog

O backlog está em ordem de prioridade, pelo valor para o usuário. O centro do MVP é **o vendedor ficar ativo no campus, o consumidor encontrá-lo no mapa e falar com ele**, por isso essas funções vêm primeiro. **Consumidor** é qualquer pessoa da comunidade do campus que compra: estudantes, professores, funcionários e visitantes. O período tem **duas sprints e uma semana de melhorias**: as posições 1 a 5 formam a Sprint 1, as posições 6 a 10 a Sprint 2, e as posições 11 a 21 a [Semana de Melhorias](Semana-de-Melhorias) (18/11 a 24/11), que atende ao feedback do Product Owner e termina o backlog. Conta e login (US01 e US02) não são o objetivo do app, mas entram na Sprint 1 porque o vendedor precisa de uma conta para aparecer no mapa.

- **Quadro:** [GitHub Project UniVendas](https://github.com/orgs/ES2-UFPI/projects/132). Cada história abaixo tem uma issue com o mesmo ID no título (ex.: `US03 - Criar perfil de vendedor ambulante`). As tarefas são sub-issues da história.
- **Regras citadas:** ver [Regras de Negócio](Regras-de-Negócio)
- **Pontos:** estimativa de esforço em escala de Fibonacci (1, 2, 3, 5, 8, 13), revista pela equipe no Planning Poker. Quando a história é quebrada em atividades (sub-issues), cada atividade recebe pontos e a história passa a valer a soma deles.
- **Prioridade no quadro (campo Priority):** P0 = Sprint 1 (posições 1 a 5), P1 = Sprint 2 (6 a 10), P2 = Semana de Melhorias (11 a 21).

### Histórias

| Prioridade | ID | História | Critérios de aceitação | Pontos | Sprint |
|---|---|---|---|---|---|
| 1 | US04 | Como ambulante, quero ligar "Estou no campus" para aparecer no mapa. | Exige permissão de localização (RN12); recusa fora do perímetro do campus (RN15); marcador na posição atual do vendedor; referência opcional (RN18) | 8 | [1](Sprint-1) |
| 2 | US06 | Como consumidor, quero ver no mapa do campus quem está vendendo agora. | Mapa centrado no campus; marcadores aparecem e somem sem recarregar a página; tocar no marcador mostra o nome e a referência | 6 | [1](Sprint-1) |
| 3 | US03 | Como pessoa que vende no campus, quero criar meu perfil de vendedor ambulante. | Nome de exibição e um contato obrigatórios; foto opcional de até 2 MB; um perfil por conta (RN02, RN06, RN10, RN21) | 11 | [1](Sprint-1) |
| 4 | US01 | Como consumidor, quero criar uma conta com e-mail e senha para usar o app. | E-mail válido e senha com 6 ou mais caracteres; conta criada já entra no app (RN01) | 7 | [1](Sprint-1) |
| 5 | US02 | Como usuário, quero entrar e sair da minha conta. | A sessão continua ao reabrir o app; mensagem clara para senha errada (RN04) | 6 | [1](Sprint-1) |
| 6 | US07 | Como consumidor, quero chamar o vendedor no WhatsApp ou ligar para ele. | Abre o WhatsApp com mensagem pronta ou o discador; disponível no marcador do mapa (RN20) | 3 | [2](Sprint-2) |
| 7 | US08 | Como ambulante, quero cadastrar, editar e remover os itens que vendo. | Nome, preço, categoria folha e foto opcional; só o dono edita (RN07, RN11) | 13 | [2](Sprint-2) |
| 8 | US05 | Como ambulante, quero que meu marcador acompanhe minha posição ou fique num ponto escolhido, e quero desligar meu status, ou ser desligado sozinho se sair do campus ou ficar sem sinal. | Marcador segue o GPS (RN13) ou fica no ponto escolhido (RN14); desligar apaga a posição; sair do perímetro desliga; 30 min sem sinal desliga; reabrir o app no campus reativa (RN15 a RN17) | 15 | [2](Sprint-2) |
| 9 | US10 | Como consumidor, quero ver o perfil do vendedor com itens, status e contatos. | Mostra "fora do campus agora" quando ele está desligado (RN19) | 6 | [2](Sprint-2) |
| 10 | US09 | Como ambulante, quero marcar um item como esgotado ou disponível com um toque. | Item esgotado aparece riscado no perfil e na busca (RN08, RN09) | 2 | [2](Sprint-2) |
| 11 | US18 | Como consumidor, quero conversar com o vendedor pelo chat do app, sem precisar do número dele. | Conversa aberta pelo balão do marcador ou pelo perfil do vendedor; só texto; mensagens chegam sem recarregar; a tela "Conversas" lista as conversas; histórico guardado; só os dois participantes leem a conversa (RN22, RN23) | 12 | [Semana](Semana-de-Melhorias) |
| 12 | US19 | Como vendedor, quero escolher quais dos meus números ficam ocultos, por privacidade. | Cada contato pode ficar oculto; contato oculto não chega a outros usuários; com todos ocultos, o balão e o perfil mostram só o botão "Chat" (RN06, RN24) | 5 | [Semana](Semana-de-Melhorias) |
| 13 | US14 | Como vendedor, quero editar meu perfil e meus contatos. | Mesmas validações da US03; é na tela "Meu perfil" que o vendedor oculta os números (US19) | 3 | [Semana](Semana-de-Melhorias) |
| 14 | US20 | Como usuário, quero usar o app como consumidor ou como vendedor, com navegação de aplicativo. | Barra de navegação inferior; abas do consumidor (Mapa, Buscar, Conversas) separadas das do vendedor (Painel, Meus itens, Meu perfil, Conversas); quem tem perfil de vendedor troca de modo sem sair da conta (RN02) | 6 | [Semana](Semana-de-Melhorias) |
| 15 | US21 | Como usuário, quero que todas as telas tenham o mesmo visual da tela de login. | Mesmas cores, botões, cartões e campos em todas as telas; funciona no celular e no computador | 8 | [Semana](Semana-de-Melhorias) |
| 16 | US11 | Como consumidor, quero buscar por nome de produto ou de vendedor. | Ignora maiúsculas e acentos; disponíveis primeiro, esgotados riscados depois | 4 | [Semana](Semana-de-Melhorias) |
| 17 | US16 | Como usuário, quero instalar o app na tela inicial do celular. | Abre em tela cheia no Android e no iOS, com ícone e nome | 1 | [Semana](Semana-de-Melhorias) |
| 18 | US12 | Como consumidor, quero navegar pelas categorias (Alimentação, Doces, Brownie). | Escolher uma categoria pai traz os itens das categorias filhas | 3 | [Semana](Semana-de-Melhorias) |
| 19 | US13 | Como consumidor, quero ver uma lista de quem está no campus agora, além do mapa. | Mesma fonte de dados do mapa; mais recentes primeiro | 2 | [Semana](Semana-de-Melhorias) |
| 20 | US17 | Como usuário, quero excluir minha conta e meus dados. | Apaga tudo em cascata, inclusive as conversas (RN05) | 3 | [Semana](Semana-de-Melhorias) |
| 21 | US15 | Como usuário, quero recuperar minha senha. | Link por e-mail; exige configurar um provedor SMTP próprio | 4 | [Semana](Semana-de-Melhorias) |

### Incremento 2 (ainda sem ordem)

- Quiosque com horário de funcionamento no mapa
- Prestador de serviço e Fórum de Serviços
- Avaliações dos vendedores
- Denúncias e painel de moderação
- Contato por Instagram
- Aviso de mensagem nova do chat com o app fechado
