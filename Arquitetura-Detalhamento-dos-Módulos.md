## 2. Detalhamento dos módulos

### 2.0 Estrutura de pastas do projeto

```
src/
├── core/                 # supabaseService.ts (Singleton), routes.ts, layout, erros, localizacaoService.ts, sessaoStore.ts (Zustand)
├── features/
│   ├── auth/
│   │   ├── presentation/  # LoginPage.tsx, CadastroPage.tsx, useAuthViewModel.ts
│   │   ├── domain/        # Usuario.ts, AuthRepository.ts (interface)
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
supabase/
└── migrations/            # tabelas, RLS, funções e triggers versionados no Git (Supabase CLI)
public/                    # ícones e arquivos estáticos do PWA
vite.config.ts             # inclui a configuração do vite-plugin-pwa (manifest + service worker)
```

> **Camadas só quando há conteúdo:** cada módulo tem as pastas `presentation`, `domain` e `data`, mas uma camada só é criada quando tem algo dentro. Busca e Contato, por exemplo, não têm entidades próprias e reaproveitam as do módulo Vendedores.

> **Convenção de tipos:** `type Unsubscribe = () => void` é a função devolvida por quem permite "assinar" eventos (Observer) e que cancela a assinatura quando chamada.

### 2.1 Modelo de dados (compartilhado pelos módulos)

As tabelas do MVP são `perfis`, `vendedores`, `contatos`, `categorias`, `itens_catalogo`, `presenca`, `conversas` e `mensagens`. As demais são do incremento 2. As regras citadas (RN) estão em [Regras de Negócio](Regras-de-Negócio).

```mermaid
erDiagram
    PERFIS ||--o| VENDEDORES : "pode ter"
    VENDEDORES ||--o{ ITENS_CATALOGO : oferece
    VENDEDORES ||--|{ CONTATOS : possui
    VENDEDORES ||--o| PRESENCA : "está ativo (ambulante)"
    PERFIS ||--o{ CONVERSAS : "abre (consumidor)"
    VENDEDORES ||--o{ CONVERSAS : recebe
    CONVERSAS ||--o{ MENSAGENS : contém
    PERFIS ||--o{ MENSAGENS : escreve
    CATEGORIAS ||--o{ ITENS_CATALOGO : classifica
    CATEGORIAS |o--o{ CATEGORIAS : "subcategoria de"
    VENDEDORES ||--o{ HORARIOS_FUNCIONAMENTO : "quiosque tem"
    VENDEDORES ||--o{ POSTS_FORUM : "prestador publica"
    CATEGORIAS ||--o{ POSTS_FORUM : classifica
    PERFIS ||--o{ AVALIACOES : escreve
    VENDEDORES ||--o{ AVALIACOES : recebe
    PERFIS ||--o{ DENUNCIAS : registra
    VENDEDORES ||--o{ DENUNCIAS : recebe

    PERFIS {
        uuid id PK, FK "= auth.users.id"
        text nome
        bool eh_moderador "padrão false"
        timestamptz criado_em
    }
    VENDEDORES {
        uuid id PK
        uuid perfil_id FK, UK "um por conta"
        text tipo "ambulante (MVP), quiosque, prestador"
        text nome_exibicao
        text descricao
        text foto_url
        float latitude "só quiosque (inc. 2)"
        float longitude "só quiosque (inc. 2)"
        timestamptz criado_em
    }
    ITENS_CATALOGO {
        uuid id PK
        uuid vendedor_id FK
        int categoria_id FK "categoria folha"
        text nome
        text descricao
        numeric preco "maior ou igual a 0"
        text foto_url
        bool disponivel "false = esgotado"
        timestamptz criado_em
    }
    CATEGORIAS {
        int id PK
        text nome
        int categoria_pai_id FK "nulo na raiz"
    }
    CONTATOS {
        uuid id PK
        uuid vendedor_id FK
        text canal "whatsapp, telefone, instagram"
        text valor "55 + DDD + número"
        bool visivel "padrão true; oculto só o dono lê (RN24)"
    }
    CONVERSAS {
        uuid id PK
        uuid consumidor_id FK "perfil que abriu"
        uuid vendedor_id FK
        timestamptz criada_em
    }
    MENSAGENS {
        uuid id PK
        uuid conversa_id FK
        uuid autor_id FK
        text texto "até 1000 caracteres"
        timestamptz enviada_em
    }
    PRESENCA {
        uuid vendedor_id PK, FK
        float latitude "posição exibida no mapa"
        float longitude "posição exibida no mapa"
        bool ponto_escolhido "true = ponto fixo escolhido no mapa"
        text referencia "até 80 caracteres"
        timestamptz ativado_em "now() no servidor"
        timestamptz ultimo_sinal_em "now() a cada sinal do app"
    }
    HORARIOS_FUNCIONAMENTO {
        uuid id PK
        uuid vendedor_id FK
        int dia_semana "0 a 6"
        time abre
        time fecha
    }
    POSTS_FORUM {
        uuid id PK
        uuid vendedor_id FK
        int categoria_id FK
        text titulo
        text conteudo
        timestamptz criado_em
    }
    AVALIACOES {
        uuid id PK
        uuid autor_id FK
        uuid vendedor_id FK
        int nota "1 a 5"
        text comentario
        timestamptz criado_em
    }
    DENUNCIAS {
        uuid id PK
        uuid autor_id FK
        uuid vendedor_id FK
        text motivo
        text status "aberta, procedente, improcedente"
        timestamptz criado_em
    }
```

