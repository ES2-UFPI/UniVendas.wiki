> **Univendas** conecta vendedores do campus (ambulantes, quiosques e prestadores de serviço) a consumidores da comunidade do campus (estudantes, professores, funcionários e visitantes) que querem comprar ou contratar. O app é só uma **camada de conexão**: não há pagamento, delivery nem comissão. A conversa acontece pelo chat do app ou por WhatsApp e telefone, e o vendedor escolhe quais números mostrar.

## Equipe

- [Maria Eduarda Farias Gomes](https://github.com/DudaGomes)
- [Antonio Inácio da Silva Neto](https://github.com/antonioinaciodev)
- [João Marcelo Barros Cardoso Ventura](https://github.com/joaozin3661)

## Documentação da arquitetura

| Página | O que você encontra |
|---|---|
| [Visão Geral](Arquitetura-Visão-Geral) | Padrão arquitetural, divisão em módulos, regras de comunicação e bibliotecas de terceiros |
| [Detalhamento dos Módulos](Arquitetura-Detalhamento-dos-Módulos) | Funcionalidades de cada módulo, diagramas de classe e de sequência e padrões de projeto |
| [Diagrama de Implantação](Arquitetura-Diagrama-de-Implantação) | Diagrama de implantação, descrição textual e como ele atende aos requisitos |
| [Definição Tecnológica](Arquitetura-Definição-Tecnológica) | Tecnologias adotadas, motivações, alternativas consideradas e limitações |
| [Regras de Negócio](Regras-de-Negócio) | Regras que o MVP precisa cumprir e onde cada uma é garantida |
| [Tutoriais](Tutoriais) | Tutoriais das tecnologias adotadas, com vídeo-aulas |

## Backlog e sprints

| Página | O que você encontra |
|---|---|
| [Product Backlog](Product-Backlog) | Itens do produto em ordem de prioridade, com critérios de aceitação e estimativas |
| [Sprint 1](Sprint-1) | Planejamento, Sprint Review, release v0.1.0 e avaliação da equipe da Sprint 1 (15/10 a 27/10/2026) |
| [Sprint 2](Sprint-2) | Planejamento, Sprint Review, retrospectiva e avaliação da equipe da Sprint 2 (05/11 a 17/11/2026) |
| [Semana de Melhorias](Semana-de-Melhorias) | Feedback do Product Owner, planejamento e revisão da semana de ajustes finais (18/11 a 24/11/2026) |

## Resumo da arquitetura

- **Arquitetura:** camadas no cliente (Apresentação/MVVM → Domínio ← Dados), organizadas por módulo de funcionalidade, sobre um backend gerenciado (Supabase). A adaptação principal é que **as regras de servidor ficam no próprio banco** (RLS, triggers, pg_cron), em vez de numa API própria.
- **Módulos do MVP:** Core, Autenticação, Vendedores (ambulante), Presença em Tempo Real, Mapa, Busca, Contato e Chat. **Incremento 2:** quiosque, prestador, Fórum e Moderação.
- **Padrões de projeto:** Singleton, Observer e Strategy (GoF), além de Simple Factory, Repository e MVVM.
- **Stack:** React + TypeScript (Vite) como PWA · hooks (MVVM) + Zustand · Supabase (PostgreSQL + Realtime + Auth + Storage) · Tailwind CSS · Leaflet/react-leaflet + OpenStreetMap · Netlify · GitHub Actions.
