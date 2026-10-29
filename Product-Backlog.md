### Product Backlog

O backlog está em ordem de prioridade, pelo valor para o usuário. O centro do MVP é **o vendedor ficar ativo no campus, o estudante encontrá-lo no mapa e chamá-lo no WhatsApp**, por isso essas funções vêm primeiro. O período tem **duas sprints**: as posições 1 a 5 formam a Sprint 1, as posições 6 a 10 a Sprint 2, e o restante fica para depois do período. Conta e login (US01 e US02) não são o objetivo do app, mas entram na Sprint 1 porque o vendedor precisa de uma conta para aparecer no mapa.

- **Quadro:** [GitHub Project UniVendas](https://github.com/orgs/ES2-UFPI/projects/132). Cada história abaixo tem uma issue com o mesmo ID no título (ex.: `US03 - Criar perfil de vendedor ambulante`). As tarefas de uma sprint são sub-issues da história.
- **Regras citadas:** ver [Regras de Negócio](Regras-de-Negócio)
- **Pontos:** estimativa de esforço em escala de Fibonacci (1, 2, 3, 5, 8, 13), revista pela equipe no Planning Poker de cada sprint. Quando a história é quebrada em atividades (sub-issues), cada atividade recebe pontos e a história passa a valer a soma deles; por isso as histórias da Sprint 1 mudaram de valor. As demais mantêm a estimativa inicial até ganharem atividades.
- **Prioridade no quadro (campo Priority):** P0 = Sprint 1 (posições 1 a 5), P1 = Sprint 2 (6 a 10), P2 = fora das 2 sprints (11 a 17).

### Histórias

| Prioridade | ID | História | Critérios de aceitação | Pontos | Sprint |
|---|---|---|---|---|---|
| 1 | US04 | Como ambulante, quero ligar "Estou no campus" para aparecer no mapa. | Exige permissão de localização (RN12); recusa fora do perímetro do campus (RN15); marcador na posição atual do vendedor; referência opcional (RN18) | 8 || [1](Sprint-1) |
| 2 | US06 | Como estudante, quero ver no mapa do campus quem está vendendo agora. | Mapa centrado no campus; marcadores aparecem e somem sem recarregar a página; tocar no marcador mostra o nome e a referência | 6 || [1](Sprint-1) |
| 3 | US03 | Como pessoa que vende no campus, quero criar meu perfil de vendedor ambulante. | Nome de exibição e um contato obrigatórios; foto opcional de até 2 MB; um perfil por conta (RN02, RN06, RN10, RN21) | 11 || [1](Sprint-1) |
| 4 | US01 | Como estudante, quero criar uma conta com e-mail e senha para usar o app. | E-mail válido e senha com 6 ou mais caracteres; conta criada já entra no app (RN01) | 7 || [1](Sprint-1) |
| 5 | US02 | Como usuário, quero entrar e sair da minha conta. | A sessão continua ao reabrir o app; mensagem clara para senha errada (RN04) | 6 || [1](Sprint-1) |
| 6 | US07 | Como estudante, quero chamar o vendedor no WhatsApp ou ligar para ele. | Abre o WhatsApp com mensagem pronta ou o discador; disponível no marcador do mapa (RN20) | 2 || [2](Sprint-2) |
| 7 | US08 | Como ambulante, quero cadastrar, editar e remover os itens que vendo. | Nome, preço, categoria folha e foto opcional; só o dono edita (RN07, RN11) | 5 || [2](Sprint-2) |
| 8 | US05 | Como ambulante, quero que meu marcador acompanhe minha posição ou fique num ponto escolhido, e quero desligar meu status, ou ser desligado sozinho se sair do campus ou ficar sem sinal. | Marcador segue o GPS (RN13) ou fica no ponto escolhido (RN14); desligar apaga a posição; sair do perímetro desliga; 30 min sem sinal desliga; reabrir o app no campus reativa (RN15 a RN17) | 8 || [2](Sprint-2) |
| 9 | US10 | Como estudante, quero ver o perfil do vendedor com itens, status e contatos. | Mostra "fora do campus agora" quando ele está desligado (RN19) | 3 || [2](Sprint-2) |
| 10 | US09 | Como ambulante, quero marcar um item como esgotado ou disponível com um toque. | Item esgotado aparece riscado no perfil e na busca (RN08, RN09) | 1 || [2](Sprint-2) |
| 11 | US11 | Como estudante, quero buscar por nome de produto ou de vendedor. | Ignora maiúsculas e acentos; disponíveis primeiro, esgotados riscados depois | 3 | Depois do período |
| 12 | US12 | Como estudante, quero navegar pelas categorias (Alimentação, Doces, Brownie). | Escolher uma categoria pai traz os itens das categorias filhas | 3 | Depois do período |
| 13 | US13 | Como estudante, quero ver uma lista de quem está no campus agora, além do mapa. | Mesma fonte de dados do mapa; mais recentes primeiro | 2 | Depois do período |
| 14 | US14 | Como vendedor, quero editar meu perfil e meus contatos. | Mesmas validações da US03 | 2 | Depois do período |
| 15 | US15 | Como usuário, quero recuperar minha senha. | Link por e-mail; exige configurar um provedor SMTP próprio | 3 | Depois do período |
| 16 | US16 | Como usuário, quero instalar o app na tela inicial do celular. | Abre em tela cheia no Android e no iOS, com ícone e nome | 1 | Depois do período |
| 17 | US17 | Como usuário, quero excluir minha conta e meus dados. | Apaga tudo em cascata (RN05) | 2 | Depois do período |

### Incremento 2 (ainda sem ordem)

- Quiosque com horário de funcionamento no mapa
- Prestador de serviço e Fórum de Serviços
- Avaliações dos vendedores
- Denúncias e painel de moderação
- Contato por Instagram