Decisões do modelo:

- **Papéis derivados (RN02, RN03):** não há coluna "papel". Todo usuário é consumidor; é vendedor quem tem um registro em `vendedores`; moderador é a marcação `eh_moderador`. Assim, a informação fica num lugar só e não pode ficar inconsistente.
- **Presença como registro temporário (RN16, RN17):** um vendedor está ativo enquanto existe uma linha em `presenca` com `ultimo_sinal_em` nos últimos 30 minutos. Desligar é apagar a linha, o que também apaga a posição.
- **Posição em latitude e longitude:** colunas numéricas comuns, sem PostGIS. O MVP só precisa desenhar pontos e verificar se um ponto está no campus, o que não exige uma extensão geográfica.
- **Restrições que o diagrama não mostra** e que estão nas migrações: `unique (vendedor_id, canal)` em `CONTATOS`, `unique (autor_id, vendedor_id)` em `AVALIACOES`, `check (preco >= 0)`, `check (nota between 1 and 5)` e `on delete cascade` a partir de `PERFIS` (RN05).

---

### 2.2 Módulo Core

**Funcionalidades:** inicializar e expor um único cliente Supabase; manter a sessão (store Zustand); rotas, incluindo a rota protegida que exige login; layout base; tratamento padronizado de erros; serviço de localização; configuração do PWA (manifest e service worker).

**Padrão de projeto: Singleton.** O `SupabaseService` garante que exista **uma única instância** do cliente Supabase no app inteiro. Isso evita várias conexões WebSocket abertas ao mesmo tempo e garante que todos os repositórios usem a mesma sessão (JWT) do usuário. Em TypeScript, o padrão é implementado com construtor privado e um método estático `getInstance()`.

```ts
// core/supabaseService.ts
export class SupabaseService {
  private static instancia: SupabaseService | null = null;
  private readonly _client: SupabaseClient<Database>;

  private constructor(url: string, anonKey: string) {
    this._client = createClient<Database>(url, anonKey);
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

  get client(): SupabaseClient<Database> { return this._client; }
}
```

```mermaid
classDiagram
    class SupabaseService {
        <<Singleton>>
        -instancia: SupabaseService$
        -_client: SupabaseClient
        -SupabaseService(url: string, anonKey: string)
        +getInstance()$ SupabaseService
        +client() SupabaseClient
    }
    class LocalizacaoService {
        +pedirPermissao() Promise~boolean~
        +posicaoAtual() Promise~LatLng~
        +observarPosicao(callback) Unsubscribe
        +estaNoCampus(p: LatLng) boolean
    }
    class Falha {
        +mensagem: string
        +codigo: string
    }
    SupabaseService ..> SupabaseClient : encapsula
    LocalizacaoService ..> GeolocationAPI : usa navigator.geolocation
```

