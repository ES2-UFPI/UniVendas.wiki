## Regras de negócio

Esta página reúne as regras que o MVP precisa cumprir, decididas pela equipe em 13/10/2026. Onde a coluna diz **servidor**, a regra é garantida no banco (RLS, função ou trigger), porque o código do navegador pode ser alterado. Onde diz **app**, a regra é só de interface.

### Conta e acesso

| ID | Regra | Onde é garantida |
|---|---|---|
| RN01 | Qualquer e-mail válido pode se cadastrar. No MVP, o cadastro não exige confirmação por e-mail. | Supabase Auth ("Confirm email" desligado) |
| RN02 | Toda conta é compradora. A conta vira vendedora ao criar um perfil de vendedor, sem trocar de conta. Cada conta tem no máximo um perfil de vendedor. | Servidor (`vendedores.perfil_id` único) |
| RN03 | Moderador é uma marcação na conta (`eh_moderador`), usada só no incremento 2. | Servidor |
| RN04 | Só usuários logados usam o app. Telefone e WhatsApp dos vendedores nunca ficam públicos na internet. | Servidor (RLS só para `authenticated`) |
| RN05 | O usuário pode excluir a própria conta, o que apaga perfil, vendedor, itens, contatos e presença (LGPD). | Servidor (`on delete cascade`) |

### Perfil de vendedor e catálogo

| ID | Regra | Onde é garantida |
|---|---|---|
| RN06 | Para criar o perfil de vendedor são obrigatórios o nome de exibição e ao menos um contato (WhatsApp ou telefone). Descrição e foto são opcionais. | App + servidor |
| RN07 | Um item tem nome, preço (maior ou igual a zero, em reais), uma categoria folha (ex.: Brownie, e não Doces) e foto opcional. | App + servidor (`check`) |
| RN08 | Não há contagem de estoque. Cada item está **disponível** ou **esgotado**, e o vendedor alterna com um toque. | Servidor (coluna `disponivel`) |
| RN09 | Item esgotado continua aparecendo no perfil do vendedor e na busca, riscado e com a marca "Esgotado". Na busca, ele vem depois dos itens disponíveis. | App |
| RN10 | Foto de item ou de perfil: só imagem, com até 2 MB depois de comprimida no celular. | App + servidor (política do Storage) |
| RN11 | Só o dono altera o próprio perfil, itens, contatos e presença. | Servidor (RLS) |

### Presença do ambulante

| ID | Regra | Onde é garantida |
|---|---|---|
| RN12 | Para ficar ativo, o vendedor precisa permitir o acesso à localização do celular. Sem permissão, o botão "Estou no campus" não liga. | App |
| RN13 | Enquanto o vendedor está ativo e com o app aberto, o app acompanha a localização real dele e envia um sinal ao servidor a cada 2 minutos ou quando ele se move mais de 25 m. O marcador no mapa segue essa posição. | App + servidor |
| RN14 | O vendedor pode escolher um ponto fixo no mapa, dentro do campus, para o marcador. Mesmo assim, a localização real continua sendo acompanhada para a regra RN15. | App + servidor |
| RN15 | A ativação é recusada se a localização real estiver fora do perímetro do campus Ministro Petrônio Portella (com tolerância de cerca de 100 m pela imprecisão do GPS). Se o vendedor já estiver ativo e a localização real sair do perímetro, o status é desligado automaticamente. | Servidor (função `registrar_presenca`) + app |
| RN16 | Não há tempo fixo de expiração. O servidor desliga automaticamente quem ficar **30 minutos** sem enviar sinal (app fechado, tela bloqueada, sem internet ou sem bateria). Ao reabrir o app dentro do campus, o vendedor volta a ficar ativo sozinho. | Servidor (`pg_cron`) + app |
| RN17 | Ao desligar, manual ou automaticamente, a posição é apagada. A localização real só é usada para checar o perímetro: quando o vendedor escolheu um ponto fixo, só esse ponto é gravado. | Servidor |
| RN18 | O campo "referência" (ex.: "em frente ao CCN") é opcional, com até 80 caracteres. | App + servidor |
| RN19 | Vendedor desligado some só do mapa. Ele continua na busca e no perfil, com a marca "fora do campus agora". | App |

### Contato

| ID | Regra | Onde é garantida |
|---|---|---|
| RN20 | O botão de WhatsApp abre a conversa com a mensagem "Oi! Vi seu anúncio no UniVendas" e o nome do item, quando houver. O botão de telefone abre o discador. Instagram fica para o incremento 2. | App |
| RN21 | Números de telefone e WhatsApp são guardados no formato internacional (55 + DDD + número) e validados no cadastro. | App + servidor |

### Incremento 2

- **Quiosque:** aparece no mapa dentro do horário de funcionamento cadastrado, com a opção "fechado hoje" para exceções.
- **Prestador de serviço:** nunca aparece no mapa. Ele aparece na busca, no perfil e no Fórum de Serviços.
- **Moderação:** denúncias e painel de moderação. Como o cadastro é aberto a qualquer e-mail (RN01), a principal proteção do MVP contra perfis falsos no mapa é a regra de perímetro (RN15).
