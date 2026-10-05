## 2. Detalhamento dos módulos

### 2.0 Estrutura de pastas do projeto

```
src/
├── core/                 # supabaseService.ts (Singleton), routes.ts, tema, erros, localizacaoService.ts
├── features/
│   ├── auth/
│   │   ├── presentation/  # LoginPage.tsx, CadastroPage.tsx, useAuthViewModel.ts
│   │   ├── domain/        # Usuario.ts, Papel.ts, AuthRepository.ts (interface)
│   │   └── data/          # SupabaseAuthRepository.ts
│   ├── vendedores/        # mesma divisão presentation/domain/data
│   ├── presenca/
│   ├── mapa/
│   ├── busca/
│   ├── contato/
│   ├── forum/             # incremento 2
│   └── moderacao/         # incremento 2
├── types/
│   └── database.types.ts  # tipos gerados pelo Supabase (supabase gen types typescript)
├── App.tsx
└── main.tsx
public/                    # ícones e arquivos estáticos do PWA
vite.config.ts             # inclui a configuração do vite-plugin-pwa (manifest + service worker)
```

> **Convenção de tipos:** `type Unsubscribe = () => void` — função devolvida por quem permite "assinar" eventos (Observer) e que cancela a assinatura quando chamada.

### 2.1 Modelo de dados (compartilhado pelos módulos)

```mermaid
erDiagram
    PERFIS ||--o| VENDEDORES : "pode ter"
    VENDEDORES ||--o{ ITENS_CATALOGO : oferece
    VENDEDORES ||--o{ CONTATOS : possui
    VENDEDORES ||--o| PRESENCA : "ambulante tem status"
    VENDEDORES ||--o{ HORARIOS_FUNCIONAMENTO : "quiosque tem"
    VENDEDORES ||--o{ POSTS_FORUM : "prestador publica"
    CATEGORIAS ||--o{ ITENS_CATALOGO : classifica
    CATEGORIAS ||--o{ POSTS_FORUM : classifica
    CATEGORIAS ||--o{ CATEGORIAS : "subcategoria de"
    PERFIS ||--o{ AVALIACOES : escreve
    VENDEDORES ||--o{ AVALIACOES : recebe
    PERFIS ||--o{ DENUNCIAS : registra

    PERFIS {
        uuid id PK "= auth.users.id"
        text nome
        text email "deve terminar em @ufpi.edu.br"
        text papel "comprador | vendedor | moderador"
        timestamptz criado_em
    }
    VENDEDORES {
        uuid id PK
        uuid perfil_id FK
        text tipo "ambulante | quiosque | prestador"
        text nome_exibicao
        text descricao
        text foto_url
        text endereco "só quiosque"
        geography posicao_fixa "só quiosque"
        bool atende_presencialmente "só prestador"
        geography ponto_atendimento "só prestador"
    }
    ITENS_CATALOGO {
        uuid id PK
        uuid vendedor_id FK
        int categoria_id FK
        text nome
        numeric preco
        text foto_url
        bool disponivel
    }
    CATEGORIAS {
        int id PK
        text nome
        int categoria_pai_id FK
    }
    CONTATOS {
        uuid id PK
        uuid vendedor_id FK
        text canal "whatsapp | telefone | instagram"
        text valor
    }
    PRESENCA {
        uuid vendedor_id PK "só ambulante"
        bool ativo
        geography posicao
        text referencia "ex.: em frente ao CCN"
        timestamptz atualizado_em
        timestamptz expira_em
    }
    HORARIOS_FUNCIONAMENTO {
        uuid id PK
        uuid vendedor_id FK "só quiosque"
        int dia_semana
        time abre
        time fecha
    }
    POSTS_FORUM {
        uuid id PK
        uuid vendedor_id FK "só prestador"
        int categoria_id FK
        text titulo
        text conteudo
        timestamptz criado_em
    }
    AVALIACOES {
        uuid id PK
        uuid autor_id FK
        uuid vendedor_id FK
        int nota
        text comentario
    }
    DENUNCIAS {
        uuid id PK
        uuid autor_id FK
        uuid vendedor_id FK
        text motivo
        text status
    }
```

---

### 2.2 Módulo Core

**Funcionalidades:** inicializar e expor um único cliente Supabase; manter a sessão; rotas; tema; tratamento padronizado de erros; serviço de localização; configuração do PWA (manifest e service worker).