> `observarPosicao` usa `navigator.geolocation.watchPosition`, que só funciona com o app aberto. `estaNoCampus` compara o ponto com o polígono do campus Ministro Petrônio Portella, com tolerância de cerca de 100 m. A mesma verificação é repetida no servidor (seção 2.5).

---

### 2.3 Módulo Autenticação e Perfis

**Funcionalidades:** cadastro com e-mail e senha; login e logout; sessão mantida ao reabrir o app; recuperação de senha; **conta única**: todo usuário entra como consumidor e pode criar um perfil de vendedor sem criar outra conta.

**Regras de negócio:** qualquer e-mail válido pode se cadastrar e, no MVP, não há confirmação por e-mail (RN01). Só usuários logados acessam os dados do app, o que é garantido pelas políticas RLS (RN04). O registro em `perfis` é criado por um trigger no banco no momento do cadastro, para que nenhum usuário fique sem perfil.

```mermaid
flowchart TD
    A([Usuário abre o app]) --> B[Preenche nome, e-mail e senha]
    B --> C{E-mail válido e senha<br/>com 6 ou mais caracteres?}
    C -- Não --> D[Mostra o erro no campo] --> B
    C -- Sim --> E[App chama Supabase Auth signUp]
    E --> F{E-mail já cadastrado?}
    F -- Sim --> G[Mostra: este e-mail já tem conta] --> B
    F -- Não --> H[Trigger cria o registro em PERFIS]
    H --> I([Entra no app como consumidor])
    I --> J{Quer vender?}
    J -- Sim --> K[Fluxo Criar perfil de vendedor<br/>módulo Vendedores] --> L([Perfil de vendedor criado])
    J -- Não --> M([Continua só comprando])
```

```mermaid
classDiagram
    class Usuario {
        +id: string
        +nome: string
        +email: string
        +ehModerador: boolean
        +vendedorId: string | null
        +ehVendedor() boolean
    }
    class AuthRepository {
        <<interface>>
        +cadastrar(nome: string, email: string, senha: string) Promise~Usuario~
        +entrar(email: string, senha: string) Promise~Usuario~
        +sair() Promise~void~
        +recuperarSenha(email: string) Promise~void~
        +aoMudarUsuario(callback) Unsubscribe
    }
    class SupabaseAuthRepository
    class ValidadorCredenciais {
        +emailValido(email: string) boolean
        +senhaValida(senha: string) boolean
    }
    class useAuthViewModel {
        <<hook ViewModel>>
        +carregando: boolean
        +erro: string
        +cadastrar() Promise~void~
        +entrar() Promise~void~
        +sair() Promise~void~
    }
    AuthRepository <|.. SupabaseAuthRepository
    useAuthViewModel --> AuthRepository
    useAuthViewModel --> ValidadorCredenciais
    SupabaseAuthRepository ..> SupabaseService
```

> `ehVendedor()` devolve `true` quando `vendedorId` não é nulo, isto é, quando existe um registro em `vendedores` para esse usuário.

---

### 2.4 Módulo Vendedores e Catálogo

**Funcionalidades:** criar o perfil de vendedor (no MVP, só ambulante) com nome de exibição, descrição, foto e ao menos um contato; editar o perfil e os contatos; cadastrar, editar e remover itens com preço, foto e categoria; marcar item como disponível ou esgotado.

**Padrão de projeto: Simple Factory.** Os três tipos de vendedor ficam na mesma tabela `vendedores`, diferenciados pela coluna `tipo`. A `VendedorFactory` recebe o registro vindo do banco e decide qual subclasse instanciar, com um `switch` sobre `tipo`. Nenhuma outra parte do app precisa saber como montar cada tipo: se surgir um "food truck", basta criar a subclasse e um novo `case`.

