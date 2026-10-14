## Product Backlog

O backlog está em ordem de prioridade. A ordem segue o valor para o usuário, respeitando as dependências: não há presença sem perfil de vendedor, nem perfil sem conta. O objetivo central do MVP é **o vendedor ficar ativo no campus, o estudante encontrá-lo no mapa e chamá-lo no WhatsApp**.

- **Quadro:** [GitHub Project UniVendas](LINK_DO_QUADRO). Cada história abaixo tem uma issue com o mesmo ID no título (ex.: `[US03]`).
- **Regras citadas:** ver [Regras de Negócio](Regras-de-Negócio)
- **Pontos:** estimativa de esforço em escala de Fibonacci (1, 2, 3, 5, 8, 13), revista pela equipe no Planning Poker de cada sprint.
- **Só histórias de usuário:** o trabalho técnico (configurar o projeto, criar tabelas, montar o pipeline) não é item do backlog. Ele entra como atividade da primeira história que precisa dele, como mostra o [planejamento da Sprint 1](Sprint-1-Planejamento).

### Histórias do MVP

| Prioridade | ID | História | Critérios de aceitação | Pontos | Sprint |
|---|---|---|---|---|---|
| 1 | US01 | Como estudante, quero criar uma conta com e-mail e senha para usar o app. | E-mail válido e senha com 6 ou mais caracteres; conta criada já entra no app (RN01); inclui configurar o projeto, a tabela `perfis` e a publicação no Netlify | 8 | 1 |
| 2 | US02 | Como usuário, quero entrar e sair da minha conta. | A sessão continua ao reabrir o app; mensagem clara para senha errada; rotas internas exigem login (RN04) | 5 | 1 |
| 3 | US03 | Como pessoa que vende no campus, quero criar meu perfil de vendedor ambulante. | Nome de exibição e um contato obrigatórios; foto opcional de até 2 MB; um perfil por conta (RN02, RN06, RN10, RN21); inclui as tabelas `vendedores` e `contatos` e o bucket de fotos | 8 | 1 |
| 4 | US04 | Como ambulante, quero ligar "Estou no campus" para aparecer no mapa. | Exige permissão de localização; recusa fora do perímetro; marcador segue o GPS ou fica no ponto escolhido; referência opcional (RN12 a RN15, RN18); inclui a tabela `presenca` e a função `registrar_presenca` | 8 | 2 |
| 5 | US05 | Como ambulante, quero desligar meu status, e ser desligado sozinho se sair do campus ou ficar sem sinal. | Desligar apaga a posição; sair do perímetro desliga; 30 min sem sinal desliga, com `pg_cron`; reabrir o app no campus reativa (RN15 a RN17) | 5 | 2 |
| 6 | US06 | Como estudante, quero ver no mapa do campus quem está vendendo agora. | Mapa centrado no campus; marcadores aparecem, se movem e somem sem recarregar a página, com o Realtime do Supabase | 5 | 2 |
| 7 | US07 | Como estudante, quero chamar o vendedor no WhatsApp ou ligar para ele. | Abre o WhatsApp com mensagem pronta ou o discador; disponível no marcador do mapa (RN20) | 2 | 2 |
| 8 | US08 | Como ambulante, quero cadastrar, editar e remover os itens que vendo. | Nome, preço, categoria folha e foto opcional; só o dono edita (RN07, RN11) | 5 | A definir |
| 9 | US09 | Como ambulante, quero marcar um item como esgotado ou disponível com um toque. | Item esgotado aparece riscado no perfil e na busca (RN08, RN09) | 1 | A definir |
| 10 | US10 | Como estudante, quero ver o perfil do vendedor com itens, status e contatos. | Mostra "fora do campus agora" quando ele está desligado (RN19) | 3 | A definir |
| 11 | US11 | Como estudante, quero buscar por nome de produto ou de vendedor. | Ignora maiúsculas e acentos; disponíveis primeiro, esgotados riscados depois | 3 | A definir |
| 12 | US12 | Como estudante, quero navegar pelas categorias (Alimentação, Doces, Brownie). | Escolher uma categoria pai traz os itens das categorias filhas | 3 | A definir |
| 13 | US13 | Como estudante, quero ver uma lista de quem está no campus agora, além do mapa. | Mesma fonte de dados do mapa; mais recentes primeiro | 2 | A definir |
| 14 | US14 | Como vendedor, quero editar meu perfil e meus contatos. | Mesmas validações da US03 | 2 | A definir |
| 15 | US15 | Como usuário, quero recuperar minha senha. | Link por e-mail; exige configurar um provedor SMTP próprio | 3 | A definir |
| 16 | US16 | Como usuário, quero instalar o app na tela inicial do celular. | Abre em tela cheia no Android e no iOS, com ícone e nome | 1 | A definir |
| 17 | US17 | Como usuário, quero excluir minha conta e meus dados. | Apaga tudo em cascata (RN05) | 2 | A definir |

### Incremento 2 (ainda sem ordem)

- Quiosque com horário de funcionamento no mapa
- Prestador de serviço e Fórum de Serviços
- Avaliações dos vendedores
- Denúncias e painel de moderação
- Contato por Instagram
