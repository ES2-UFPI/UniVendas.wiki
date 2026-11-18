## 3. Diagrama de implantação

```mermaid
flowchart LR
    subgraph CEL["«device» Smartphone do usuário<br/>Android (Chrome) / iOS (Safari)"]
        PWAM["«artifact»<br/>PWA Univendas<br/>(HTML/JS/CSS + service worker + manifest)<br/>instalado na tela inicial"]
        GPSD["«device» GPS"]
    end

    subgraph PC["«device» Navegador desktop"]
        PWAD["«artifact»<br/>PWA Univendas<br/>(demonstração e moderação)"]
    end

    subgraph HOST["«execution environment»<br/>Hospedagem estática (Netlify · CDN · HTTPS)"]
        STATIC["build do Vite<br/>index.html · bundles JS/CSS · manifest · sw.js"]
    end

    subgraph SUPA["«node» Supabase Cloud — região sa-east-1 (São Paulo)"]
        GW["API Gateway (Kong)<br/>valida JWT / anon key"]
        REST["PostgREST<br/>API REST automática"]
        AUTHN["Auth (GoTrue)"]
        RTN["Realtime (Elixir)"]
        STOR["Storage<br/>(fotos de produtos)"]
        EDGE["Edge Functions<br/>(Deno, incremento 2)"]
        subgraph DBN["«execution environment» PostgreSQL (versão gerenciada pelo Supabase)"]
            TAB[("tabelas + RLS")]
            FN["funções SQL<br/>registrar_presenca · buscar_itens"]
            CRON["extensão pg_cron<br/>(desliga presença sem sinal há 30 min)"]
        end
    end

    subgraph EXT["Sistemas externos"]
        OSM["Servidor de tiles<br/>OpenStreetMap"]
        SMTP["Provedor SMTP<br/>(recuperação de senha)"]
        WA["App WhatsApp / discador<br/>(no próprio celular)"]
    end

    subgraph CI["«node» GitHub"]
        REPO["Repositório + Actions<br/>(lint, testes, build Vite,<br/>consulta agendada anti-pausa)"]
    end

    GPSD --- PWAM
    CEL -- "HTTPS · baixa e atualiza o PWA" --> STATIC
    PC -- "HTTPS · baixa e atualiza o PWA" --> STATIC
    PWAM -- "HTTPS 443 · REST/JSON" --> GW
    PWAM -- "WSS 443 · Realtime" --> GW
    PWAM -- "HTTPS · tiles PNG" --> OSM
    PWAM -- "link wa.me / tel:" --> WA
    PWAD -- "HTTPS / WSS" --> GW
    GW --> REST
    GW --> AUTHN
    GW --> RTN
    GW --> STOR
    GW --> EDGE
    REST --> TAB
    REST --> FN
    FN --> TAB
    RTN -- "replicação lógica" --> TAB
    AUTHN --> TAB
    EDGE --> TAB
    AUTHN -- "SMTP" --> SMTP
    REPO -- "deploy" --> STATIC
    REPO -- "HTTPS · a cada 3 dias" --> GW
```

### 3.1 Descrição

- **Smartphone do usuário:** o usuário acessa a URL do Univendas no navegador (Chrome ou Safari) e pode instalar o PWA na tela inicial. O navegador baixa os arquivos estáticos uma vez e o *service worker* os guarda em cache, de modo que as próximas aberturas são rápidas. O PWA contém **todas as camadas do cliente** (apresentação, domínio e dados). Usa o GPS do aparelho, por meio da API de Geolocalização do navegador, somente enquanto o vendedor está com o status ligado e o app aberto: a cada 2 minutos, ou quando ele se move mais de 25 m, o PWA envia a posição ao servidor.
- **Navegador desktop:** roda o mesmo código, sem instalação. Serve para demonstrações e, no incremento 2, para o painel de moderação.
- **Hospedagem estática (Netlify):** serve o resultado do `vite build` (HTML, JS, CSS, manifest e service worker) por HTTPS, através de uma CDN. O HTTPS é obrigatório, porque o navegador só libera geolocalização e service worker em contexto seguro.
- **Supabase Cloud:** concentra todo o backend. O **API Gateway** recebe todas as requisições e valida o token JWT do usuário. O **PostgREST** responde às consultas REST; o **Realtime** lê as mudanças do banco (replicação lógica) e as envia por WebSocket aos clientes inscritos; o **Auth** cuida de cadastro/login e envia e-mails pelo SMTP; o **Storage** guarda as fotos; as **Edge Functions** executam lógica pontual. O **PostgreSQL** guarda os dados, aplica as políticas **RLS**, executa as **funções SQL** (como `registrar_presenca`, que confere o perímetro do campus) e roda o **pg_cron**, que desliga os vendedores que ficaram 30 minutos sem enviar sinal.
- **Sistemas externos:** o OpenStreetMap fornece as imagens do mapa; o WhatsApp/discador é aberto no próprio celular por link `wa.me`/`tel:` (o app não intermedeia a conversa).
- **GitHub:** guarda o código e as migrações do banco e roda o GitHub Actions (lint, testes e build, além de uma consulta agendada a cada 3 dias que impede o Supabase gratuito de pausar o projeto por inatividade). A cada alteração na branch principal, o Netlify publica a nova versão do PWA, e os usuários passam a recebê-la no próximo acesso.

### 3.2 Como a implantação atende aos requisitos

| Requisito | Tipo | Como a implantação atende |
|---|---|---|
| Vendedor ativo aparece para todos em poucos segundos | RNF desempenho / RF | Supabase Realtime envia o evento por WebSocket (sem polling); região São Paulo reduz latência |
| App abre rápido mesmo com internet instável | RNF desempenho | Service worker mantém em cache os arquivos do app; CDN do Netlify entrega os arquivos estáticos |
| Só usuários logados acessam os dados, e os contatos não ficam públicos | RNF segurança | Supabase Auth + JWT validado no gateway + políticas RLS restritas a usuários autenticados |
| Vendedor só aparece no mapa se estiver no campus | RF / RNF confiabilidade | A função `registrar_presenca` confere a localização real no servidor a cada sinal; fora do perímetro, a presença é apagada |
| Vendedor só altera seus próprios dados | RNF segurança | Políticas RLS no PostgreSQL — valem mesmo que o código do navegador seja modificado |
| Localização do vendedor não fica exposta | RNF privacidade | Posição gravada só com status ativo; apagada ao desligar; com ponto escolhido no mapa, só o ponto é gravado; `pg_cron` desliga quem fica sem sinal; o navegador pede permissão ao usuário |
| Rodar em Android, iOS e desktop | RNF portabilidade | Um único código web roda em qualquer navegador moderno e pode ser instalado como PWA |
| Fácil de acessar no campus | RNF usabilidade | Sem loja de apps: acesso por link ou QR code, sem instalar APK |
| Custo zero no MVP | Restrição do projeto | Planos gratuitos do Supabase, Netlify e OpenStreetMap |
| Mapa do campus com pontos dos vendedores | RF | `react-leaflet` + tiles OSM + latitude e longitude guardadas no PostgreSQL |
| Contato pelo chat do app ou direto | RF / escopo | Chat com Supabase Realtime e RLS só para os dois participantes; links `wa.me`/`tel:` abertos no próprio aparelho |
| Vendedor escolhe quais números mostrar | RNF privacidade | Contato oculto bloqueado por RLS: o servidor só o entrega ao dono (RN24) |
| Escalar para outras universidades | RNF escalabilidade | Backend gerenciado escala sem mudar a arquitetura; o perímetro do campus é um dado configurável |

