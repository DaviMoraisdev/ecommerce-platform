# E-Commerce Platform

Plataforma de e-commerce em arquitetura de microserviços, construída como projeto de portfólio para praticar desenvolvimento backend e full stack de ponta a ponta: APIs REST, bancos relacionais e não relacionais, mensageria, consistência entre serviços, pagamentos e testes.

> **Estado em dezembro de 2026.** Fases 1 a 5 concluídas. Sete serviços com código, todos rodando localmente com Docker Compose. Ainda não há implantação: gateway, containerização dos serviços e configuração por ambiente são a Fase 7. Data de conclusão comprometida: 27 de agosto de 2027 (ver [Roadmap](#9-roadmap)).

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Arquitetura](#2-arquitetura)
3. [Serviços](#3-serviços)
4. [Tecnologias](#4-tecnologias)
5. [Estrutura do repositório](#5-estrutura-do-repositório)
6. [Como rodar localmente](#6-como-rodar-localmente)
7. [Testes](#7-testes)
8. [Segurança](#8-segurança)
9. [Roadmap](#9-roadmap)
10. [Documentação](#10-documentação)

---

## 1. Visão geral

Cada domínio do negócio (autenticação, catálogo, estoque, carrinho, pedidos, pagamentos e notificações) é um serviço independente, com banco próprio. Os serviços conversam por HTTP quando precisam de resposta imediata e por eventos no RabbitMQ quando não precisam.

O objetivo não é só ter uma loja funcionando, mas entender e provar os problemas de um sistema distribuído: cobrança que não pode acontecer duas vezes, estoque que não pode ser vendido além do disponível, evento que não pode se perder nem ser aplicado duas vezes, e falha de rede no meio de tudo isso.

O projeto avança em dez fases. Cada uma termina com um PDF de revisão em [`docs/phase-reviews/`](docs/phase-reviews/).

## 2. Arquitetura

O diagrama mostra a arquitetura-alvo. Verde é o que já está implementado e testado; tracejado é o que está planejado, com a fase indicada. Hoje, sem o gateway, o cliente acessa cada serviço direto pela própria porta.

```mermaid
flowchart LR
    Cliente["Cliente / Frontend<br/>(Fase 8)"] --> GW["API Gateway · Nginx<br/>(Fase 7)"]
    GW --> Auth["auth-service"] & User["user-service<br/>(Fase 8)"] & Prod["product-service"] & Cart["cart-service"] & Order["order-service"] & Pay["payment-service"]
    Prod -->|HTTP| Inv["inventory-service"]
    Cart -->|HTTP| Prod
    Order -->|HTTP| Cart
    Order -->|HTTP| Inv
    Pay -->|HTTP| Order
    Pay <-->|API e webhook| Stripe["Stripe"]
    Order -->|order.*| MQ{{"RabbitMQ"}}
    Pay -->|payment.*| MQ
    MQ -->|payment.*| Order
    MQ -->|order.*| Notif["notification-service"]

    classDef pronto fill:#1f6f43,stroke:#2ecc71,color:#ffffff;
    classDef planejado fill:#2d333b,stroke:#6e7681,color:#adbac7,stroke-dasharray: 4 3;
    class Auth,Prod,Inv,Cart,Order,Pay,Notif pronto;
    class Cliente,GW,User planejado;
```

Detalhes (portas, bancos, tabela de eventos, fluxo de compra e garantias) em [`docs/architecture/overview.md`](docs/architecture/overview.md).

## 3. Serviços

| Serviço | Porta | Armazenamento | Estado | Documentação |
|---|---|---|---|---|
| `auth-service` | 3001 | PostgreSQL | concluído (Fase 2) | [README](services/auth-service/README.md) |
| `product-service` | 3003 | MongoDB e Redis | concluído (Fase 3) | [README](services/product-service/README.md) |
| `inventory-service` | 3004 | PostgreSQL | concluído (Fases 3 e 4) | [README](services/inventory-service/README.md) |
| `cart-service` | 3005 | Redis | concluído (Fase 4) | [README](services/cart-service/README.md) |
| `order-service` | 3006 | PostgreSQL | concluído (Fases 4 e 5) | [README](services/order-service/README.md) |
| `payment-service` | 3007 | PostgreSQL | concluído; reembolso desligado por padrão | [README](services/payment-service/README.md) |
| `notification-service` | worker | Redis | infraestrutura pronta; e-mail na Fase 6 | [README](services/notification-service/README.md) |
| `user-service` | 3002 | a definir | planejado (Fase 8) | — |

O API Gateway (Nginx) é a Fase 7 e o frontend, a Fase 8. Até lá, cada serviço é acessado direto pela própria porta.

## 4. Tecnologias

| Área | Em uso | Planejado |
|---|---|---|
| Linguagem e runtime | TypeScript, Node.js 22 | — |
| HTTP | Express, `helmet`, `express-rate-limit` | Nginx como gateway (Fase 7) |
| Dados | PostgreSQL com Prisma, MongoDB com Mongoose, Redis | — |
| Mensageria | RabbitMQ (`amqplib`), outbox e inbox transacionais | — |
| Pagamentos | Stripe em sandbox, porta e adapter com suíte de contrato | — |
| Autenticação | JWT (access e refresh), bcrypt, papéis `ADMIN`, `SELLER`, `BUYER` | OAuth2 com Google (pós-MVP) |
| Testes | Jest, Supertest, integração contra PostgreSQL real, e2e, contrato | e2e no CI |
| Infraestrutura | Docker Compose (bancos e broker), GitHub Actions | Dockerfiles, compose de produção, Prometheus e Grafana (Fases 7 e 10) |
| Frontend | — | React, Vite, Tailwind CSS (Fases 8 e 9) |

## 5. Estrutura do repositório

```text
ecommerce-platform/
|-- .github/workflows/ci.yml   CI: typecheck, testes e build (order e payment)
|-- contracts/                 contratos versionados de eventos
|-- docs/
|   |-- architecture/          visão geral da arquitetura
|   |-- phase-reviews/         PDF de revisão de cada fase
|   |-- TECH_DEBT.md           o que falta fazer, por destino
|   |-- decisoes-tecnicas.md   decisões e procedimentos
|   `-- roadmap.md             retrospectiva de 2026 e cronograma
|-- e2e/                       testes ponta a ponta contra o stack local
|-- experiments/               protótipos de estudo (fora do produto)
|-- services/                  um diretório por serviço
`-- docker-compose.yml         PostgreSQL, MongoDB, Redis e RabbitMQ
```

## 6. Como rodar localmente

### Pré-requisitos

- Docker com Docker Compose.
- Linux, macOS ou WSL2 com Ubuntu no Windows.
- Node.js 22 LTS (recomendado via `nvm`).
- Git.

### Infraestrutura

```bash
git clone https://github.com/DaviMoraisdev/ecommerce-platform.git
cd ecommerce-platform
cp .env.example .env      # preencha as senhas; nenhuma tem valor padrão
docker compose up -d
docker compose ps         # os quatro containers devem estar running
```

### Serviços

Cada serviço tem o próprio `.env.example` e o próprio README. O roteiro geral:

```bash
cd services/<servico>
cp .env.example .env      # use as mesmas credenciais do .env da raiz
npm install
npx prisma migrate deploy # só nos serviços com PostgreSQL
npm run dev
```

Os serviços com PostgreSQL usam um banco cada: `auth_db`, `inventory_db`, `order_db` e `payment_db`. Crie o que ainda não existir com `docker exec ecommerce-postgres psql -U <usuario> -c "CREATE DATABASE <nome>;"`.

Ordem sugerida, das dependências para quem depende delas: auth, inventory, product, cart, order, payment e notification.

## 7. Testes

Cada serviço tem `npm test` (typecheck e testes unitários), e os serviços com PostgreSQL têm também `npm run test:integration`, contra um banco de teste isolado e protegido por guarda. Medição do Bloco 10a da Fase 5:

| Serviço | Unitários | Integração |
|---|---|---|
| payment-service | 892 | 172 |
| order-service | 179 | 68 |
| product-service | 98 | — |
| inventory-service | 81 | 58 |
| cart-service | 77 | — |
| notification-service | 39 | — |
| auth-service | 17 | — |

Além disso: o pacote `e2e/` (6 suítes, 31 testes) roda contra o stack local de pé, e a suíte de contrato do payment-service roda contra a Stripe em sandbox (39 verdes e 3 pulados).

O CI cobre hoje o order-service e o payment-service. Levar os outros cinco serviços e o e2e para o CI são os itens M1 e M4 do [`TECH_DEBT`](docs/TECH_DEBT.md).

## 8. Segurança

Em uso:

- senhas com bcrypt e autenticação por JWT, com papéis verificados por rota;
- `helmet` em todos os serviços HTTP e rate limiting no auth-service (login com limite próprio);
- nenhum `.env` versionado, e segredos sem valor padrão nos exemplos;
- configuração validada no boot em product, inventory, cart, order e payment (o auth-service ainda não valida; TECH_DEBT, Fase 7), com falha fechada para flags de risco: reembolso, consumidor de pagamentos e provedor Fake fora de desenvolvimento;
- webhook do provedor verificado por HMAC sobre o corpo bruto, com tamanho máximo;
- dinheiro em centavos inteiros no payment-service e o cartão nunca passando pelo backend (só o token do provedor);
- erro inesperado responde 500 genérico, sem stack trace nem mensagem de banco, nos handlers globais de cart, order e payment.

O que ainda falta (autenticação entre serviços, `issuer` e `audience` no JWT, HTTPS no gateway, sanitização completa de log) está em [`docs/TECH_DEBT.md`](docs/TECH_DEBT.md), seções "Precondições de produção" e "Fase 7".

## 9. Roadmap

| Fase | Escopo | Plano original | Estado |
|---|---|---|---|
| 1 | Fundação e ambiente | 2 semanas | concluída em 2026-06-09 |
| 2 | Autenticação | 3 semanas | concluída em 2026-06-09 |
| 3 | Catálogo e estoque | 2 semanas | concluída em 2026-07-06 |
| 4 | Carrinho e pedidos | 3 semanas | concluída em 2026-08-05 |
| 5 | Pagamentos | 2 semanas | concluída em 2026-12-09 |
| 6 | Notificações por e-mail | 1 semana | marco: 2027-02-12 |
| 7 | Gateway, segurança e infraestrutura | 1 semana | marco: 2027-03-26 |
| 8 | Frontend web e user-service | 4 semanas | marco: 2027-05-28 |
| 9 | Painel administrativo | 2 semanas | marco: 2027-06-18 |
| 10 | CI/CD, observabilidade e documentação final | 2 semanas | marco: 2027-07-30 |

Os marcos são do cenário base, com 10 horas por semana, um ciclo de manutenção antes da Fase 6 e as pausas já conhecidas (fim de ano e provas). A data de compromisso, **27 de agosto de 2027**, tem quatro semanas de folga sobre o último marco. O calendário, as premissas e as regras de replanejamento estão em [`docs/roadmap.md`](docs/roadmap.md).

## 10. Documentação

| Documento | Conteúdo |
|---|---|
| [`docs/architecture/overview.md`](docs/architecture/overview.md) | serviços, eventos, fluxo de compra e garantias |
| [`docs/roadmap.md`](docs/roadmap.md) | retrospectiva de 2026 e cronograma até a conclusão |
| [`docs/TECH_DEBT.md`](docs/TECH_DEBT.md) | dívidas e implementações futuras, por destino |
| [`docs/decisoes-tecnicas.md`](docs/decisoes-tecnicas.md) | decisões tomadas de propósito e procedimentos |
| [`docs/phase-reviews/`](docs/phase-reviews/) | revisão de cada fase em PDF |
| [`contracts/`](contracts/) | contratos versionados de eventos |
| [`e2e/README.md`](e2e/README.md) | como rodar os testes ponta a ponta |

---

Desenvolvido por **Davi Morais** como projeto de portfólio em desenvolvimento de software.