**Padrão de projeto — Singleton:** o `SupabaseService` garante que exista **uma única instância** do cliente Supabase no app inteiro. Isso evita várias conexões WebSocket abertas ao mesmo tempo e garante que todos os repositórios usem a mesma sessão (JWT) do usuário. Em TypeScript, o padrão é implementado com construtor privado e um método estático `getInstance()`; como módulos ES são avaliados uma única vez pelo navegador, a instância também fica protegida de duplicação por importações repetidas.

```ts
// core/supabaseService.ts (trecho ilustrativo)
export class SupabaseService {
  private static instancia: SupabaseService | null = null;
  private readonly _client: SupabaseClient;

  private constructor(url: string, anonKey: string) {
    this._client = createClient(url, anonKey);
  }

  static getInstance(): SupabaseService {
    if (!SupabaseService.instancia) {
      SupabaseService.instancia = new SupabaseService(
        import.meta.env.VITE_SUPABASE_URL,
        import.meta.env.VITE_SUPABASE_ANON_KEY,
      );
    }
    return SupabaseService.instancia;
  }

  get client(): SupabaseClient { return this._client; }
}
```

```mermaid
classDiagram
    class SupabaseService {
        <<Singleton>>
        -instancia: SupabaseService$
        -_client: SupabaseClient
        -SupabaseService()
        +getInstance()$ SupabaseService
        +client() SupabaseClient
        +usuarioAtualId() string
    }
    class LocalizacaoService {
        +posicaoAtual() Promise~LatLng~
        +estaNoCampus(p: LatLng) boolean
        +pedirPermissao() Promise~boolean~
    }
    class Falha {
        +mensagem: string
        +codigo: string
    }
    SupabaseService ..> SupabaseClient : encapsula
    LocalizacaoService ..> GeolocationAPI : usa navigator.geolocation
```

---

### 2.3 Módulo Autenticação e Perfis

**Funcionalidades:** cadastro com e-mail institucional; confirmação por e-mail; login/logout; recuperação de senha; **conta única com múltiplos papéis** — todo usuário entra como *comprador* e pode ativar um perfil de *vendedor* sem criar outra conta.

**Regra de negócio crítica:** só e-mails `@ufpi.edu.br` são aceitos. A validação é feita **em dois lugares**: no app (feedback imediato ao usuário) e no servidor (Auth Hook/trigger no Supabase), para que ninguém consiga burlar alterando o código do navegador.

```mermaid
flowchart TD
    A([Usuário abre o app]) --> B[Preenche nome, e-mail e senha]
    B --> C{E-mail termina em<br/>@ufpi.edu.br?}
    C -- Não --> D[Mostra erro:<br/>use seu e-mail institucional] --> B
    C -- Sim --> E[App chama Supabase Auth signUp]
    E --> F{Auth Hook no servidor<br/>confirma o domínio?}
    F -- Não --> D
    F -- Sim --> G[Supabase envia e-mail de confirmação]
    G --> H[Usuário clica no link]
    H --> I[Trigger cria registro em PERFIS<br/>com papel = comprador]
    I --> J([Entra no app como comprador])
    J --> K{Quer vender?}
    K -- Sim --> L[Fluxo Tornar-se vendedor<br/>módulo Vendedores] --> M([Papel = vendedor])
    K -- Não --> N([Continua só comprando])
```

```mermaid
classDiagram
    class Usuario {
        +id: string
        +nome: string
        +email: string
        +papel: Papel
        +ehVendedor() boolean
    }
    class Papel {
        <<enumeration>>
        COMPRADOR
        VENDEDOR
        MODERADOR
    }
    class AuthRepository {
        <<interface>>
        +cadastrar(nome: string, email: string, senha: string) Promise~void~
        +entrar(email: string, senha: string) Promise~Usuario~
        +sair() Promise~void~
        +aoMudarUsuario(callback) Unsubscribe
    }
    class SupabaseAuthRepository
    class ValidadorEmailInstitucional {
        +dominiosPermitidos: Array~string~
        +ehValido(email: string) boolean
    }
    class useAuthViewModel {
        <<hook ViewModel>>
        +carregando: boolean
        +erro: string
        +cadastrar() Promise~void~
        +entrar() Promise~void~
    }
    Usuario --> Papel
    AuthRepository <|.. SupabaseAuthRepository
    useAuthViewModel --> AuthRepository
    useAuthViewModel --> ValidadorEmailInstitucional
    SupabaseAuthRepository ..> SupabaseService
```

> `dominiosPermitidos` é uma lista (e não um valor fixo) para permitir a expansão para outras universidades sem alterar o código.

---

### 2.4 Módulo Vendedores e Catálogo

**Funcionalidades:** "tornar-se vendedor" escolhendo o tipo (ambulante, quiosque, prestador); editar perfil, foto e formas de contato; CRUD de produtos/serviços com preço, foto e categoria; marcar item como esgotado.

