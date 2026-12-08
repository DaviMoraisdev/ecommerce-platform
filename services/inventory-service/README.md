# inventory-service

Estoque e reservas (Fases 3 e 4). É quem impede a venda acima do disponível.

## Responsabilidades

- Quantidade e reservado por produto, com as invariantes garantidas por CHECK no banco: `quantity >= 0`, `reserved >= 0` e `reserved <= quantity`.
- Reservas amarradas ao `orderId`: `release(orderId)` só libera o que pertence àquele pedido.
- Consulta pública de disponibilidade.

## Stack

Node.js 22, Express, TypeScript, PostgreSQL via Prisma, `jsonwebtoken` e `helmet`.

## Endpoints

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/health` | público | liveness |
| GET | `/stock/:productId` | público | disponibilidade do produto |
| POST | `/stock` | `ADMIN`, `SELLER` | define o estoque |
| POST | `/stock/reserve` | autenticado | reserva itens para um pedido |
| POST | `/stock/release` | `ADMIN`, `SELLER` | libera as reservas de um pedido |

O `order-service` chama `reserve` e `release` com um token de serviço.

## Como rodar

1. Na raiz: `docker compose up -d postgres`.
2. `cp .env.example .env` e preencha `DATABASE_URL` e `JWT_SECRET`.
3. `npm install && npx prisma migrate deploy`.
4. `npm run dev`. A porta vem de `INVENTORY_PORT` (3004 no exemplo).

## Testes

| Comando | O que faz |
|---|---|
| `npm test` | typecheck + testes unitários (padrão seguro) |
| `npm run verify` | `test` + `build` |
| `npm run test:integration` | integração contra banco isolado (exige Docker) |
| `npm run verify:integration` | typecheck + integração |

81 testes unitários e 58 de integração (medição do Bloco 10a da Fase 5).

Pré-requisitos da integração: `cp .env.test.example .env.test`, criar o banco `inventory_test_db` e rodar `npm run migrate:test`. A guarda em `tests/helpers/testDbGuard.ts` aborta a suíte se o banco alvo não for o de teste.

## Limites conhecidos

Registrados em [`docs/TECH_DEBT.md`](../../docs/TECH_DEBT.md):

- qualquer `ADMIN` ou `SELLER` libera qualquer `orderId`, e qualquer usuário logado reserva com `orderId` arbitrário (Fase 7, Segurança);
- `setStock` faz a guarda e o upsert em passos separados; o CHECK do banco é a rede (Fase 7, Concorrência).
