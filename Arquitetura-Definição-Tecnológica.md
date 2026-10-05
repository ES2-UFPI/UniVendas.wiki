[[Home]] · [[Visão Geral|Arquitetura Visão Geral]] · [[Detalhamento dos Módulos|Arquitetura Detalhamento dos Módulos]] · [[Diagrama de Implantação|Arquitetura Diagrama de Implantação]] · **Definição Tecnológica**

---

## 4. Definição tecnológica

| Camada | Tecnologia | Motivação | Alternativas consideradas |
|---|---|---|---|
| Linguagem | **TypeScript** | JavaScript com tipos: erros de campo/argumento aparecem no editor, antes de rodar. As interfaces de repositório e as classes abstratas do projeto (`Vendedor`, `CanalContato`) viram código real, coerente com os diagramas. O Supabase gera os tipos do banco automaticamente (`supabase gen types typescript`). | JavaScript puro (sem checagem de tipos) |
| Framework do app | **React 18 + Vite** | Biblioteca muito difundida, com ampla documentação e exemplos de integração com Supabase; hooks combinam com o padrão MVVM/Observer; Vite oferece servidor de desenvolvimento rápido e build simples. | Vue, Flutter e React Native (exigem toolchain nativa, emuladores e publicação em loja) |
| Tipo de aplicação | **PWA** (`vite-plugin-pwa`) | Um único código para celular e desktop; instalável na tela inicial; sem loja de apps; atualização por simples novo deploy; atende ao requisito de GPS e links externos. | App nativo (APK/IPA), site responsivo comum (não instalável) |
| Gerência de estado / MVVM | **Hooks customizados (ViewModels) + Zustand** | Hooks concentram estado e ações de cada tela; Zustand cobre só o estado compartilhado (sessão, filtros), com pouco código. | Redux Toolkit (mais verboso para o tamanho do MVP), apenas Context API |
| Rotas | **React Router** | Padrão de fato para SPAs em React; rotas com parâmetros (`/vendedor/:id`). | TanStack Router |
| Backend | **Supabase (BaaS)** | Entrega pronto o que o projeto mais precisa: autenticação, **tempo real** (o coração do toggle ativo/inativo), banco relacional e storage. Elimina a necessidade de manter uma API própria, o que cabe no prazo do semestre. | Firebase (banco NoSQL, pior para filtros por categoria/subcategoria), API própria em Node/Django (mais trabalho de infraestrutura) |
| Banco de dados | **PostgreSQL 15 + PostGIS** | Relacional (categorias hierárquicas, joins vendedor↔itens); PostGIS permite consultas geográficas ("vendedores dentro do campus"); RLS para segurança. | MySQL, Firestore |
| Tempo real | **Supabase Realtime** | Escuta mudanças na tabela `presenca` e envia por WebSocket. | Polling a cada X segundos (gasta bateria e dados) |
| Mapa | **Leaflet + react-leaflet + OpenStreetMap** | Gratuito, sem chave de API nem build nativo; permite desenhar o polígono do campus; grande quantidade de exemplos. | Google Maps JavaScript API e Mapbox (exigem chave e cadastro de cartão), mapa customizado em imagem (sem geolocalização real) |
| Localização | **API de Geolocalização do navegador** | Já vem no navegador, sem dependência extra; basta HTTPS e permissão do usuário. | Bibliotecas de terceiros (desnecessárias para o caso de uso) |
| Contato | **Links `wa.me`, `tel:` e Instagram** | Abre o app do aparelho, mantendo o escopo "sem chat interno". | — |
| Fotos | **`<input type="file">` + Supabase Storage** | Abre galeria ou câmera do celular sem biblioteca extra; upload direto para o Storage. | Bibliotecas de câmera dedicadas |
| Testes | **Vitest** | Integra-se ao Vite; permite testar ViewModels e regras de domínio com repositórios falsos. | Jest |
| Hospedagem web | **Netlify** | Deploy gratuito e automático a partir do GitHub, com HTTPS e CDN. | Vercel, GitHub Pages |
| Versionamento / CI | **Git + GitHub + GitHub Actions** | Exigido pela disciplina; Actions executa lint, testes e build a cada alteração. | — |
| Design / protótipo | **Figma** | Prototipação das telas antes da implementação. | — |

### 4.1 Limitações e riscos assumidos

- **iOS:** o suporte a PWA no Safari é mais restrito (notificações push e comportamento do cache). O MVP não depende de notificações.
- **Sem loja de apps:** a divulgação é por link ou QR code, o que funciona bem dentro de um campus.
- **Sem GPS em segundo plano:** não é necessário, pois a posição só é capturada no momento em que o vendedor liga o toggle.
- **Tiles do OpenStreetMap:** o servidor público tem política de uso justo e é adequado ao MVP; numa expansão para várias universidades, o provedor de tiles deve ser trocado (os dados do mapa continuam OpenStreetMap).

---

← [[Diagrama de Implantação|Arquitetura Diagrama de Implantação]] · [[Home]] →
