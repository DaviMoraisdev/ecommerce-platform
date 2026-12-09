# payment-service

Serviço de pagamentos (Fase 5). Cobra o pedido num provedor (Stripe em sandbox, ou um Fake determinístico para desenvolvimento), recebe webhooks, publica eventos para o `order-service` e reconcilia o que ficou pendente. PostgreSQL via Prisma.

## Estado

Fase 5 concluída em 2026-12-09; a revisão da fase está em [`docs/phase-reviews/phase-05.pdf`](../../docs/phase-reviews/phase-05.pdf). O serviço roda localmente; não há implantação. A rota de reembolso existe e é testada, mas fica desligada por padrão (`PAYMENT_REFUND_ENABLED=false`) até as precondições de produção registradas em [`docs/TECH_DEBT.md`](../../docs/TECH_DEBT.md) serem pagas.

## Endpoints

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/health` | público | liveness |
| POST | `/payments` | autenticado | cobra um pedido. Cabeçalho `Idempotency-Key` obrigatório; corpo com `orderId` e `paymentMethodToken`. O valor vem do `order-service`, nunca do cliente |
| POST | `/payments/:id/refunds` | `ADMIN`, só com `PAYMENT_REFUND_ENABLED=true` | reembolso total ou parcial. `Idempotency-Key` obrigatório; corpo com `valorCents` |
| POST | `/webhooks/:provider` | assinatura do provedor | eventos do provedor, verificados por HMAC sobre o corpo bruto (até 64 KB) |

## Fluxo

1. **Cobrança.** O serviço reivindica a `Idempotency-Key`, busca o pedido no `order-service` (`GET /orders/:id`), confere o valor e chama o provedor com a chave de idempotência do provedor. Recusa de cartão é resultado (`DECLINED`), não exceção.
2. **Webhook.** O evento entra no inbox antes de ter efeito e é aplicado pela máquina de estados; evento obsoleto ou duplicado é ignorado.
3. **Eventos.** Toda mudança que o pedido precisa saber é gravada numa outbox na mesma transação do efeito, e um relay publica no exchange `payments` (topic): `payment.captured`, `payment.expired` e `payment.refunded`, com `eventId` determinístico.
4. **Jobs.** Uma varredura periódica reconcilia tentativas presas consultando o provedor, outra coloca em quarentena eventos de webhook que não convergem, e a expiração de cobranças sem confirmação é opcional (`PAYMENT_EXPIRATION_ENABLED`).

## Provedores

| `PAYMENT_PROVIDER` | Uso |
|---|---|
| `fake` | desenvolvimento e testes. Aprova sem mover dinheiro e é recusado fora dos ambientes de desenvolvimento (fail-closed) |
| `stripe` | adapter real. Chave de teste (`sk_test_`, `rk_test_` ou `rkcs_test_`) fora de produção; chave live (`sk_live_`, `rk_live_`) só com `NODE_ENV=production`. Se o modo da chave e o ambiente não baterem, o boot falha |

O webhook usa `PAYMENT_WEBHOOK_SECRET`, que não tem valor padrão.

## Como rodar

1. Na raiz: `docker compose up -d postgres rabbitmq`.
2. `cp .env.example .env` e preencha as variáveis. O `.env.example` documenta cada uma, inclusive o runbook de ativação do reembolso.
3. Criar o banco: `docker exec ecommerce-postgres psql -U <usuario> -c "CREATE DATABASE payment_db;"`.
4. `npm install && npx prisma migrate deploy`.
5. `npm run dev`. A porta vem de `PAYMENT_PORT` (3007 no exemplo).

O boot conecta ao banco antes de abrir a porta: credencial inválida derruba o processo com erro sanitizado, em vez de responder `/health` 200 sem persistência utilizável.

## Stripe em sandbox e testes de contrato

A suíte de contrato (`npm run test:contract`) roda contra a API real da Stripe, num sandbox de teste. Ela cria cobranças e reembolsos de verdade no sandbox, por isso recusa qualquer chave que não seja de teste.

1. **Criar o sandbox antes de qualquer `stripe login`.** Com uma sessão de login ativa, o comando abre o Dashboard em vez de devolver a chave.

   ```bash
   stripe sandboxes create --from-git --non-interactive
   ```

   O exit 0 não prova que o sandbox foi criado: com a sessão expirada, o CLI imprime uma mensagem, limpa o perfil e sai com 0. Confira a saída.

2. **Gravar a chave em `.env.contract` sem exibi-la.** O CLI guarda a chave no perfil `default` de `~/.config/stripe/config.toml`.

   ```bash
   python3 - << 'PYEOF'
   import pathlib, sys, tomllib
   perfil = tomllib.loads((pathlib.Path.home() / '.config/stripe/config.toml').read_text()).get('default', {})
   chave = perfil.get('test_mode_api_key', '')
   if not chave.startswith('rkcs_test_'):
       sys.exit('perfil sem chave de sandbox (rkcs_test_); o sandbox foi criado?')
   pathlib.Path('.env.contract').write_text('STRIPE_SECRET_KEY=' + chave + '\n')
   print('.env.contract gravado; expira em', perfil.get('sandbox_expires_at'))
   PYEOF
   git check-ignore -v .env.contract
   ```

   O `git check-ignore` tem de citar a regra `.env.*` do `.gitignore`.

3. **Rodar o contrato:** `npm run test:contract`. O resultado do Bloco 9c foi 39 verdes, 0 vermelhos e 3 pulados (as três capacidades que a API real não oferece sob comando).

O sandbox expira em 7 dias. Depois disso, repita os passos 1 e 2.

## Dinheiro é sempre centavo inteiro

`src/domain/money.ts` é a única representação monetária do serviço. `toCents()` rejeita qualquer valor que não caiba exatamente em duas casas decimais, inclusive float já corrompido (`0.1 + 0.2`) e notação científica. Nunca arredonda.

Motivo: `Math.round(1.005 * 100)` devolve 100, não 101, porque `1.005 * 100` é `100.4999...` em binário. E todo gateway de pagamento trabalha em centavos inteiros.

## A porta do provedor

`providers/payment-provider.port.ts` usa o vocabulário do domínio, não o do provedor. O adapter é o único lugar que conhece o provedor real (camada anticorrupção). O Fake e o adapter da Stripe cumprem a mesma suíte de contrato (`tests/unit/providers/payment-provider.contract.ts`), e é isso que garante que trocar de provedor não muda a lógica de negócio.

Três regras que a porta impõe:

- **O cartão nunca passa por este serviço.** `createCharge` recebe `paymentMethodToken`, gerado no navegador pelo próprio provedor. Nunca PAN, CVV ou validade.
- **Recusa de cartão é resultado, não exceção.** `state: 'DECLINED'` com `declineCode`. Só falha técnica lança, e o erro carrega `retryable` como dado.
- **Duas camadas de idempotência.** A nossa (`Idempotency-Key` HTTP) protege o banco; a do provedor protege o dinheiro, porque, se a chamada der timeout e for retentada, a primeira pode ter chegado.

## Camadas

src/
|-- domain/ dinheiro, estados do pagamento, reembolso, erros de domínio
|-- providers/ a porta, o adapter Fake e o adapter da Stripe (stripe.provider,
| stripe.erros, stripe.mapeamento)
|-- services/ payment.service (cobrança e reembolso) e webhook.service
|-- events/ outbox, relay, publisher e topologia do exchange payments
|-- jobs/ reconciliação, quarentena do inbox, expiração e o runtime
|-- clients/ order.client (GET /orders/:id com timeout)
|-- routes/, controllers/, middlewares/
|-- config/ env.ts (loadConfig puro e testável), banco e erro sanitizado
|-- composition.ts monta as dependências
|-- bootstrap.ts ordem: config -> conexão -> listen (testada)
`-- server.ts único ponto do serviço com process.exit


