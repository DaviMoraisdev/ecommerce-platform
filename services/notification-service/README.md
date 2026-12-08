# notification-service

Worker de notificações (infraestrutura entregue na Fase 4). Não expõe HTTP: só consome eventos do RabbitMQ.

## Responsabilidades

- Consumir os eventos de pedido publicados pelo `order-service`.
- Processar cada evento uma única vez, mesmo com reentrega do broker.
- Desviar mensagem inválida para a dead-letter queue, em vez de travar a fila.

O efeito hoje é um log estruturado. O envio real de e-mail é escopo da Fase 6.

## Stack

Node.js 22, TypeScript, RabbitMQ via `amqplib` e Redis via `ioredis`.

## Topologia

| Item | Valor |
|---|---|
| Exchange | `orders` (topic), declarado pelo produtor |
| Fila | `notifications.orders`, dona deste serviço |
| Binding | `order.*` (cobre `order.created` e `order.status_changed`) |
| Dead-letter | exchange `notifications.dlx`, fila `notifications.orders.dlq` |

## Idempotência

Antes de processar, o worker reivindica o `eventId` no Redis com TTL (`IDEMPOTENCY_TTL_MS`, 48 horas por padrão). Reentrega dentro da janela é tratada como duplicata. O requeue espera `REQUEUE_DELAY_MS` para não entrar em loop quente.

## Como rodar

1. Na raiz: `docker compose up -d rabbitmq redis`.
2. `cp .env.example .env` e preencha `RABBITMQ_URL` e `REDIS_URL`.
3. `npm install && npm run dev`.

## Testes

| Comando | O que faz |
|---|---|
| `npm test` | typecheck + testes unitários (padrão seguro) |
| `npm run verify` | `test` + `build` |

39 testes unitários em 2 suítes (medição do Bloco 10a da Fase 5).

## Limites conhecidos

Registrados em [`docs/TECH_DEBT.md`](../../docs/TECH_DEBT.md), seção Fase 6:

- se o processo cair entre o claim e o ack, a reentrega é tratada como duplicata sem efeito; quando houver e-mail real, efeito e claim precisam ser atômicos;
- mensagem inválida e falha de recuperação caem na mesma DLQ.