> Este padrão é o **Simple Factory** (ou Static Factory), e não o Factory Method do catálogo GoF. No Factory Method, uma classe criadora abstrata declara o método de criação e cada subclasse criadora decide o objeto; aqui, a escolha é feita por uma condição dentro de um único método estático, que é a forma adequada quando só existe um critério de escolha.

**Padrão de projeto: Repository.** `VendedorRepository` é uma `interface` TypeScript no domínio; `SupabaseVendedorRepository` é a implementação. Nos testes, usamos um repositório falso em memória.

```mermaid
classDiagram
    class Vendedor {
        <<abstract>>
        +id: string
        +perfilId: string
        +nomeExibicao: string
        +descricao: string
        +fotoUrl: string
        +apareceNoMapa(agora: Date)* boolean
        +posicaoNoMapa()* LatLng
    }
    class VendedorAmbulante {
        +presenca: Presenca | null
        +apareceNoMapa(agora: Date) boolean
        +posicaoNoMapa() LatLng
    }
    class Quiosque {
        +posicaoFixa: LatLng
        +horarios: Array~HorarioFuncionamento~
        +estaAberto(agora: Date) boolean
        +apareceNoMapa(agora: Date) boolean
        +posicaoNoMapa() LatLng
    }
    class PrestadorServico {
        +apareceNoMapa(agora: Date) boolean
        +posicaoNoMapa() LatLng
    }
    class VendedorFactory {
        <<Simple Factory>>
        +criar(dados: VendedorRow)$ Vendedor
    }
    class ItemCatalogo {
        +id: string
        +nome: string
        +preco: number
        +categoria: Categoria
        +disponivel: boolean
    }
    class Contato {
        +canal: CanalTipo
        +valor: string
    }
    class VendedorRepository {
        <<interface>>
        +buscarPorId(id: string) Promise~Vendedor~
        +buscarDoUsuario() Promise~Vendedor | null~
        +criar(v: Vendedor, contatos: Array~Contato~, foto?: File) Promise~void~
        +salvarItem(item: ItemCatalogo) Promise~void~
        +removerItem(itemId: string) Promise~void~
    }
    class SupabaseVendedorRepository
    class useCadastroVendedorViewModel {
        <<hook ViewModel>>
        +erros: Record~string, string~
        +salvar() Promise~void~
    }

    Vendedor <|-- VendedorAmbulante
    Vendedor <|-- Quiosque
    Vendedor <|-- PrestadorServico
    Vendedor "1" *-- "*" ItemCatalogo
    Vendedor "1" *-- "1..*" Contato
    VendedorFactory ..> Vendedor : cria
    VendedorRepository <|.. SupabaseVendedorRepository
    SupabaseVendedorRepository ..> VendedorFactory : usa
    SupabaseVendedorRepository ..> SupabaseService
    useCadastroVendedorViewModel --> VendedorRepository
```

Regras por tipo, implementadas em `apareceNoMapa()`:

| Tipo | Aparece no mapa quando… |
|---|---|
| Ambulante (MVP) | tem um registro de presença e o último sinal foi há menos de 30 minutos (RN15, RN16) |
| Quiosque (incremento 2) | está dentro do horário de funcionamento |
| Prestador (incremento 2) | nunca; aparece na busca, no perfil e no Fórum de Serviços |

Itens esgotados continuam aparecendo no perfil e na busca, riscados (RN09).

---

### 2.5 Módulo Presença em Tempo Real

**Funcionalidades:** botão "Estou no campus" (ligado ou desligado); acompanhamento da localização real do vendedor enquanto o app está aberto; escolha opcional de um ponto fixo no mapa; campo de referência ("em frente ao RU"); desligamento automático quando o vendedor sai do campus ou fica sem sinal; propagação em tempo real.