**Padrão de projeto — Factory Method:** os três tipos de vendedor ficam na mesma tabela `vendedores`, diferenciados pela coluna `tipo`. A `VendedorFactory` recebe o registro vindo do banco e decide qual subclasse instanciar (um `switch` sobre `tipo`). Nenhuma outra parte do app precisa saber como montar cada tipo — se no futuro surgir um "food truck", basta criar a subclasse e um novo `case` na fábrica.

**Padrão de projeto — Repository:** `VendedorRepository` é uma `interface` TypeScript no domínio; `SupabaseVendedorRepository` é a implementação. Nos testes, usamos um repositório falso em memória.

```mermaid
classDiagram
    class Vendedor {
        <<abstract>>
        +id: string
        +perfilId: string
        +nomeExibicao: string
        +descricao: string
        +fotoUrl: string
        +contatos: Array~Contato~
        +itens: Array~ItemCatalogo~
        +apareceNoMapa()* boolean
        +posicaoNoMapa()* LatLng
    }
    class VendedorAmbulante {
        +presenca: Presenca
        +apareceNoMapa() boolean
        +posicaoNoMapa() LatLng
    }
    class Quiosque {
        +posicaoFixa: LatLng
        +horarios: Array~HorarioFuncionamento~
        +estaAberto(agora: Date) boolean
        +apareceNoMapa() boolean
        +posicaoNoMapa() LatLng
    }
    class PrestadorServico {
        +atendePresencialmente: boolean
        +pontoAtendimento: LatLng
        +apareceNoMapa() boolean
        +posicaoNoMapa() LatLng
    }
    class VendedorFactory {
        <<Factory>>
        +criar(dados: VendedorRow)$ Vendedor
    }
    class ItemCatalogo {
        +id: string
        +nome: string
        +preco: number
        +categoria: Categoria
        +disponivel: boolean
    }
    class VendedorRepository {
        <<interface>>
        +buscarPorId(id: string) Promise~Vendedor~
        +salvar(v: Vendedor) Promise~void~
        +salvarItem(item: ItemCatalogo) Promise~void~
        +removerItem(itemId: string) Promise~void~
    }
    class SupabaseVendedorRepository
    class useCadastroVendedorViewModel {
        <<hook ViewModel>>
        +tipoEscolhido: TipoVendedor
        +salvar() Promise~void~
    }

    Vendedor <|-- VendedorAmbulante
    Vendedor <|-- Quiosque
    Vendedor <|-- PrestadorServico
    Vendedor "1" o-- "*" ItemCatalogo
    VendedorFactory ..> Vendedor : cria
    VendedorRepository <|.. SupabaseVendedorRepository
    SupabaseVendedorRepository ..> VendedorFactory : usa
    SupabaseVendedorRepository ..> SupabaseService
    useCadastroVendedorViewModel --> VendedorRepository
```

Regras por tipo (implementadas em `apareceNoMapa()`):

| Tipo | Aparece no mapa quando… |
|---|---|
| Ambulante | o toggle está **ativo** e o status não expirou |
| Quiosque | está dentro do **horário de funcionamento** |
| Prestador | `atendePresencialmente = true` **e** está ativo; senão aparece só no Fórum |

> Isso resolve a pendência "prestador aparece no mapa, no fórum ou nos dois": **os dois formatos coexistem**, dependendo de o serviço ter localização física relevante.

---

### 2.5 Módulo Presença em Tempo Real

**Funcionalidades:** botão "Estou no campus" (ativo/inativo); captura da posição pelo GPS no momento da ativação (ou escolha manual de um ponto no mapa); campo de referência ("em frente ao RU"); expiração automática; propagação em tempo real.

**Padrão de projeto — Observer:** o Supabase Realtime emite um evento sempre que a tabela `presenca` muda. O `PresencaRepository` expõe esses eventos por meio de `observarAtivos(callback)` (o **sujeito**), que devolve uma função `Unsubscribe`; o hook `useMapaViewModel` se inscreve nele (**observador**) dentro de um `useEffect` e, ao receber um evento, atualiza seu estado com `setState`, o que faz o React redesenhar a tela do mapa (segundo nível de Observer, já embutido no React). Ninguém precisa ficar "perguntando" ao servidor se algo mudou.