## Invariantes no banco

As migrations criam CHECK constraints e chaves estrangeiras com `Restrict`. As centrais:

| Constraint | Regra |
|---|---|
| `payment_refunded_dentro_do_capturado` | `0 <= refunded <= captured` |
| `payment_captured_dentro_do_total` | `0 <= captured <= amount` |
| `payment_currency_suportada` | `currency = 'BRL'` |
| `idempotency_completed_exige_pagamento` | `COMPLETED` exige `paymentId` |

Constraint é rede de segurança, não mecanismo primário: o mecanismo é o compare-and-swap na aplicação. Os nomes explícitos fazem a mensagem de erro dizer o que foi violado sem consulta ao schema.

## Testes

| Comando | O que faz | Quando usar |
|---|---|---|
| `npm test` | typecheck + unitários | padrão seguro, antes de commit |
| `npm run test:fast` | só os unitários, sem typecheck | loop interno |
| `npm run typecheck` | `tsc --noEmit` cobrindo `src/` e `tests/` | só os erros de tipo |
| `npm run verify` | `test` + `build` | gate completo, sem depender de banco |
| `npm run test:integration` | integração contra banco isolado | exige Docker |
| `npm run verify:integration` | typecheck + integração | gate de integração |
| `npm run test:contract` | contrato contra a Stripe em sandbox | ver a seção do sandbox |

Medição do Bloco 10a: 892 unitários, 172 de integração e 39 de contrato (mais 3 pulados).

O Jest roda com `diagnostics: false`: transpila sem typecheck, o que deixou a suíte cerca de 3,4 vezes mais rápida. O typecheck não desapareceu; virou um passo próprio, que o `npm test` executa antes dos testes. A decisão está em [`docs/decisoes-tecnicas.md`](../../docs/decisoes-tecnicas.md).

### Pré-requisitos da suíte de integração

1. `cp .env.test.example .env.test` (mantenha `ALLOW_TEST_DB_RESET=true`).
2. Criar o banco: `docker exec ecommerce-postgres psql -U <usuario> -c "CREATE DATABASE payment_test_db;"`.
3. Aplicar as migrations no banco de teste: `npm run migrate:test`.
4. `npm run test:integration`.

### A guarda de banco de teste

Os testes de integração executam `deleteMany()`. `tests/helpers/testDbGuard.ts` aborta a suíte se qualquer uma das quatro barreiras falhar: nome exato do banco lido do `pathname` da URL; `NODE_ENV=test`; `ALLOW_TEST_DB_RESET=true`; e host local, salvo `ALLOW_REMOTE_TEST_DB=true`. A guarda roda no setup da suíte e de novo no `beforeAll` do arquivo destrutivo.

## Limites conhecidos

Os que bloqueiam produção estão em [`docs/TECH_DEBT.md`](../../docs/TECH_DEBT.md), seção "Precondições de produção": reconciliação de reembolso sem id do provedor, claim de idempotência órfã, versão de API explícita no endpoint de webhook e sanitização de log. Até lá, a regra operacional é reembolsar só pelo endpoint, nunca pelo Dashboard da Stripe.