**Regras no servidor.** As regras de presença ficam numa função SQL, `registrar_presenca(lat_real, lng_real, lat_ponto, lng_ponto, referencia)`, chamada com `supabase.rpc(...)`. Ela identifica o vendedor pela sessão (`auth.uid()`), verifica se a localização real está no perímetro do campus, grava a posição exibida (o ponto escolhido, se houver, ou a localização real) e atualiza `ultimo_sinal_em` com `now()`. A função devolve um texto com o resultado: `ok` quando grava a presença; `fora_do_campus` quando a localização real está fora do campus (nesse caso ela também apaga a presença); e `ponto_fora_do_campus` quando o ponto escolhido no mapa está fora do campus (nada é gravado). O `SupabasePresencaRepository` traduz esses textos para o enum `ResultadoRegistro` (`ok` vira `ATIVO`), para que o resto do app não dependa dos nomes usados no banco. Se quem chama não for vendedor, ou se as coordenadas forem inválidas, a função gera um erro em vez de devolver um resultado. Um job do `pg_cron` roda a cada 5 minutos e apaga as presenças sem sinal há mais de 30 minutos. O app nunca escreve diretamente na tabela `presenca`.

**Por que existe o limite sem sinal.** Um PWA não consegue ler o GPS com o app fechado ou com a tela bloqueada. Sem o limite, um vendedor que fechasse o app continuaria no mapa indefinidamente. Ao reabrir o app dentro do campus, ele volta a enviar sinal e reaparece sozinho.

**Padrão de projeto: Observer.** O Supabase Realtime emite um evento sempre que a tabela `presenca` muda. O `PresencaRepository` expõe esses eventos por meio de `observarAtivos(callback)` (o **sujeito**), que devolve uma função `Unsubscribe`. O hook `useMapaViewModel` se inscreve nele (o **observador**) dentro de um `useEffect` e, ao receber um evento, atualiza seu estado com `setState`, o que faz o React redesenhar o mapa. Ninguém precisa ficar perguntando ao servidor se algo mudou.

```ts
// presenca/data/SupabasePresencaRepository.ts  (sujeito)
observarAtivos(callback: (lista: Presenca[]) => void): Unsubscribe {
  const canal = this.client
    .channel('presenca-ativos')
    .on('postgres_changes', { event: '*', schema: 'public', table: 'presenca' },
        () => this.listarAtivos().then(callback))
    .subscribe();
  return () => { this.client.removeChannel(canal); };
}

// mapa/presentation/useMapaViewModel.ts  (observador)
useEffect(() => {
  presencaRepo.listarAtivos().then(setPresencas);              // carga inicial
  const cancelar = presencaRepo.observarAtivos(setPresencas);  // setState → re-render
  return cancelar; // cancela a inscrição quando a tela é desmontada
}, []);
```

```mermaid
classDiagram
    class Presenca {
        +vendedorId: string
        +posicao: LatLng
        +pontoEscolhido: boolean
        +referencia: string
        +ultimoSinalEm: Date
        +estaAtiva(agora: Date) boolean
    }
    class ResultadoRegistro {
        <<enumeration>>
        ATIVO
        FORA_DO_CAMPUS
        PONTO_FORA_DO_CAMPUS
    }
    class PresencaRepository {
        <<interface>>
        +registrar(real: LatLng, ponto: LatLng | null, ref: string) Promise~ResultadoRegistro~
        +desativar() Promise~void~
        +listarAtivos() Promise~Array~Presenca~~
        +observarAtivos(callback) Unsubscribe
    }
    class SupabasePresencaRepository {
        -canal: RealtimeChannel
    }
    class usePainelVendedorViewModel {
        <<hook ViewModel>>
        +ativo: boolean
        +erro: string
        +ligar() Promise~void~
        +desligar() Promise~void~
        +escolherPonto(p: LatLng) void
    }
    class useMapaViewModel {
        <<hook ViewModel, Observer>>
        +presencas: Array~Presenca~
    }
    PresencaRepository <|.. SupabasePresencaRepository
    PresencaRepository ..> ResultadoRegistro
    usePainelVendedorViewModel --> PresencaRepository
    usePainelVendedorViewModel --> LocalizacaoService
    useMapaViewModel --> PresencaRepository : assina via observarAtivos
```

