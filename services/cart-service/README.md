# cart-service

Carrinho de compras (Fase 4), mantido no Redis com expiração por inatividade.

## Responsabilidades

- Um carrinho por usuário autenticado, em chave própria no Redis.
- Expiração renovada a cada escrita, com `CART_TTL_SECONDS` (7 dias no exemplo).
- Nome, preço e subtotal consultados no `product-service` na leitura do carrinho.

## Stack

Node.js 22, Express, TypeScript, Redis via `ioredis`, `jsonwebtoken` e `helmet`.

## Endpoints

Todas as rotas de `/cart` exigem autenticação.

| Método | Rota | Descrição |
|---|---|---|
| GET | `/health` | liveness (público) |
| GET | `/cart` | carrinho do usuário, com preços |
| POST | `/cart/items` | adiciona item |
| PATCH | `/cart/items/:productId` | altera a quantidade |
| DELETE | `/cart/items/:productId` | remove item |
| DELETE | `/cart` | esvazia o carrinho |

## Como rodar

1. Na raiz: `docker compose up -d redis`.
2. `cp .env.example .env` e preencha `REDIS_URL`, `JWT_SECRET` e `PRODUCT_SERVICE_URL`.
3. `npm install && npm run dev`. A porta vem de `CART_PORT` (3005 no exemplo).

## Testes

| Comando | O que faz |
|---|---|
| `npm test` | typecheck + testes unitários (padrão seguro) |
| `npm run test:fast` | só os unitários, sem typecheck |
| `npm run verify` | `test` + `build` |

77 testes unitários em 6 suítes (medição do Bloco 10a da Fase 5).

## Limites conhecidos

Registrados em [`docs/TECH_DEBT.md`](../../docs/TECH_DEBT.md):

- `addItem` e `updateQuantity` fazem leitura e escrita não atômicas (Fase 7, Concorrência);
- `GET /cart` faz uma chamada ao product por item, sem endpoint em lote (Performance);
- preço em ponto flutuante (Refatoração transversal).
