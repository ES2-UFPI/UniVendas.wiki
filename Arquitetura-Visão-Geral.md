## 1. Visão geral

### 1.1 Padrão arquitetural adotado

O Univendas usa uma **arquitetura em camadas no cliente** (inspirada em *Clean Architecture* + *MVVM*) combinada com um **Backend-as-a-Service (BaaS)** — o Supabase. O cliente é um **PWA** (*Progressive Web App*): uma aplicação React + TypeScript que roda no navegador do usuário, pode ser instalada na tela inicial do celular e é servida como arquivos estáticos.

| Camada | Onde roda | Responsabilidade |
|---|---|---|
| **Apresentação** (View + ViewModel) | PWA (navegador do usuário) | **View:** componentes React (`.tsx`) com as telas. **ViewModel:** hook customizado (`useXxxViewModel`) que guarda o estado da tela e expõe as ações. A View só conversa com o seu ViewModel. |
| **Domínio** | PWA (navegador do usuário) | Entidades (`Vendedor`, `ItemCatalogo`, `Categoria`...), regras de negócio do app e **interfaces** de repositório. TypeScript puro: não depende de React nem do Supabase. |
| **Dados** | PWA (navegador do usuário) | Implementações dos repositórios. É a **única** camada que conhece o Supabase, a API de Geolocalização e bibliotecas externas. |
| **Backend (BaaS)** | Nuvem Supabase | Banco PostgreSQL, autenticação, tempo real, armazenamento de fotos e funções serverless. |

#### Como o padrão foi adaptado

O modelo clássico de 3 camadas prevê um servidor de aplicação próprio (API) entre o cliente e o banco. **Nós não temos uma API própria.** As adaptações foram:

1. **A "camada de lógica do servidor" foi substituída pelo Supabase.** O PostgREST gera a API REST a partir das tabelas, e as regras de negócio que *precisam* ser garantidas no servidor ficam **no próprio banco**:
   - **RLS (Row Level Security):** um vendedor só altera o próprio perfil, catálogo e status; só usuários logados leem os dados do app.
   - **Funções SQL (RPC):** `registrar_presenca` confere se o vendedor está no perímetro do campus e grava a posição; `buscar_itens` faz a busca por texto e categoria. O app chama essas funções em vez de escrever regras críticas no navegador.
   - **Trigger:** cria o registro em `perfis` quando um usuário se cadastra.
   - **pg_cron:** desliga automaticamente os vendedores que ficaram 30 minutos sem enviar sinal (app fechado, tela bloqueada ou sem internet).
2. **Edge Functions** (funções serverless) só são usadas para o que o banco não resolve sozinho — ex.: tratamento de denúncias e notificação da moderação (incremento futuro).
3. **Organização por funcionalidade (feature-first):** cada módulo de negócio tem suas próprias três camadas (apresentação/domínio/dados). Assim, o módulo *Fórum* pode ser adicionado depois sem mexer no módulo *Mapa*. Para não criar estrutura vazia, uma camada só existe quando tem conteúdo: Busca e Contato, por exemplo, reaproveitam as entidades do módulo Vendedores.
4. **O ViewModel do MVVM é um hook do React.** Cada tela usa um hook customizado (`useMapaViewModel`, `useAuthViewModel`...) que concentra estado e ações. Estado compartilhado entre telas (ex.: usuário logado) fica num *store* Zustand.

### 1.2 Divisão em módulos (top-down)

```mermaid
flowchart TB
    subgraph APP["PWA Univendas (React + TypeScript)"]
        direction TB
        subgraph FEAT["Módulos de negócio (features)"]
            AUTH["Autenticação<br/>e Perfis"]
            VEND["Vendedores<br/>e Catálogo"]
            PRES["Presença<br/>em Tempo Real"]
            MAPA["Mapa do<br/>Campus"]
            BUSCA["Busca e<br/>Categorias"]
            CONT["Contato"]
            FORUM["Fórum de Serviços<br/>(incremento 2)"]
            MOD["Confiança e Moderação<br/>(incremento 2)"]
        end
        CORE["Core (compartilhado)<br/>SupabaseService · rotas · tema · erros · localização · PWA"]
    end

    subgraph SB["Supabase (BaaS)"]
        DB[("PostgreSQL<br/>+ RLS + funções")]
        AUTHS["Auth"]
        RT["Realtime"]
        ST["Storage"]
        EF["Edge Functions<br/>(incremento 2)"]
    end

    EXT1["OpenStreetMap<br/>(tiles do mapa)"]
    EXT2["WhatsApp / Telefone<br/>(link wa.me / tel:)"]

    AUTH --> CORE
    VEND --> CORE
    PRES --> CORE
    MAPA --> PRES
    MAPA --> VEND
    BUSCA --> VEND
    VEND --> CONT
    MAPA --> CONT
    FORUM --> CORE
    MOD --> CORE

    CORE -- "HTTPS (REST/JSON)" --> DB
    CORE -- "HTTPS" --> AUTHS
    CORE -- "WSS" --> RT
    CORE -- "HTTPS" --> ST
    CORE -- "HTTPS" --> EF
    MAPA -- "HTTPS" --> EXT1
    CONT -- "link wa.me / tel:" --> EXT2
```