> `estaAtiva(agora)` devolve `true` se o último sinal foi há menos de 30 minutos. O mapa também aplica esse filtro, para não depender só do intervalo do `pg_cron`.

Diagrama de sequência do fluxo principal do MVP: **Maria fica ativa e aparece no mapa do João.** (Maria e João são personagens de exemplo.)

```mermaid
sequenceDiagram
    actor Maria as Maria (ambulante)
    participant UI as PainelVendedorPage (View)
    participant VM as usePainelVendedorViewModel
    participant GPS as LocalizacaoService
    participant REPO as PresencaRepository
    participant SB as Supabase (função registrar_presenca)
    participant RT as Supabase Realtime
    participant MVM as useMapaViewModel (app do João)
    actor Joao as João (consumidor)

    Maria->>UI: liga "Estou no campus"
    UI->>VM: ligar()
    VM->>GPS: pedirPermissao()
    alt permissão negada
        GPS-->>VM: false
        VM-->>UI: erro "ative a localização para ficar visível"
    else permissão concedida
        GPS-->>VM: true
        VM->>GPS: observarPosicao(callback)
        GPS-->>VM: LatLng real
        VM->>REPO: registrar(real, ponto, referencia)
        REPO->>SB: rpc registrar_presenca(...)
        alt fora do perímetro do campus
            SB-->>REPO: fora_do_campus (presença apagada)
            REPO-->>VM: FORA_DO_CAMPUS
            VM-->>UI: toggle desligado + "você está fora do campus"
        else ponto escolhido fora do campus
            SB-->>REPO: ponto_fora_do_campus (nada é gravado)
            REPO-->>VM: PONTO_FORA_DO_CAMPUS
            VM-->>UI: "escolha um ponto dentro do campus"
        else dentro do perímetro
            Note over SB: grava a posição e ultimo_sinal_em = now()
            SB-->>REPO: ok
            REPO-->>VM: ATIVO (traduz ok)
            VM-->>UI: setState → toggle verde
            SB-)RT: evento postgres_changes em presenca
            RT-)MVM: aviso via WebSocket
            MVM->>MVM: listarAtivos() → setPresencas(...)
            MVM-->>Joao: marcador da Maria aparece no mapa
        end
    end
    loop a cada 2 min ou 25 m, enquanto o app está aberto
        GPS-->>VM: nova LatLng real
        VM->>REPO: registrar(real, ponto, referencia)
        Note over VM,SB: se sair do campus, o servidor apaga a presença e o toggle desliga
    end
```

---

### 2.6 Módulo Mapa do Campus

**Funcionalidades:** mapa centralizado no campus Ministro Petrônio Portella; marcadores com ícone por tipo de vendedor; toque no marcador abre um resumo (nome, referência e botões de contato); centralizar na posição do usuário. O mapa é renderizado com `react-leaflet` (`MapContainer`, `TileLayer`, `Marker`) sobre tiles do OpenStreetMap.

**Padrão de projeto: Strategy (marcadores).** Cada tipo de vendedor que aparece no mapa tem uma `EstrategiaMarcador`, que define ícone, cor e texto do balão. O `useMapaViewModel` não precisa de `if/else` por tipo: só pede à estratégia correspondente. Prestadores não aparecem no mapa, por isso não têm estratégia.

```mermaid
classDiagram
    class MapaPage {
        <<componente React>>
        +render() JSX
    }
    class useMapaViewModel {
        <<hook ViewModel>>
        +presencas: Array~Presenca~
        +estrategiaPara(tipo: TipoVendedor) EstrategiaMarcador
        +contatar(c: Contato) void
    }
    class EstrategiaMarcador {
        <<interface>>
        +icone() DivIcon
        +cor() string
        +textoBalao(v: Vendedor) string
    }
    class MarcadorAmbulante
    class MarcadorQuiosque {
        <<incremento 2>>
    }
    MapaPage --> useMapaViewModel : usa
    useMapaViewModel --> EstrategiaMarcador
    EstrategiaMarcador <|.. MarcadorAmbulante
    EstrategiaMarcador <|.. MarcadorQuiosque
    useMapaViewModel --> PresencaRepository
    useMapaViewModel --> VendedorRepository
    useMapaViewModel --> ContatoService
```

