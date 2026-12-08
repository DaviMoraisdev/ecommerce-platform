# order-service

Pedidos (Fase 4) e lado consumidor dos eventos de pagamento (Fase 5). PostgreSQL via Prisma.

## Responsabilidades

- Checkout idempotente (`Idempotency-Key`): lê o carrinho no `cart-service`, reserva o estoque no `inventory-service` e cria o pedido.
- Estados do pedido: `PENDENTE`, `PAGO`, `ENVIADO`, `ENTREGUE`, `CANCELADO` e `REEMBOLSADO` (estorno integral; estorno parcial só acumula `refundedTotal`).
- Publicação de `order.created` e `order.status_changed` no exchange `orders`, por outbox gravada na mesma transação do efeito.
- Consumo de `payment.captured`, `payment.expired` e `payment.refunded` da fila `orders.payments`, com inbox transacional: a linha do inbox existe se e somente se o efeito aconteceu.
- Compensação durável (`PendingCompensation`) para o que não se resolve na hora, como a liberação de estoque de um pedido cancelado ou uma captura que chega para um pedido que já não está `PENDENTE`.

## Endpoints

Todas as rotas de `/orders` exigem autenticação.

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/health` | público | liveness |
| POST | `/orders` | autenticado | checkout (cabeçalho `Idempotency-Key`) |
| GET | `/orders/:id` | dono do pedido ou `ADMIN` | consulta o pedido |
| PATCH | `/orders/:id/status` | `ADMIN`, `SELLER` | transição administrativa de status |

## Consumidor de pagamentos

Desligado por padrão (`PAYMENTS_CONSUMER_ENABLED=false`, fail-closed). Queda do broker não derruba a API de pedidos: o consumidor reconecta sozinho. A ordem de ativação em relação ao payment-service está em [`docs/decisoes-tecnicas.md`](../../docs/decisoes-tecnicas.md), seção Mensageria.

## Rodar (dev)

1. Na raiz: `docker compose up -d postgres rabbitmq`
2. `cp .env.example .env` e ajuste as credenciais.
3. `npm install && npx prisma migrate deploy`
4. `npm run dev`. A porta vem de `ORDER_PORT` (3006 no exemplo).

## Testes

Medição do Bloco 10a da Fase 5: 179 unitários e 68 de integração.

- `npm test` — `typecheck` + testes unitarios. **Padrao seguro**; nao tocam o banco.
- `npm run test:fast` — so os unitarios, sem type-check, para o loop interno.
- `npm run verify` — `test` + `build`, sem depender de banco.
- `npm run verify:integration` — `typecheck` + integracao (exige Docker de pe).
- `npm run test:integration` — integracao contra um banco ISOLADO. Pre-requisitos:
  1. `cp .env.test.example .env.test` (mantenha ALLOW_TEST_DB_RESET=true).
  2. Criar o banco: `docker exec ecommerce-postgres psql -U postgres -c "CREATE DATABASE order_test_db;"`
  3. Aplicar migrations no banco de teste:
     `npm run migrate:test` (valida o banco alvo e aborta se o `.env.test` nao carregar)
  4. `npm run test:integration`

O teste de integracao tem um guard quadruplo (nome EXATO do banco lido do pathname da
URL + NODE_ENV=test + ALLOW_TEST_DB_RESET=true + host local, salvo
ALLOW_REMOTE_TEST_DB=true) que aborta antes de qualquer escrita destrutiva se apontado
para qualquer banco que nao seja o de teste. Ver tests/helpers/testDbGuard.ts.
