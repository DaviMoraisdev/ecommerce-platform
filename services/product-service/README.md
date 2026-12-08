# product-service

Catálogo de produtos (Fase 3). Primeiro uso de MongoDB no projeto, escolhido pela flexibilidade do documento de produto.

## Responsabilidades

- CRUD de produtos, com escrita restrita a `ADMIN` e `SELLER`.
- Cache da listagem no Redis, com TTL de 60 segundos e invalidação por versão a cada escrita.
- Detalhe do produto enriquecido com a disponibilidade consultada no `inventory-service`.

## Stack

Node.js 22, Express, TypeScript, MongoDB via Mongoose, Redis via `ioredis`, `jsonwebtoken` e `helmet`.

## Endpoints

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/health` | público | liveness |
| GET | `/products` | público | listagem (com cache) |
| GET | `/products/:id` | público | detalhe com disponibilidade de estoque |
| POST | `/products` | `ADMIN`, `SELLER` | cria produto |
| PUT | `/products/:id` | `ADMIN`, `SELLER` | atualiza produto |
| DELETE | `/products/:id` | `ADMIN`, `SELLER` | remove produto |

## Dependências

- MongoDB e Redis (infraestrutura da raiz).
- `inventory-service`, em `INVENTORY_SERVICE_URL`, para a disponibilidade no detalhe.

## Como rodar

1. Na raiz: `docker compose up -d mongodb redis`.
2. `cp .env.example .env` e preencha `MONGO_URI`, `REDIS_URL`, `JWT_SECRET` e `INVENTORY_SERVICE_URL`.
3. `npm install && npm run dev`. A porta vem de `PRODUCT_PORT` (3003 no exemplo).

Falha na invalidação do cache não quebra a escrita: o TTL de 60 segundos é a rede de segurança.

## Testes

| Comando | O que faz |
|---|---|
| `npm test` | typecheck + testes unitários (padrão seguro) |
| `npm run test:fast` | só os unitários, sem typecheck |
| `npm run verify` | `test` + `build` |

98 testes unitários em 11 suítes (medição do Bloco 10a da Fase 5).

## Limites conhecidos

Registrados em [`docs/TECH_DEBT.md`](../../docs/TECH_DEBT.md):

- `INVENTORY_SERVICE_URL` cai em `localhost` quando ausente, em vez de falhar no boot (Fase 7, Resiliência);
- cache frio sem single-flight: requisições simultâneas vão todas ao banco (Fase 7, Resiliência);
- preço em ponto flutuante, enquanto o payment-service usa centavos inteiros (Refatoração transversal).