---

### 2.7 Módulo Busca e Categorias

**Funcionalidades:** busca textual por nome de produto ou de vendedor, sem diferenciar maiúsculas e acentos; navegação hierárquica de categorias (tabela `categorias` com auto-relacionamento `categoria_pai_id`); resultados em lista com itens disponíveis primeiro e esgotados riscados depois (RN09); filtro opcional "só quem está no campus agora"; atalho "ver no mapa".

A busca usa uma função SQL, `buscar_itens(texto, categoria_id, so_no_campus)`, que inclui as categorias filhas da categoria escolhida e ignora acentos (extensão `unaccent`). Isso evita montar consultas complexas no app.

```mermaid
classDiagram
    class BuscaRepository {
        <<interface>>
        +buscar(filtro: FiltroBusca) Promise~Array~ResultadoBusca~~
        +listarCategorias() Promise~Array~Categoria~~
    }
    class SupabaseBuscaRepository
    class FiltroBusca {
        +texto: string
        +categoriaId: number | null
        +soNoCampus: boolean
    }
    class ResultadoBusca {
        +item: ItemCatalogo
        +vendedor: Vendedor
        +noCampusAgora: boolean
    }
    class Categoria {
        +id: number
        +nome: string
        +pai: Categoria | null
    }
    class useBuscaViewModel {
        <<hook ViewModel>>
        +resultados: Array~ResultadoBusca~
        +filtrar(f: FiltroBusca) Promise~void~
        +contatar(c: Contato) void
    }
    BuscaRepository <|.. SupabaseBuscaRepository
    BuscaRepository ..> FiltroBusca
    BuscaRepository ..> ResultadoBusca
    useBuscaViewModel --> BuscaRepository
    useBuscaViewModel --> ContatoService
    SupabaseBuscaRepository ..> SupabaseService
```

```mermaid
sequenceDiagram
    actor Joao as João
    participant UI as BuscaPage (View)
    participant VM as useBuscaViewModel
    participant REPO as BuscaRepository
    participant SB as Supabase (função buscar_itens)
    participant CT as ContatoService

    Joao->>UI: Alimentação → Doces → Brownie
    UI->>VM: filtrar(categoriaId, soNoCampus = false)
    VM->>REPO: buscar(filtro)
    REPO->>SB: rpc buscar_itens(texto, categoria_id, so_no_campus)
    SB-->>REPO: JSON (disponíveis primeiro, esgotados depois)
    REPO-->>VM: Array de ResultadoBusca
    VM-->>UI: setState → re-render
    UI-->>Joao: lista de brownies, com quem está no campus agora
    Joao->>UI: toca em "Chamar no WhatsApp"
    UI->>VM: contatar(contato)
    VM->>CT: abrir(contato, nomeDoItem)
    CT-->>Joao: abre wa.me/55869... com mensagem pronta
```

---

### 2.8 Módulo Contato

**Funcionalidades:** abrir o canal escolhido pelo vendedor, entre os contatos que ele deixou visíveis (RN24), já com mensagem pronta ("Oi! Vi seu anúncio no UniVendas…", RN20). O `ContatoService` abre o link gerado com `window.open` (WhatsApp) ou `window.location.href` (`tel:`). No MVP, os canais são WhatsApp e telefone; Instagram entra no incremento 2.

