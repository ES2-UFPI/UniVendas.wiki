# Tutoriais

Material básico para a equipe começar a desenvolver com as tecnologias do UniVendas: instalar as ferramentas, criar um app React, guardar dados no navegador e no servidor, usar um mapa com a localização do usuário e publicar o resultado. Os exemplos são pequenos e genéricos (um cardápio e uma lista de produtos), de propósito: o foco é aprender a usar cada ferramenta, não construir o app final. Todo o código abaixo foi executado e funciona; basta copiar.

## Vídeo-aulas

Os três vídeos estão numa pasta do Google Drive: **[abrir a pasta de vídeos](https://drive.google.com/drive/folders/197tYvc4PsmeOd6x1SyHlYD0s_R_AQzDM?usp=sharing)**.

- **Vídeo 1: ambiente, React, Zustand e Vitest** (Maria Eduarda Farias Gomes). Cobre as seções 1 a 4.
- **Vídeo 2: Supabase, banco de dados, login e tempo real** (Antonio Inácio da Silva Neto). Cobre a seção 6.
- **Vídeo 3: PWA, mapas com geolocalização e publicação** (João Marcelo Barros Cardoso Ventura). Cobre as seções 5, 7 e 9.

Índice: [1. Ambiente](#1-preparação-do-ambiente-de-trabalho) · [2. React](#2-react-e-typescript) · [3. Zustand](#3-zustand-estado-global-e-persistência-local) · [4. Vitest](#4-vitest-testes-automáticos) · [5. PWA](#5-pwa-app-instalável) · [6. Supabase](#6-supabase-backend-no-servidor) · [7. Mapas](#7-mapas-e-geolocalização) · [8. Rotas](#8-juntando-tudo-rotas) · [9. Publicação](#9-publicação-github-actions-e-netlify)

---

## 1. Preparação do ambiente de trabalho

### 1.1 Instalar as ferramentas

- **Git**, para controle de versão.
- **Node.js LTS** (22 ou mais novo), que traz o `npm`. O Vite exige no mínimo Node 20.19 ou 22.12.
- **Visual Studio Code**, o editor.
- **Chrome ou Edge**, cujas ferramentas de desenvolvedor (`F12`) usaremos bastante.

No Windows, pelo PowerShell:

```powershell
winget install Git.Git
winget install OpenJS.NodeJS.LTS
winget install Microsoft.VisualStudioCode
```

No macOS: `brew install git node`. No Linux, use o gerenciador da distribuição ou o [nvm](https://github.com/nvm-sh/nvm). Depois de instalar, feche e abra o terminal e confira:

```powershell
git --version
node -v
npm -v
```

Se o `npm` acusar que "a execução de scripts foi desabilitada neste sistema", libere os scripts só para o seu usuário e confira de novo:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Configure o Git com o mesmo nome e e-mail da sua conta do GitHub, e clone o repositório:

```powershell
git config --global user.name "Seu Nome"
git config --global user.email "voce@exemplo.com"
git clone https://github.com/ES2-UFPI/UniVendas.git
```

### 1.2 Contas

Crie contas, entrando com o GitHub, no **Supabase** (<https://supabase.com>) e no **Netlify** (<https://www.netlify.com>). Os planos gratuitos bastam.

### 1.3 Criar o projeto de exemplo

Numa pasta qualquer, fora do repositório do projeto:

```powershell
npm create vite@latest tutorial-app -- --template react-ts
cd tutorial-app
npm install
npm install react-router-dom zustand @supabase/supabase-js leaflet react-leaflet
npm install -D vitest jsdom vite-plugin-pwa @types/leaflet
npm run dev
```

Se o assistente do Vite fizer perguntas, aceite as opções padrão: no **linter**, deixe o **Oxlint** e, se perguntar se quer instalar e iniciar agora, responda **No**. O terminal mostra um endereço (normalmente `http://localhost:5173`); abra no navegador e depois pare com `Ctrl+C`. O **Vite** é o servidor de desenvolvimento e gerador do build; `react-router-dom` cuida das telas, `zustand` do estado, `@supabase/supabase-js` do backend, `leaflet`/`react-leaflet` dos mapas (o `react-leaflet` 5 exige React 19, o do template atual), `vitest`/`jsdom` dos testes e `vite-plugin-pwa` do PWA.

Apague os arquivos de exemplo do template que não usaremos: `src/App.css` e a pasta `src/assets`. Se algum não existir, ignore.

---

## 2. React e TypeScript

O **React** monta a interface com **componentes**: funções que recebem dados (**props**) e devolvem a tela em **JSX**, um HTML dentro do código. O que muda com o tempo fica em **estado** (`useState`); efeitos colaterais, como mudar o título da aba ou buscar dados, ficam em `useEffect`. O **TypeScript** acrescenta tipos ao JavaScript e o editor aponta erros antes de rodar.

Exemplo funcional: um cardápio com busca. Crie `src/Cardapio.tsx` com um componente `ItemProduto` (usa props), o estado da busca e um efeito:

```tsx
import { useEffect, useState } from 'react'

const PRODUTOS = [
  { id: 1, nome: 'Brownie', preco: 5 },
  { id: 2, nome: 'Coxinha', preco: 6 },
  { id: 3, nome: 'Suco de laranja', preco: 4 },
]

// Componente com props: recebe os dados de fora e só desenha.
function ItemProduto({ nome, preco }: { nome: string; preco: number }) {
  return (
    <li>
      {nome}: R$ {preco.toFixed(2)}
    </li>
  )
}

export default function Cardapio() {
  const [busca, setBusca] = useState('')
  const lista = PRODUTOS.filter((p) => p.nome.toLowerCase().includes(busca.toLowerCase()))

  // Efeito colateral: atualiza o título da aba sempre que a quantidade muda.
  useEffect(() => {
    document.title = `Cardápio (${lista.length})`
  }, [lista.length])

  return (
    <section>
      <h1>Cardápio</h1>
      <input value={busca} onChange={(e) => setBusca(e.target.value)} placeholder="Buscar…" />
      <ul>
        {lista.map((p) => (
          <ItemProduto key={p.id} nome={p.nome} preco={p.preco} />
        ))}
      </ul>
    </section>
  )
}
```

E troque o conteúdo de `src/App.tsx` para usá-lo:

```tsx
import Cardapio from './Cardapio'

export default function App() {
  return (
    <main style={{ padding: 16 }}>
      <Cardapio />
    </main>
  )
}
```

Rode `npm run dev`, digite "co" na busca e veja a lista filtrar e o título da aba mudar.

---

## 3. Zustand: estado global e persistência local

Com `useState`, o estado vive dentro de um componente e some ao recarregar a página. O **Zustand** guarda o estado fora dos componentes, para várias telas usarem o mesmo dado, e o *middleware* `persist` grava esse estado no **`localStorage`** do navegador. É a **persistência local** do projeto. Crie `src/store/useBuscaStore.ts`:

**`src/store/useBuscaStore.ts`**

```ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface BuscaState {
  busca: string
  setBusca: (busca: string) => void
}

// Estado global + persistência local: o texto da busca sobrevive ao F5.
// O Zustand grava o estado no localStorage, na chave "tutorial-busca".
export const useBuscaStore = create<BuscaState>()(
  persist(
    (set) => ({
      busca: '',
      setBusca: (busca) => set({ busca }),
    }),
    { name: 'tutorial-busca' },
  ),
)
```

Agora, em `Cardapio.tsx`, troque o `useState` pela store. Estas são as linhas que mudam (o resto do arquivo fica igual):

```tsx
import { useBuscaStore } from './store/useBuscaStore'   // novo import (e `useState` sai do import do React)

// dentro do componente, no lugar de `const [busca, setBusca] = useState('')`:
const { busca, setBusca } = useBuscaStore()
```

Digite uma busca e aperte `F5`: o texto continua lá. Abra `F12` → **Application** → **Local Storage** e veja a chave `tutorial-busca`. O `localStorage` guarda só texto, tem uns 5 MB e é separado por site; serve para preferências e rascunhos pequenos.

---

## 4. Vitest: testes automáticos

O **Vitest** roda testes integrado ao Vite. Primeiro, configure-o no `vite.config.ts`, com duas mudanças pequenas no arquivo que já existe. Troque a origem do `defineConfig`:

```ts
import { defineConfig } from 'vitest/config'
```

E acrescente a propriedade `test` ao lado de `plugins`. O `jsdom` simula o navegador, incluindo o `localStorage`:

```ts
test: { environment: 'jsdom' },
```

Depois crie `src/store/useBuscaStore.test.ts`:

**`src/store/useBuscaStore.test.ts`**

```ts
import { beforeEach, describe, expect, it } from 'vitest'
import { useBuscaStore } from './useBuscaStore'

describe('useBuscaStore', () => {
  beforeEach(() => {
    localStorage.clear()
    useBuscaStore.setState({ busca: '' })
  })

  it('guarda o texto da busca', () => {
    useBuscaStore.getState().setBusca('brownie')
    expect(useBuscaStore.getState().busca).toBe('brownie')
  })

  it('persiste no localStorage', () => {
    useBuscaStore.getState().setBusca('brownie')
    expect(localStorage.getItem('tutorial-busca')).toContain('brownie')
  })
})
```

No `package.json`, dentro de `"scripts"`, acrescente `"test": "vitest run"` e rode:

```powershell
npm test
```

Devem passar os 2 testes. Um teste tem sempre três partes: preparar o cenário (`beforeEach`), executar a ação e verificar o resultado (`expect`). Para rodar enquanto você edita, use `npx vitest`.

---

## 5. PWA: app instalável

Um **PWA** é um site que o navegador deixa instalar na tela inicial e que abre mesmo com internet ruim. Ele precisa de um **manifesto** (nome, cores, ícones) e de um **service worker** (script que guarda os arquivos em cache). O `vite-plugin-pwa` gera os dois. Este é o `vite.config.ts` completo, já com o Vitest:

**`vite.config.ts`**

```ts
import react from '@vitejs/plugin-react'
import { VitePWA } from 'vite-plugin-pwa'
import { defineConfig } from 'vitest/config'

export default defineConfig({
  plugins: [
    react(),
    VitePWA({
      registerType: 'autoUpdate',
      manifest: {
        name: 'Tutorial UniVendas',
        short_name: 'Tutorial',
        theme_color: '#0f766e',
        background_color: '#ffffff',
        display: 'standalone',
        icons: [
          { src: 'pwa-192x192.png', sizes: '192x192', type: 'image/png' },
          { src: 'pwa-512x512.png', sizes: '512x512', type: 'image/png' },
        ],
      },
    }),
  ],
  test: { environment: 'jsdom' },
})
```

O manifesto pede dois ícones PNG quadrados em `public/`, `pwa-192x192.png` e `pwa-512x512.png`. Serve qualquer logotipo. Para ter dois quadrados de teste, rode no PowerShell, **dentro da pasta do projeto** (a pasta `public` precisa existir):

```powershell
Add-Type -AssemblyName System.Drawing
foreach ($s in 192,512) { $b = New-Object System.Drawing.Bitmap $s,$s; $g = [System.Drawing.Graphics]::FromImage($b); $g.Clear([System.Drawing.Color]::FromArgb(15,118,110)); $b.Save((Join-Path $PWD "public\pwa-$($s)x$($s).png"), [System.Drawing.Imaging.ImageFormat]::Png); $g.Dispose(); $b.Dispose() }
dir public
```

Se aparecer "A generic error occurred in GDI+", a pasta `public` não existe ou o terminal está fora da pasta do projeto. Outra opção é gerar os ícones a partir do `public/favicon.svg` do template, com `npx @vite-pwa/assets-generator --preset minimal-2023 public/favicon.svg`. O *service worker* **não roda no `npm run dev`**; para testar, gere a versão final:

```powershell
npm run build
npm run preview
```

Abra o endereço mostrado (normalmente `http://localhost:4173`) e confira em `F12` → **Application**: em **Manifest**, os dados e ícones sem erro; em **Service Workers**, o worker ativo. Marque **Offline** e recarregue: o app continua abrindo. O Chrome também mostra na barra de endereço o ícone de **instalar**.

---

## 6. Supabase: backend no servidor

O **Supabase** é um *Backend-as-a-Service*: entrega pronto um banco PostgreSQL, uma API REST gerada das tabelas, autenticação, armazenamento e tempo real. Não há API própria para manter; o app fala direto com o Supabase pela biblioteca `@supabase/supabase-js`, e a segurança fica **dentro do banco**, nas regras de **RLS** (*Row Level Security*).

### 6.1 Criar o projeto e pegar as chaves

1. Em <https://supabase.com/dashboard>, se for a sua primeira vez, clique em **New organization** e crie uma organização pessoal (tipo **Personal**, plano **Free**). Todo projeto fica dentro de uma organização.
2. Clique em **New project**, escolha o nome `tutorial-app`, gere e guarde a senha do banco e deixe o plano Free. Na seção **Security**, pode manter as opções padrão. Espere uns 2 minutos até o painel ficar pronto.
3. No topo do painel, clique em **Connect** (ou vá em **Project Settings → API Keys**) e copie a **Project URL** e a **chave pública**, que o painel chama de *publishable* (em versões antigas, *anon*). **Nunca use a chave `service_role` ou *secret* no app:** ela ignora todas as regras de segurança.
4. Na raiz do projeto, crie o arquivo `.env.local`. O template do Vite já ignora arquivos `*.local` no Git, então ele não vai para o GitHub:

```text
VITE_SUPABASE_URL=https://SEU-PROJETO.supabase.co
VITE_SUPABASE_ANON_KEY=cole-aqui-a-chave-publica
```

O prefixo `VITE_` é obrigatório para a variável ficar visível ao app. O nome `VITE_SUPABASE_ANON_KEY` é o que o nosso código lê, mesmo que o painel chame a chave de *publishable*. Reinicie o `npm run dev` depois de criar o arquivo.

### 6.2 Criar a tabela e as regras de segurança

No painel, abra **SQL Editor → New query**, cole o script abaixo e clique em **Run**:

**`supabase-schema.sql`**

```sql
-- Tabela de exemplo
create table public.produtos (
  id bigint generated always as identity primary key,
  nome text not null,
  preco numeric(10, 2) not null check (preco >= 0),
  user_id uuid not null default auth.uid() references auth.users (id) on delete cascade,
  criado_em timestamptz not null default now()
);

-- Segurança: sem política, ninguém acessa a tabela
alter table public.produtos enable row level security;

create policy "logado le" on public.produtos
  for select to authenticated
  using (true);

create policy "dono insere" on public.produtos
  for insert to authenticated
  with check (user_id = (select auth.uid()));

-- Tempo real: avisa os clientes quando a tabela muda
alter publication supabase_realtime add table public.produtos;
```

O `user_id` é preenchido pelo próprio banco com o usuário logado (`auth.uid()`). Com o **RLS** ligado, **sem política ninguém acessa a tabela**; por isso liberamos a leitura para quem está logado e a inserção só para o dono do registro. A última linha liga o **tempo real**. Confira em **Table Editor** que `produtos` apareceu.

Para desenvolver, desligue a confirmação por e-mail em **Authentication → Sign In / Providers**, na seção **User Signups**, no botão **Confirm email** (clique em **Save changes**). O envio gratuito de e-mails tem limite baixo por hora, e sem isso o cadastro devolve o erro `email rate limit exceeded`.

### 6.3 Conectar o app

`src/supabase.ts` cria o cliente uma única vez:

**`src/supabase.ts`**

```ts
import { createClient } from '@supabase/supabase-js'

// Módulos ES são executados uma vez só: este arquivo já funciona como um "singleton".
export const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_ANON_KEY,
)
```

### 6.4 Cadastro e login (Auth)

O Supabase Auth cuida de cadastro, login, senhas e sessão (o token fica guardado no navegador e é enviado em todas as requisições). `src/Conta.tsx`:

**`src/Conta.tsx`**

```tsx
import { useState } from 'react'
import { supabase } from './supabase'

export default function Conta() {
  const [email, setEmail] = useState('')
  const [senha, setSenha] = useState('')
  const [msg, setMsg] = useState('')

  async function executar(acao: 'cadastrar' | 'entrar' | 'sair') {
    const credenciais = { email, password: senha }
    const { error } =
      acao === 'cadastrar'
        ? await supabase.auth.signUp(credenciais)
        : acao === 'entrar'
          ? await supabase.auth.signInWithPassword(credenciais)
          : await supabase.auth.signOut()
    setMsg(error ? error.message : 'Ok!')
  }

  return (
    <section>
      <h1>Conta</h1>
      <input type="email" placeholder="E-mail" value={email} onChange={(e) => setEmail(e.target.value)} />{' '}
      <input type="password" placeholder="Senha (mín. 6)" value={senha} onChange={(e) => setSenha(e.target.value)} />{' '}
      <button onClick={() => void executar('cadastrar')}>Cadastrar</button>{' '}
      <button onClick={() => void executar('entrar')}>Entrar</button>{' '}
      <button onClick={() => void executar('sair')}>Sair</button>
      {msg && <p>{msg}</p>}
    </section>
  )
}
```

### 6.5 Gravar, ler e receber em tempo real

`src/Produtos.tsx` mostra as três operações: **gravar** (`insert`), **ler** (`select`) e **ouvir mudanças** (`channel(...).on('postgres_changes')`):

**`src/Produtos.tsx`**

```tsx
import { useEffect, useState, type FormEvent } from 'react'
import { supabase } from './supabase'

interface Produto {
  id: number
  nome: string
  preco: number
}

export default function Produtos() {
  const [lista, setLista] = useState<Produto[]>([])
  const [nome, setNome] = useState('')
  const [preco, setPreco] = useState('')

  useEffect(() => {
    // LER: um GET na API REST que o Supabase gera a partir da tabela
    const carregar = () =>
      supabase
        .from('produtos')
        .select('id, nome, preco')
        .order('id')
        .then(({ data }) => setLista((data ?? []) as Produto[]))

    void carregar()

    // TEMPO REAL: o banco avisa (WebSocket) quando a tabela muda
    const canal = supabase
      .channel('produtos-ao-vivo')
      .on('postgres_changes', { event: '*', schema: 'public', table: 'produtos' }, () => void carregar())
      .subscribe()

    return () => {
      void supabase.removeChannel(canal)
    }
  }, [])

  // GRAVAR: um POST; o user_id é preenchido pelo próprio banco
  async function adicionar(e: FormEvent) {
    e.preventDefault()
    const { error } = await supabase.from('produtos').insert({ nome, preco: Number(preco) })
    if (error) alert(error.message)
    else {
      setNome('')
      setPreco('')
    }
  }

  return (
    <section>
      <h1>Produtos (no servidor)</h1>
      <form onSubmit={adicionar}>
        <input value={nome} onChange={(e) => setNome(e.target.value)} placeholder="Nome" required />{' '}
        <input value={preco} onChange={(e) => setPreco(e.target.value)} placeholder="Preço" type="number" step="0.01" required />{' '}
        <button type="submit">Adicionar</button>
      </form>
      <ul>
        {lista.map((p) => (
          <li key={p.id}>
            {p.nome}: R$ {Number(p.preco).toFixed(2)}
          </li>
        ))}
      </ul>
    </section>
  )
}
```

Cada `from('produtos')...` vira uma requisição HTTPS à API REST do projeto, com o token do usuário. Para testar, monte antes as rotas da seção 8 (pode deixar de fora o mapa enquanto ele não existir) e:

1. Em `/conta`, cadastre-se e entre.
2. Em `/produtos`, adicione um produto. No painel, **Table Editor → produtos** mostra a linha: isso é a **persistência no servidor**. Recarregue a página e o dado continua lá.
3. Abra `/produtos` em **duas abas**, adicione um produto numa e veja aparecer na outra sem recarregar: é o **tempo real**.
4. Saia da conta (`/conta` → **Sair**): a lista fica **vazia, sem erro**. Não é bug, é o RLS (`to authenticated`). Quando uma consulta volta vazia e você tem certeza de que há dados, suspeite do RLS primeiro.

---

## 7. Mapas e geolocalização

- **Leaflet** é uma biblioteca de mapas interativos, gratuita e sem chave de API; o **react-leaflet** a transforma em componentes React.
- **OpenStreetMap (OSM)** fornece as imagens do mapa (*tiles*).
- A **API de Geolocalização** do navegador (`navigator.geolocation`) lê o GPS do aparelho. Exige **HTTPS** (o `localhost` é exceção) e **a permissão do usuário**.

`src/Mapa.tsx` mostra um mapa com um marcador fixo e um botão que descobre a posição do usuário (um círculo azul marca onde ele está):

**`src/Mapa.tsx`**

```tsx
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'
import iconRetinaUrl from 'leaflet/dist/images/marker-icon-2x.png'
import iconUrl from 'leaflet/dist/images/marker-icon.png'
import shadowUrl from 'leaflet/dist/images/marker-shadow.png'
import { useEffect, useState } from 'react'
import { CircleMarker, MapContainer, Marker, Popup, TileLayer, useMap } from 'react-leaflet'

type Ponto = [number, number] // [latitude, longitude]

const CAMPUS: Ponto = [-5.0577, -42.7955] // valor aproximado

// No Vite os ícones padrão do Leaflet quebram; apontamos para as imagens importadas.
const icone = L.icon({ iconUrl, iconRetinaUrl, shadowUrl, iconSize: [25, 41], iconAnchor: [12, 41] })

// O "center" do MapContainer só vale na criação; para mover depois, usamos o objeto do mapa.
function Recentralizar({ ponto }: { ponto: Ponto | null }) {
  const mapa = useMap()
  useEffect(() => {
    if (ponto) mapa.setView(ponto, 18)
  }, [ponto, mapa])
  return null
}

export default function Mapa() {
  const [minhaPosicao, setMinhaPosicao] = useState<Ponto | null>(null)

  function localizar() {
    // Exige HTTPS (ou localhost) e a permissão do usuário.
    navigator.geolocation.getCurrentPosition(
      (p) => setMinhaPosicao([p.coords.latitude, p.coords.longitude]),
      () => alert('Não foi possível obter a localização (permissão negada?)'),
    )
  }

  return (
    <section>
      <h1>Mapa</h1>
      <button onClick={localizar}>Minha localização</button>

      {/* O contêiner PRECISA ter altura, senão o mapa fica invisível. */}
      <MapContainer center={CAMPUS} zoom={17} style={{ height: '70vh', width: '100%' }}>
        <TileLayer
          url="https://tile.openstreetmap.org/{z}/{x}/{y}.png"
          attribution='&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>'
        />
        <Marker position={CAMPUS} icon={icone}>
          <Popup>Marcador fixo (ex.: um quiosque)</Popup>
        </Marker>
        {minhaPosicao && <CircleMarker center={minhaPosicao} radius={10} />}
        <Recentralizar ponto={minhaPosicao} />
      </MapContainer>
    </section>
  )
}
```

Três detalhes que costumam dar dor de cabeça:

- O **CSS do Leaflet é obrigatório** (`leaflet/dist/leaflet.css`), senão o mapa aparece desorganizado.
- O **contêiner precisa ter altura** (`70vh` acima), senão o mapa fica invisível.
- Os **ícones padrão dos marcadores quebram** no Vite; por isso criamos o ícone manualmente. E o `center` do `MapContainer` só vale na criação, então o componente `Recentralizar` move o mapa depois.

Para testar sem sair de casa, use o Chrome, o Edge ou o Brave (o navegador embutido do VS Code pode não pedir a permissão) e abra `F12` → menu `⋮` → *More tools* → **Sensors** e, em **Location**, escolha *Other…* e informe uma latitude e uma longitude. No Brave, o GPS real pode falhar por padrão, mas a posição simulada funciona. Clique em **Minha localização** e permita o acesso: o mapa vai para o ponto simulado. A coordenada do campus é aproximada; para ajustar, copie latitude e longitude da URL do <https://www.openstreetmap.org> (`#map=17/latitude/longitude`). Atenção à ordem: mapas usam **latitude primeiro, longitude depois**.

Os tiles públicos do OSM têm [política de uso justa](https://operations.osmfoundation.org/policies/tiles/): servem para o nosso uso, mas num app grande é preciso outro provedor. A atribuição "© OpenStreetMap" é obrigatória e já está no código.

---

## 8. Juntando tudo: rotas

O **React Router** troca de tela sem recarregar a página. Este é o `src/App.tsx` final, com uma rota para cada página dos exemplos:

**`src/App.tsx`**

```tsx
import { BrowserRouter, Link, Route, Routes } from 'react-router-dom'
import Cardapio from './Cardapio'
import Conta from './Conta'
import Mapa from './Mapa'
import Produtos from './Produtos'

export default function App() {
  return (
    <BrowserRouter>
      <nav style={{ display: 'flex', gap: 16, padding: 16 }}>
        <Link to="/">Cardápio</Link>
        <Link to="/produtos">Produtos</Link>
        <Link to="/mapa">Mapa</Link>
        <Link to="/conta">Conta</Link>
      </nav>
      <main style={{ padding: '0 16px' }}>
        <Routes>
          <Route path="/" element={<Cardapio />} />
          <Route path="/produtos" element={<Produtos />} />
          <Route path="/mapa" element={<Mapa />} />
          <Route path="/conta" element={<Conta />} />
        </Routes>
      </main>
    </BrowserRouter>
  )
}
```

Abra `http://localhost:5173` e navegue pelo menu. Agora dá para fazer os testes da seção 6.5 e o do mapa da seção 7.

---

## 9. Publicação: GitHub Actions e Netlify

### 9.1 GitHub Actions (integração contínua)

O GitHub Actions executa comandos num servidor a cada alteração do repositório. O nosso fluxo instala as dependências, roda o *lint*, os testes e o *build*; se algo falhar, o commit ou o *pull request* ganha um ✗. Crie `.github/workflows/ci.yml` na raiz do repositório:

**`.github/workflows/ci.yml`**

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  build-e-testes:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

O `npm ci` instala exatamente as versões do `package-lock.json`, por isso esse arquivo precisa estar no Git. Para enviar o projeto, crie no GitHub um repositório vazio (sem README) e, dentro da pasta do projeto, rode:

```powershell
git init
git add .
git commit -m "Projeto de exemplo dos tutoriais"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/tutorial-app.git
git push -u origin main
```

Antes do `git add`, confira com `git status` que o `.env.local` e o `node_modules` não aparecem (o `.gitignore` do template já os esconde). Acompanhe a execução na aba **Actions** do repositório. Se o app ficar numa subpasta, acrescente `working-directory: nome-da-pasta` nos passos `run` e `cache-dependency-path: nome-da-pasta/package-lock.json` no `setup-node`.

### 9.2 Netlify (hospedagem com HTTPS)

1. Envie o app ao GitHub (commit e push).
2. Em <https://app.netlify.com>, use **Add new project → Import an existing project → GitHub** e escolha o repositório.
3. Confira os campos: **Build command** `npm run build`, **Publish directory** `dist` e, se o app estiver numa subpasta, o **Base directory**.
4. Em **Environment variables**, crie `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY` com os mesmos valores do `.env.local`. O Vite embute as variáveis **no momento do build**: se mudar uma, dispare um novo deploy.
5. Clique em **Deploy**. Em poucos minutos o site fica em `https://nome-do-site.netlify.app`, com HTTPS (necessário para o GPS e para instalar o PWA no celular).

Crie também `public/_redirects` (antes do deploy, e envie-o ao GitHub), para que recarregar `/mapa` não dê 404 (o app é uma página só e o React Router cuida das rotas no navegador):

```text
/*  /index.html  200
```

Se o Netlify não conseguir acessar o repositório (repositórios de uma organização do GitHub precisam ser autorizados por um dono), rode `npm run build` e arraste a pasta `dist` em <https://app.netlify.com/drop>, ou publique a partir de uma cópia (*fork*) numa conta pessoal. Depois de publicar, em **Authentication → URL Configuration** do Supabase, coloque o endereço do Netlify em **Site URL** e também em **Redirect URLs** (com `/**` no final), para os links dos e-mails apontarem para o site.

---

## Problemas comuns

- **Comando não reconhecido (`vitest`, `vite`):** rode `npm install` na pasta do projeto.
- **Tela em branco ou erro de variável do Supabase:** falta o `.env.local`, ou o servidor não foi reiniciado (no Netlify, faltou configurar as variáveis e refazer o deploy).
- **`email rate limit exceeded` no cadastro:** desligue o **Confirm email** (seção 6.2).
- **Lista do Supabase vazia sem erro:** quase sempre RLS (falta logar ou falta política).
- **Mapa cinza/invisível ou marcador sem imagem:** contêiner sem altura, CSS do Leaflet não importado ou ícone manual ausente.
- **404 ao recarregar uma rota no site publicado:** falta o `public/_redirects`.

## Para se aprofundar

- [React](https://react.dev) e [Vite](https://vite.dev)
- [Zustand](https://zustand.docs.pmnd.rs) e [Vitest](https://vitest.dev)
- [Supabase: Auth, Row Level Security e Realtime](https://supabase.com/docs)
- [Leaflet](https://leafletjs.com) e [react-leaflet](https://react-leaflet.js.org)
- [Netlify](https://docs.netlify.com) e [GitHub Actions](https://docs.github.com/actions)

---

Univendas · Engenharia de Software II · UFPI