```ts
// presenca/data/SupabasePresencaRepository.ts  (sujeito)
observarAtivos(callback: (lista: Presenca[]) => void): Unsubscribe {
  const canal = this.client
    .channel('presenca-ativos')
    .on('postgres_changes', { event: '*', schema: 'public', table: 'presenca' },
        () => this.listarAtivos().then(callback))
    .subscribe();
  return () => this.client.removeChannel(canal);
}

// mapa/presentation/useMapaViewModel.ts  (observador)
useEffect(() => {
  const cancelar = presencaRepo.observarAtivos(setPresencas); // setState → re-render
  return cancelar; // cancela a inscrição quando a tela é desmontada
}, []);
```

**Privacidade:** a posição só é gravada quando o vendedor fica ativo e é **apagada** ao desativar ou expirar.

```mermaid
classDiagram
    class Presenca {
        +vendedorId: string
        +ativo: boolean
        +posicao: LatLng
        +referencia: string
        +expiraEm: Date
        +estaValida(agora: Date) boolean
    }
    class PresencaRepository {
        <<interface>>
        +ativar(vendedorId: string, pos: LatLng, ref: string) Promise~void~
        +desativar(vendedorId: string) Promise~void~
        +observarAtivos(callback) Unsubscribe
    }
    class SupabasePresencaRepository {
        -canal: RealtimeChannel
        +observarAtivos(callback) Unsubscribe
    }
    class usePainelVendedorViewModel {
        <<hook ViewModel>>
        +ativo: boolean
        +alternarStatus() Promise~void~
    }
    class useMapaViewModel {
        <<Observer>>
        +marcadores: Array~Vendedor~
        +iniciar()
    }
    class useState {
        <<React>>
        +setState()
    }
    PresencaRepository <|.. SupabasePresencaRepository
    usePainelVendedorViewModel --> PresencaRepository
    usePainelVendedorViewModel --> LocalizacaoService
    useMapaViewModel --> PresencaRepository : assina via observarAtivos
    useMapaViewModel ..> useState : atualiza estado
    usePainelVendedorViewModel ..> useState : atualiza estado
```

Diagrama de sequência do fluxo principal do MVP — **Maria fica ativa e aparece no mapa do João:**

```mermaid
sequenceDiagram
    actor Maria as Maria (ambulante)
    participant UI as PainelVendedorPage (View)
    participant VM as usePainelVendedorViewModel
    participant GPS as LocalizacaoService (navigator.geolocation)
    participant REPO as PresencaRepository
    participant SB as Supabase (REST + RLS)
    participant RT as Supabase Realtime
    participant MVM as useMapaViewModel (app do João)
    actor Joao as João (estudante)

    Maria->>UI: liga o toggle "Estou no campus"
    UI->>VM: alternarStatus()
    VM->>GPS: posicaoAtual()
    GPS-->>VM: LatLng
    VM->>GPS: estaNoCampus(LatLng)
    GPS-->>VM: true
    VM->>REPO: ativar(id, posicao, referencia)
    REPO->>SB: UPDATE presenca SET ativo = true, expira_em = agora + 4h
    Note over SB: RLS: só o dono do perfil pode alterar a própria presença
    SB-->>REPO: 200 OK
    REPO-->>VM: sucesso
    VM-->>UI: setState → re-render (toggle verde)
    SB-)RT: evento postgres_changes (UPDATE em presenca)
    RT-)MVM: payload via WebSocket
    MVM->>MVM: setPresencas(...) → atualiza marcadores
    MVM-->>Joao: marcador da Maria aparece no mapa
```

---

### 2.6 Módulo Mapa do Campus

**Funcionalidades:** mapa centralizado no campus Ministro Petrônio Portella; marcadores com ícone por tipo de vendedor; toque no marcador abre um resumo (nome, itens, botão de contato); centralizar na posição do usuário; filtro rápido por categoria. O mapa é renderizado com `react-leaflet` (`MapContainer`, `TileLayer`, `Marker`) sobre tiles do OpenStreetMap.

**Padrão de projeto — Strategy (ícones/marcadores):** cada tipo de vendedor tem uma `EstrategiaMarcador` que define ícone, cor e texto do balão. O `useMapaViewModel` não precisa de `if/else` por tipo — só pede à estratégia correspondente.

```mermaid
classDiagram
    class MapaPage {
        <<componente React>>
        +render() JSX
    }
    class useMapaViewModel {
        <<hook ViewModel>>
        +marcadores: Array~Vendedor~
        +filtroAtual: Categoria
        +filtrar(c: Categoria)
    }
    class EstrategiaMarcador {
        <<interface>>
        +icone() DivIcon
        +cor() string
        +textoBalao(v: Vendedor) string
    }
    class MarcadorAmbulante
    class MarcadorQuiosque
    class MarcadorPrestador
    MapaPage --> useMapaViewModel : usa
    useMapaViewModel --> EstrategiaMarcador
    EstrategiaMarcador <|.. MarcadorAmbulante
    EstrategiaMarcador <|.. MarcadorQuiosque
    EstrategiaMarcador <|.. MarcadorPrestador
    useMapaViewModel --> PresencaRepository
    useMapaViewModel --> VendedorRepository
```