| Módulo | Responsabilidade | Onda / MVP |
|---|---|---|
| **Core** | Cliente Supabase único, navegação, sessão do usuário, layout, tratamento de erros, serviço de localização, configuração do PWA (manifest + service worker). | MVP |
| **Autenticação e Perfis** | Cadastro e login com e-mail e senha; conta única: todo usuário é consumidor e pode criar um perfil de vendedor; moderador no incremento 2. | MVP |
| **Vendedores e Catálogo** | Perfil do vendedor (ambulante, quiosque, prestador) e produtos/serviços com preço, categoria e marcação de esgotado. | MVP (ambulante) · Inc. 2 (quiosque/prestador) |
| **Presença em Tempo Real** | Toggle ativo/inativo; acompanhamento da posição do vendedor enquanto o app está aberto; checagem do perímetro do campus; propagação instantânea para todos os usuários. | MVP |
| **Mapa do Campus** | Mostra no mapa os vendedores ativos (MVP) e os quiosques abertos (incremento 2). | MVP |
| **Busca e Categorias** | Busca textual e filtro por categoria → subcategoria (ex.: Alimentação → Doces → Brownie). | MVP |
| **Contato** | Abre WhatsApp ou telefone do vendedor, só nos contatos que ele deixou visíveis (Instagram no incremento 2). | MVP |
| **Chat** | Conversa entre um consumidor e um vendedor dentro do app, com as mensagens chegando em tempo real e a lista "Conversas". | MVP |
| **Fórum de Serviços** | Posts de prestadores de serviço, organizados por categoria. | Incremento 2 |
| **Confiança e Moderação** | Avaliações, denúncias e painel de moderação manual. | Incremento 2 |

### 1.3 Regras de comunicação entre módulos

1. **Dependência só para baixo:** Apresentação → Domínio ← Dados. A View (componente) nunca chama o Supabase; o ViewModel (hook) nunca importa `@supabase/supabase-js`; o Domínio não importa `react` nem `@supabase/supabase-js`.
2. **Módulos não acessam as telas ou ViewModels uns dos outros.** Quando um módulo precisa de outro, usa a **interface pública do domínio** desse módulo, que é um repositório ou um serviço (ex.: o *Mapa* consome `PresencaRepository`, `VendedorRepository` e `ContatoService`).
3. **Navegação entre módulos** só via rotas declaradas em um único arquivo do Core (`core/routes.ts`, com React Router), passando apenas IDs (ex.: `/vendedor/:id`).
4. **Todo acesso ao backend passa pelo `SupabaseService` do Core** (Singleton), que guarda a sessão JWT do usuário.
5. **Formato:** REST/JSON via HTTPS para leitura/escrita; WebSocket seguro (WSS) para eventos em tempo real.
6. **Segurança no servidor, não no cliente:** toda regra de permissão é repetida nas políticas RLS — o código do navegador pode ser alterado, o banco não.

### 1.4 Bibliotecas e serviços de terceiros

| Biblioteca / serviço | Uso no Univendas | Módulo |
|---|---|---|
| `react` + `react-dom` | Biblioteca de interface: componentes (Views) e hooks (ViewModels) | Todos |
| `typescript` | Tipagem estática; interfaces de repositório e entidades do domínio | Todos |
| `vite` | Ferramenta de build e servidor de desenvolvimento | Core |
| `vite-plugin-pwa` | Gera o `manifest.json` e o *service worker* (app instalável e com cache dos arquivos) | Core |
| `@supabase/supabase-js` | Cliente oficial: Auth, consultas REST, Realtime e Storage | Core |
| `leaflet` + `react-leaflet` | Mapa interativo com tiles do OpenStreetMap | Mapa |
| API de Geolocalização do navegador (`navigator.geolocation`) | Acompanha a posição do ambulante com `watchPosition` enquanto ele está ativo e com o app aberto (exige HTTPS e permissão do usuário) | Core / Presença |
| Links `wa.me`, `tel:` e Instagram | Abertura do canal de contato (via `window.open` / âncora `<a href>`) | Contato |
| `react-router-dom` | Rotas e navegação entre telas | Core |
| `zustand` | Estado compartilhado entre telas (sessão do usuário, filtros) | Core |
| `tailwindcss` | Estilização das telas com classes utilitárias, mobile-first | Todos |
| `<input type="file" accept="image/*">` + Supabase Storage | Seleção (galeria/câmera) e upload das fotos de produtos | Vendedores |
| `vitest` + `@testing-library/react` | Testes das regras de domínio, dos ViewModels e dos repositórios (com repositório falso em memória) | Todos |
| `eslint` + `prettier` | Padronização e checagem estática do código, executadas no pipeline | Todos |
| Supabase CLI | Migrações do banco (tabelas, RLS, funções) versionadas no Git e geração dos tipos | Core |
| **OpenStreetMap** (sistema externo) | Servidor de tiles do mapa | Mapa |
| **WhatsApp** (sistema externo) | Canal de negociação, acessado por link `wa.me` | Contato |
| **Provedor SMTP** (sistema externo, ex.: Brevo ou Resend) | E-mail de recuperação de senha, enviado pelo Supabase Auth. O servidor padrão do Supabase só envia para a equipe do projeto, por isso é necessário um provedor próprio | Autenticação |