**Padrão de projeto: Strategy.** Cada canal sabe montar o próprio link. Adicionar Telegram, por exemplo, é só criar uma nova classe e registrá-la no `ContatoService`.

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
        +gerarLink(valor: string, mensagem: string) string
    }
    class TelefoneContato {
        +gerarLink(valor: string, mensagem: string) string
    }
    class InstagramContato {
        <<incremento 2>>
        +gerarLink(valor: string, mensagem: string) string
    }
    class ContatoService {
        -estrategias: Map~CanalTipo, CanalContato~
        +abrir(c: Contato, nomeDoItem?: string) void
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

### 2.8.1 Módulo Chat

**Funcionalidades:** o consumidor abre uma conversa com o vendedor pelo balão do marcador ou pelo perfil; os dois trocam mensagens de texto que chegam na hora; a tela "Conversas" lista as conversas do usuário, com a última mensagem. Regras RN22 e RN23 em [Regras de Negócio](Regras-de-Negócio).

**Dados:** `conversas` (`id`, `consumidor_id`, `vendedor_id`, `criada_em`, com `unique (consumidor_id, vendedor_id)`) e `mensagens` (`id`, `conversa_id`, `autor_id`, `texto` com até 1000 caracteres, `enviada_em`). A RLS só deixa ler e escrever quem participa da conversa.

**Padrões de projeto:** Repository (`ChatRepository`, com o `SupabaseChatRepository`), Observer (a tela da conversa se inscreve em `observarMensagens`, como o mapa faz com a presença) e MVVM (`useConversaViewModel`, `useConversasViewModel`).

```mermaid
classDiagram
    class Conversa {
        +id: string
        +consumidorId: string
        +vendedorId: string
        +ultimaMensagem?: Mensagem
    }
    class Mensagem {
        +id: string
        +conversaId: string
        +autorId: string
        +texto: string
        +enviadaEm: Date
    }
    class ChatRepository {
        <<interface>>
        +abrirConversa(vendedorId: string) Conversa
        +listarConversas() Conversa[]
        +listarMensagens(conversaId: string) Mensagem[]
        +enviar(conversaId: string, texto: string) void
        +observarMensagens(conversaId: string, aoReceber) cancelar
    }
    class SupabaseChatRepository
    ChatRepository <|.. SupabaseChatRepository
    ChatRepository ..> Conversa
    ChatRepository ..> Mensagem
    Conversa --> Mensagem
```

---

### 2.9 Módulos do Incremento 2 (visão resumida)

- **Quiosque:** perfil com ponto fixo e horários de funcionamento; aparece no mapa só quando está aberto.
- **Fórum de Serviços:** posts de prestadores (tabela `posts_forum`) por categoria, como Tecnologia, Acadêmico, Design, Beleza e Serviços Gerais. Reutiliza `Categoria`, `Vendedor` e `ContatoService`. Prestadores nunca aparecem no mapa.
- **Confiança e Moderação:** avaliações (nota de 1 a 5), denúncias e painel de moderação manual, usado no navegador desktop. Uma Edge Function avisa os moderadores quando um vendedor acumula denúncias e pode ocultá-lo até a análise. Como o cadastro é aberto a qualquer e-mail, este módulo é a segunda camada de proteção contra perfis falsos; a primeira é a exigência de estar no campus para aparecer no mapa.

### 2.10 Resumo dos padrões de projeto

| Padrão | Tipo | Onde | Por quê |
|---|---|---|---|
| **Singleton** | Criacional (GoF) | `SupabaseService` (Core) | Um único cliente, sessão e conexão WebSocket no app |
| **Observer** | Comportamental (GoF) | `PresencaRepository` → `useMapaViewModel` → `MapaPage`; `ChatRepository` → `useConversaViewModel` | Atualização do mapa em tempo real, sem polling |
| **Strategy** | Comportamental (GoF) | `CanalContato` (Contato) e `EstrategiaMarcador` (Mapa) | Variações por canal e por tipo sem `if/else` espalhado |
| **Simple Factory** | Criacional (não GoF) | `VendedorFactory` (Vendedores) | Criar a subclasse certa a partir da coluna `tipo` |
| **Repository** | Arquitetural | Todos os módulos | Isolar o domínio do Supabase e facilitar testes |
| **MVVM** | Arquitetural | Camada de apresentação | Separar a tela (componente React) do estado e da lógica de tela (hook `useXxxViewModel`) |