---

### 2.7 Módulo Busca e Categorias

**Funcionalidades:** busca textual por nome de produto ou vendedor; navegação hierárquica de categorias (tabela `categorias` com auto-relacionamento `categoria_pai_id`); opção "mostrar só quem está ativo agora"; resultados em lista com atalho "ver no mapa".

```mermaid
sequenceDiagram
    actor Joao as João
    participant UI as BuscaPage (View)
    participant VM as useBuscaViewModel
    participant REPO as BuscaRepository
    participant SB as Supabase (PostgREST)
    participant CT as ContatoService

    Joao->>UI: Alimentação → Doces → Brownie
    UI->>VM: filtrar(categoriaId, somenteAtivos = true)
    VM->>REPO: buscar(filtro)
    REPO->>SB: GET itens_catalogo?categoria_id=in.(...)&select=*,vendedores(*,presenca(*))
    SB-->>REPO: JSON
    REPO-->>VM: Array de ItemCatalogo
    VM-->>UI: setState → re-render
    UI-->>Joao: lista de brownies disponíveis agora
    Joao->>UI: toca em "Chamar no WhatsApp"
    UI->>CT: abrir(contato)
    CT-->>Joao: abre wa.me/55869... com mensagem pronta
```

---

### 2.8 Módulo Contato

**Funcionalidades:** abrir o canal escolhido pelo vendedor já com mensagem pronta ("Oi! Vi seu anúncio no Univendas…"). O `ContatoService` abre o link gerado com `window.open` (WhatsApp/Instagram) ou `window.location.href` (`tel:`).

**Padrão de projeto — Strategy:** cada canal sabe montar o próprio link. Adicionar Telegram, por exemplo, é só criar uma nova classe e registrá-la no `ContatoService`.

```mermaid
classDiagram
    class Contato {
        +canal: CanalTipo
        +valor: string
    }
    class CanalContato {
        <<interface>>
        +rotulo() string
        +gerarLink(valor: string, mensagem: string) string
    }
    class WhatsAppContato {
        +gerarLink() string
    }
    class TelefoneContato {
        +gerarLink() string
    }
    class InstagramContato {
        +gerarLink() string
    }
    class ContatoService {
        -estrategias: Map~CanalTipo, CanalContato~
        +abrir(c: Contato) void
    }
    CanalContato <|.. WhatsAppContato
    CanalContato <|.. TelefoneContato
    CanalContato <|.. InstagramContato
    ContatoService --> CanalContato
    ContatoService ..> Contato
    note for WhatsAppContato "https://wa.me/numero?text=..."
    note for TelefoneContato "tel:numero"
    note for InstagramContato "https://instagram.com/usuario"
```

---

### 2.9 Módulos do Incremento 2 (visão resumida)

- **Fórum de Serviços:** posts de prestadores (tabela `posts_forum`) por categoria — Tecnologia, Acadêmico, Design, Beleza, Serviços Gerais. Reutiliza `Categoria`, `Vendedor` e `ContatoService`.
- **Confiança e Moderação:** avaliações (nota 1–5), denúncias e painel de moderação manual (usado no navegador desktop). Uma Edge Function avisa os moderadores quando um vendedor acumula denúncias e pode ocultá-lo automaticamente até a análise.

### 2.10 Resumo dos padrões de projeto

| Padrão | Tipo | Onde | Por quê |
|---|---|---|---|
| **Singleton** | Criacional | `SupabaseService` (Core) | Um único cliente/sessão/conexão WebSocket no app |
| **Factory Method** | Criacional | `VendedorFactory` (Vendedores) | Criar a subclasse certa a partir da coluna `tipo` |
| **Observer** | Comportamental | `PresencaRepository` → `useMapaViewModel` → `MapaPage` | Atualização do mapa em tempo real sem polling |
| **Strategy** | Comportamental | `CanalContato` (Contato) e `EstrategiaMarcador` (Mapa) | Variações por canal/tipo sem `if/else` espalhado |
| **Repository** | Arquitetural | Todos os módulos | Isolar o domínio do Supabase e facilitar testes |
| **MVVM** | Arquitetural | Camada de apresentação | Separar tela (componente React) do estado/lógica de tela (hook `useXxxViewModel`) |

