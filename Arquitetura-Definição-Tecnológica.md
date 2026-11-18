## 4. Definição tecnológica

| Camada | Tecnologia | Motivação | Alternativas consideradas |
|---|---|---|---|
| Linguagem | **TypeScript** | JavaScript com tipos: erros de campo/argumento aparecem no editor, antes de rodar. As interfaces de repositório e as classes abstratas do projeto (`Vendedor`, `CanalContato`) viram código real, coerente com os diagramas. O Supabase gera os tipos do banco automaticamente (`supabase gen types typescript`). | JavaScript puro (sem checagem de tipos) |
| Framework do app | **React 19 + Vite** | Biblioteca muito difundida, com ampla documentação e exemplos de integração com Supabase; hooks combinam com o padrão MVVM/Observer; Vite oferece servidor de desenvolvimento rápido e build simples. | Vue, Flutter e React Native (exigem toolchain nativa, emuladores e publicação em loja) |
| Tipo de aplicação | **PWA** (`vite-plugin-pwa`) | Um único código para celular e desktop; instalável na tela inicial; sem loja de apps; atualização por simples novo deploy; atende ao requisito de GPS e links externos. | App nativo (APK/IPA), site responsivo comum (não instalável) |
| Estilos | **Tailwind CSS** | Classes utilitárias direto no JSX, sem arquivos CSS separados; mobile-first por padrão; é o estilo que as ferramentas de IA geram com mais acerto, o que ajuda uma equipe que usa LLM para gerar código. | CSS Modules (mais código para manter), MUI/Chakra (mais pesadas e com API própria), shadcn/ui (possível evolução futura) |
| Gerência de estado / MVVM | **Hooks customizados (ViewModels) + Zustand** | Hooks concentram estado e ações de cada tela; Zustand cobre só o estado compartilhado (sessão, filtros), com pouco código. | Redux Toolkit (mais verboso para o tamanho do MVP), apenas Context API |
| Rotas | **React Router** | Padrão de fato para SPAs em React; rotas com parâmetros (`/vendedor/:id`). | TanStack Router |
| Backend | **Supabase (BaaS)** | Entrega pronto o que o projeto mais precisa: autenticação, **tempo real** (o coração do toggle ativo/inativo), banco relacional e storage. Elimina a necessidade de manter uma API própria, o que cabe no prazo do semestre. | Firebase (banco NoSQL, pior para filtros por categoria/subcategoria), API própria em Node/Django (mais trabalho de infraestrutura) |
| Banco de dados | **PostgreSQL** (gerenciado pelo Supabase) | Relacional (categorias hierárquicas, joins vendedor↔itens); RLS para segurança; funções SQL para as regras que precisam rodar no servidor; `pg_cron` para tarefas periódicas. As posições são guardadas como latitude e longitude numéricas. | MySQL, Firestore; **PostGIS** foi descartado no MVP, porque o app só precisa desenhar pontos e verificar se um ponto está no campus, e colunas geográficas exigiriam conversões extras no app |
| Migrações do banco | **Supabase CLI** | Tabelas, políticas RLS, funções e triggers ficam em arquivos versionados no Git (`supabase/migrations`) e são revisados em pull request, em vez de criados à mão no painel. | Criar e alterar pelo painel do Supabase (sem histórico) |
| Tempo real | **Supabase Realtime** | Escuta mudanças nas tabelas `presenca` e `mensagens` e envia por WebSocket. | Polling a cada X segundos (gasta bateria e dados) |
| Mapa | **Leaflet + react-leaflet + OpenStreetMap** | Gratuito, sem chave de API nem build nativo; permite desenhar o polígono do campus; grande quantidade de exemplos. | Google Maps JavaScript API e Mapbox (exigem chave e cadastro de cartão), mapa customizado em imagem (sem geolocalização real) |
| Localização | **API de Geolocalização do navegador** (`watchPosition`) | Já vem no navegador, sem dependência extra; basta HTTPS e permissão do usuário. Acompanha o vendedor enquanto ele está ativo e com o app aberto. | Bibliotecas de terceiros (desnecessárias para o caso de uso) |
| Contato | **Links `wa.me` e `tel:`** (Instagram no incremento 2) | Abre o app do aparelho. A conversa dentro do app usa o chat (Supabase Realtime), sem biblioteca nova. | — |
| Fotos | **`<input type="file">` + Supabase Storage** | Abre galeria ou câmera do celular sem biblioteca extra; upload direto para o Storage. | Bibliotecas de câmera dedicadas |
| Testes | **Vitest + Testing Library** | Vitest integra-se ao Vite e testa regras de domínio e repositórios falsos; a Testing Library permite testar os hooks (ViewModels). | Jest |
| Qualidade de código | **ESLint + Prettier** | Checam e padronizam o código, inclusive o gerado por LLM, e rodam no pipeline. | — |
| Hospedagem web | **Netlify** | Deploy gratuito e automático a partir do GitHub, com HTTPS e CDN. | Vercel, GitHub Pages |
| Versionamento / CI | **Git + GitHub + GitHub Actions** | Exigido pela disciplina; Actions executa lint, testes e build a cada alteração. | — |
| Design / protótipo | **Figma** | Prototipação das telas antes da implementação. | — |

### 4.1 Limitações e riscos assumidos

- **iOS:** o suporte a PWA no Safari é mais restrito (notificações push e comportamento do cache). O MVP não depende de notificações.
- **Sem loja de apps:** a divulgação é por link ou QR code, o que funciona bem dentro de um campus.
- **Sem GPS em segundo plano:** um PWA só lê o GPS com o app aberto e visível. Com a tela bloqueada ou o app fechado, o navegador para de entregar a localização. Por isso, o servidor desliga quem fica 30 minutos sem enviar sinal, e o vendedor reaparece sozinho ao reabrir o app no campus. Rastrear em segundo plano exigiria um app nativo.
- **Supabase gratuito:** o servidor de e-mail padrão só envia para a equipe do projeto e tem limite de 2 mensagens por hora, então a recuperação de senha exige um provedor SMTP próprio. Projetos gratuitos pausam após 7 dias de pouca atividade, o que é evitado por uma consulta agendada no GitHub Actions.
- **Cadastro aberto:** qualquer e-mail pode se cadastrar. A proteção contra perfis falsos no mapa é a exigência de estar no campus; denúncias e moderação chegam no incremento 2.
- **Tiles do OpenStreetMap:** o servidor público tem política de uso justo e é adequado ao MVP; numa expansão para várias universidades, o provedor de tiles deve ser trocado (os dados do mapa continuam OpenStreetMap).

