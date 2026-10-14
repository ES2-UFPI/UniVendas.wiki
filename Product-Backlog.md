## Product Backlog

O backlog está em ordem de prioridade. A ordem segue o valor para o usuário, respeitando as dependências: não há presença sem perfil de vendedor, nem perfil sem conta. O objetivo central do MVP é **o vendedor ficar ativo no campus, o estudante encontrá-lo no mapa e chamá-lo no WhatsApp**.

- **Quadro:** _link do GitHub Project (a criar)_
- **Regras citadas:** ver [Regras de Negócio](Regras-de-Negócio)
- **Pontos:** estimativa de esforço em escala de Fibonacci (1, 2, 3, 5, 8, 13), revista pela equipe no Planning Poker de cada sprint.
- **Tipos:** **História** é uma funcionalidade que o usuário percebe; **Técnico** é um habilitador necessário para as histórias.

### Itens do MVP

| Prioridade | ID | Tipo | Item | Critérios de aceitação | Pontos | Sprint |
|---|---|---|---|---|---|---|
| 1 | T01 | Técnico | Configurar o projeto: Vite + React 19 + TypeScript + Tailwind CSS + ESLint/Prettier + Vitest + `vite-plugin-pwa`, com a estrutura de pastas da arquitetura | `npm run dev`, `lint`, `test` e `build` funcionam; app instalável com nome e ícone | 3 | 1 |
| 2 | T02 | Técnico | Integração e entrega contínuas: GitHub Actions (lint, testes, build) e deploy no Netlify | Todo PR roda o pipeline; cada push na `main` publica o app; recarregar uma rota interna não dá 404 | 2 | 1 |
| 3 | T03 | Técnico | Banco de dados da Sprint 1: projeto Supabase, migrações de `perfis`, `vendedores` e `contatos`, RLS, bucket de fotos e tipos gerados | Migrações versionadas em `supabase/migrations`; perfil criado automaticamente no cadastro; RLS testada | 3 | 1 |
| 4 | T04 | Técnico | Módulo Core: `SupabaseService`, rotas com rota protegida, layout base mobile, store de sessão e tratamento de erros | Rotas internas exigem login; erros aparecem com mensagem amigável | 3 | 1 |
| 5 | US01 | História | Como estudante, quero criar uma conta com e-mail e senha para usar o app. | E-mail válido e senha com 6 ou mais caracteres; conta criada já entra no app (RN01) | 2 | 1 |
| 6 | US02 | História | Como usuário, quero entrar e sair da minha conta. | A sessão continua ao reabrir o app; mensagem clara para senha errada (RN04) | 2 | 1 |
| 7 | US03 | História | Como pessoa que vende no campus, quero criar meu perfil de vendedor ambulante. | Nome de exibição e um contato obrigatórios; foto opcional de até 2 MB; um perfil por conta (RN02, RN06, RN10, RN21) | 5 | 1 |
| 8 | T05 | Técnico | Banco de dados da Sprint 2: `presenca`, função `registrar_presenca` com o perímetro do campus, `pg_cron` e Realtime | Função recusa ponto fora do campus; `pg_cron` desliga quem está sem sinal | 3 | 2 |
| 9 | US04 | História | Como ambulante, quero ligar "Estou no campus" para aparecer no mapa. | Exige permissão de localização; recusa fora do perímetro; marcador segue o GPS ou fica no ponto escolhido; referência opcional (RN12 a RN15, RN18) | 8 | 2 |
| 10 | US05 | História | Como ambulante, quero desligar meu status, e ser desligado sozinho se sair do campus ou ficar sem sinal. | Desligar apaga a posição; sair do perímetro desliga; 30 min sem sinal desliga; reabrir o app no campus reativa (RN15 a RN17) | 3 | 2 |
| 11 | US06 | História | Como estudante, quero ver no mapa do campus quem está vendendo agora. | Mapa centrado no campus; marcadores aparecem, se movem e somem sem recarregar a página | 5 | 2 |
| 12 | US07 | História | Como estudante, quero chamar o vendedor no WhatsApp ou ligar para ele. | Abre o WhatsApp com mensagem pronta ou o discador; disponível no marcador do mapa (RN20) | 2 | 2 |
| 13 | T06 | Técnico | Workflow agendado que impede o Supabase gratuito de pausar por inatividade | Roda a cada 3 dias e faz uma consulta simples | 1 | 2 |
| 14 | US08 | História | Como ambulante, quero cadastrar, editar e remover os itens que vendo. | Nome, preço, categoria folha e foto opcional; só o dono edita (RN07, RN11) | 5 | A definir |
| 15 | US09 | História | Como ambulante, quero marcar um item como esgotado ou disponível com um toque. | Item esgotado aparece riscado no perfil e na busca (RN08, RN09) | 1 | A definir |
| 16 | US10 | História | Como estudante, quero ver o perfil do vendedor com itens, status e contatos. | Mostra "fora do campus agora" quando ele está desligado (RN19) | 3 | A definir |
| 17 | US11 | História | Como estudante, quero buscar por nome de produto ou de vendedor. | Ignora maiúsculas e acentos; disponíveis primeiro, esgotados riscados depois | 3 | A definir |
| 18 | US12 | História | Como estudante, quero navegar pelas categorias (Alimentação, Doces, Brownie). | Escolher uma categoria pai traz os itens das categorias filhas | 3 | A definir |
| 19 | US13 | História | Como estudante, quero ver uma lista de quem está no campus agora, além do mapa. | Mesma fonte de dados do mapa; mais recentes primeiro | 2 | A definir |
| 20 | US14 | História | Como vendedor, quero editar meu perfil e meus contatos. | Mesmas validações da US03 | 2 | A definir |
| 21 | US15 | História | Como usuário, quero recuperar minha senha. | Link por e-mail; exige configurar um provedor SMTP próprio | 3 | A definir |
| 22 | US16 | História | Como usuário, quero instalar o app na tela inicial do celular. | Abre em tela cheia no Android e no iOS, com ícone e nome | 1 | A definir |
| 23 | US17 | História | Como usuário, quero excluir minha conta e meus dados. | Apaga tudo em cascata (RN05) | 2 | A definir |

### Incremento 2 (ainda sem ordem)

- Quiosque com horário de funcionamento no mapa
- Prestador de serviço e Fórum de Serviços
- Avaliações dos vendedores
- Denúncias e painel de moderação
- Contato por Instagram
