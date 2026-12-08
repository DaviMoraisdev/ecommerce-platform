# Arquitetura — Visão Geral

Estado em dezembro de 2026, ao fim da Fase 5. Diagramas em Mermaid, renderizados pelo GitHub.

## 1. Serviços e armazenamento

Cada serviço é dono do próprio banco; nenhum serviço lê o banco de outro.

| Serviço | Porta | Armazenamento | Fase |
|---|---|---|---|
| `auth-service` | 3001 | PostgreSQL | 2 |
| `product-service` | 3003 | MongoDB + cache Redis | 3 |
| `inventory-service` | 3004 | PostgreSQL | 3 e 4 |
| `cart-service` | 3005 | Redis | 4 |
| `order-service` | 3006 | PostgreSQL | 4 e 5 |
| `payment-service` | 3007 | PostgreSQL | 5 |
| `notification-service` | (worker) | Redis (idempotência) | 4; e-mail na 6 |

A porta 3002 fica reservada para o `user-service`, previsto para a Fase 8. O API Gateway (Nginx) entra na Fase 7; até lá, cada serviço é acessado direto pela própria porta.

```mermaid
flowchart LR
    Cliente["Cliente"]

    subgraph Sincrono["Chamadas HTTP"]
        Auth["auth-service"]
        Prod["product-service"]
        Inv["inventory-service"]
        Cart["cart-service"]
        Order["order-service"]
        Pay["payment-service"]
    end

    Cliente --> Auth & Prod & Cart & Order & Pay
    Prod -->|disponibilidade| Inv
    Cart -->|preço e nome| Prod
    Order -->|lê o carrinho| Cart
    Order -->|reserva e libera| Inv
    Pay -->|valor do pedido| Order
    Stripe["Stripe"] -->|webhook| Pay
    Pay -->|cobrança e reembolso| Stripe

    Auth --- PG[("PostgreSQL<br/>um banco por serviço")]
    Inv --- PG
    Order --- PG
    Pay --- PG
    Prod --- MG[("MongoDB")]
    Prod --- RD[("Redis<br/>chaves por serviço")]
    Cart --- RD
```

## 2. Eventos

A comunicação assíncrona usa RabbitMQ com exchanges do tipo topic. O produtor grava o evento numa outbox na mesma transação do efeito, e um relay publica com confirmação do broker. O consumidor registra o `eventId` (no order, na mesma transação do efeito; no notification, por claim no Redis), então reentrega não duplica efeito.

| Exchange | Routing key | Produtor | Fila consumidora | Efeito |
|---|---|---|---|---|
| `orders` | `order.created` | order | `notifications.orders` | notificação (log; e-mail na Fase 6) |
| `orders` | `order.status_changed` | order | `notifications.orders` | notificação |
| `payments` | `payment.captured` | payment | `orders.payments` | pedido vai a `PAGO` |
| `payments` | `payment.expired` | payment | `orders.payments` | pedido vai a `CANCELADO` e o estoque é liberado |
| `payments` | `payment.refunded` | payment | `orders.payments` | `refundedTotal` acumula; estorno integral leva a `REEMBOLSADO` |

As duas filas consumidoras têm dead-letter queue própria. Os contratos versionados de `payment.expired` e `payment.refunded` estão em [`contracts/`](../../contracts/).

```mermaid
flowchart LR
    O["order-service"] -->|outbox + relay| XO{{"exchange orders"}}
    XO -->|order.*| QN["notifications.orders"] --> N["notification-service"]
    P["payment-service"] -->|outbox + relay| XP{{"exchange payments"}}
    XP -->|payment.captured<br/>payment.expired<br/>payment.refunded| QO["orders.payments"] --> O
```

## 3. Fluxo de compra

```mermaid
sequenceDiagram
    actor C as Cliente
    participant O as order-service
    participant P as payment-service
    participant S as Stripe
    participant MQ as RabbitMQ

    C->>O: POST /orders (Idempotency-Key)
    O->>O: lê o carrinho, reserva o estoque, cria PENDENTE
    O-->>MQ: order.created (outbox)
    C->>P: POST /payments (Idempotency-Key, orderId, token)
    P->>O: GET /orders/:id (valor)
    P->>S: cobrança com chave de idempotência do provedor
    S-->>P: aprovada, recusada ou pendente
    S-->>P: webhook assinado (confirmação assíncrona)
    P-->>MQ: payment.captured (outbox)
    MQ-->>O: payment.captured
    O->>O: PENDENTE -> PAGO (inbox na mesma transação)
```

Caminhos que não aparecem no diagrama, todos cobertos por teste:

- **Tentativa presa** (timeout na chamada ao provedor): a varredura de reconciliação consulta o provedor e aplica o desfecho pelo mesmo caminho do fluxo normal.
- **Expiração** (opcional): cobrança sem confirmação dentro da janela é cancelada no provedor, e `payment.expired` cancela o pedido e libera o estoque. Pedido `PAGO` nunca é cancelado por expiração.
- **Reembolso** (`ADMIN`, desligado por padrão): o provedor estorna, e `payment.refunded` atualiza o pedido.

## 4. Garantias centrais

- **Sem cobrança dupla.** Duas camadas de idempotência: a `Idempotency-Key` HTTP protege o banco, e a chave do provedor protege o dinheiro. No commit ambíguo, quem impede a segunda cobrança é a guarda de estado do pagamento, não a chave.
- **Sem venda acima do estoque.** CHECK `reserved <= quantity` no banco e reservas amarradas ao pedido.
- **Sem evento perdido nem duplicado.** Outbox na transação do efeito, confirmação do broker e inbox no consumidor. O publisher do payment também usa `mandatory`, que acusa evento sem fila de destino; o do order ainda não (TECH_DEBT, Fase 7, Infra).

## 5. Onde está o resto

- Decisões e procedimentos: [`docs/decisoes-tecnicas.md`](../decisoes-tecnicas.md).
- O que falta e por quê: [`docs/TECH_DEBT.md`](../TECH_DEBT.md).
- Revisões por fase: [`docs/phase-reviews/`](../phase-reviews/).
