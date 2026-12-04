# Relatório de testes — fechamento da Fase 5

Data da execução: 2026-12-04. Base: `main` em `cff4ab1` (merge do PR #78).
Ambiente: WSL2 (Ubuntu) com Node 22 via nvm e cerca de 3,7 GiB de memória;
infraestrutura pelo `docker-compose.yml` do repositório (PostgreSQL, MongoDB,
Redis e RabbitMQ).

Este relatório registra o que **passa hoje**, para que o README, a documentação
e o PDF da fase descrevam o estado real do projeto, e não o de execuções
anteriores.

## 1. Escopo e método

Quatro níveis, nesta ordem: unitário com typecheck e build nos sete serviços
com código; integração nos três que têm suíte; e2e contra o stack inteiro de
pé; e a suíte de contrato contra o sandbox real da Stripe.

Regra de escopo do Bloco 10: falha que quebra um fluxo que a fase diz entregar
é corrigida no próprio bloco; qualquer outra vira entrada no `TECH_DEBT.md`
com destino. Nenhuma falha bloqueante apareceu, então nada foi corrigido nesta
etapa.

## 2. Resultados

### 2.1 Unitário, typecheck e build

| Serviço | Testes | Resultado |
|---|---|---|
| payment-service | 892 | verde |
| order-service | 179 | verde |
| product-service | 98 | verde |
| inventory-service | 81 | verde |
| cart-service | 77 | verde |
| notification-service | 39 | verde |
| auth-service | 17 | verde |
| **Total** | **1.383** | **verde** |

Comando: `npm run verify` em cada serviço (typecheck, testes e build). É a
primeira execução da fase em que os sete serviços foram verificados na mesma
rodada. O `user-service` não tem código; está planejado para a Fase 8.

### 2.2 Integração

| Serviço | Testes | Resultado |
|---|---|---|
| payment-service | 172 | verde |
| order-service | 68 | verde |
| inventory-service | 58 | verde |
| **Total** | **298** | **verde** |

Comando: `npm run verify:integration`, contra PostgreSQL real.

### 2.3 E2E

**6 suítes, 31 testes, verde, em 76 segundos.** As suítes são `happy-path`,
`auth-journey`, `concurrency`, `notification`, `payment` e `config`.

Como o stack foi levantado:

- infraestrutura com `docker compose up -d` e `npx prisma migrate deploy` nos
  bancos de **desenvolvimento** de auth, inventory, order e payment (o `/health`
  confere só a conexão, não a existência das tabelas);
- cada serviço com `node --env-file=.env dist/server.js`, a partir do build. O
  `ts-node-dev` de sete serviços simultâneos não cabe com folga na memória
  disponível;
- portas 3001, 3003, 3004, 3005, 3006 e 3007 respondendo 200 no `/health`, e o
  worker de notificação vivo e consumindo eventos;
- encerramento com SIGTERM, que aciona o shutdown gracioso, e conferência de que
  nenhum processo ficou para trás.

**Conferência de configuração sem expor segredo.** O e2e falha de forma confusa
(tudo vira 401) se o `JWT_SECRET` divergir entre o `e2e/.env` e os serviços.
Os valores foram comparados por **hash e tamanho**, nunca pelo valor: hashes
iguais com o mesmo tamanho significam valores iguais, e o tamanho evita que
arquivos com o segredo vazio pareçam iguais. Resultado: o mesmo `JWT_SECRET` no
e2e e em seis serviços; o segredo do webhook igual entre payment e e2e.

### 2.4 Contrato contra a Stripe

**39 verdes, 0 vermelhos, 3 pulados**, contra um sandbox criado no dia (válido
até 2026-12-11). O caso que lê um `charge.refunded` real do `events.list` e o
passa pelo `verifyWebhook` ficou verde. Os três pulados são as capacidades que
a API real não oferece sob comando: falha transiente, transição assíncrona e
resposta perdida.

## 3. Achados

### 3.1 Corrida de inicialização com o RabbitMQ — sem degradação permanente

Com o RabbitMQ recém-iniciado, os publishers do order e do payment só
conectaram na quinta tentativa do orçamento de cinco. Leitura do código: a
inicialização do publisher é chamada pelo relay **a cada ciclo**, dentro de um
`try/catch` ("broker fora: tenta no próximo ciclo"); se as cinco tentativas se
esgotarem, o ciclo seguinte recomeça. O consumidor de pagamentos do order se
reconecta sozinho (`agendarReconexao`). Os eventos aguardam no outbox, que é
durável. Conclusão: as mensagens de tentativa no boot são ruído de ordem de
inicialização, não risco.

Residual, para a Fase 7: o `/health` mede se o processo está **vivo**, não se
está **pronto**. Com o broker fora, ele continua respondendo 200 enquanto o
outbox acumula. Registrado no `TECH_DEBT.md`, junto do healthcheck no compose.

### 3.2 O fluxo do sandbox da Stripe tem uma armadilha

O sandbox anterior expirou em 2026-11-23. A primeira execução de
`stripe sandbox create` **não criou sandbox nenhum**: encontrou a sessão
vencida, imprimiu um aviso, limpou o perfil do CLI e saiu com **código 0**. O
código de saída do `create`, portanto, não serve como sinal de sucesso. O
próprio aviso sugeria `stripe sandboxes create`, no plural, e a segunda
execução criou o sandbox.

A chave foi lida do perfil do CLI com duas guardas — data de expiração
posterior ao dia e prefixo `rkcs_test_` —, e a suíte de contrato só roda se a
chave for escrita. Esse procedimento entra no README do payment-service.

### 3.3 Credencial vencida classificada corretamente

Uma execução intermediária rodou com a chave do sandbox vencido e produziu 37
falhas, todas `api_key_expired` (HTTP 401). O defeito foi do **procedimento**:
o contrato rodou sem que a escrita da chave nova tivesse sido confirmada. A
execução foi descartada e o procedimento passou a ser encadeado. Ela deixou uma
evidência útil: contra a API real, a taxonomia classificou a credencial vencida
como `ProviderAuthenticationError` — erro de configuração, não retentável — e a
mensagem não ecoou a chave.

### 3.4 Observações sem ação

- O `notification-service` não tem `JWT_SECRET`, e está certo: zero ocorrências
  no código, variável ausente do `.env` e do `.env.example`.
- O `dotenv` 17 imprime mensagens promocionais no log. Ruído, não defeito.
- O log de recusa do webhook apareceu em execução real com o formato do 9a-2:
  só código e tamanho (`ASSINATURA_INVALIDA`, 281 bytes), nunca o corpo.

## 4. Limites — o que estes testes não provam

- **O reembolso não tem e2e.** A flag `PAYMENT_REFUND_ENABLED` está desligada
  por desenho, e o fluxo é provado na integração (casos R1 a R24) e na suíte de
  contrato.
- **O e2e roda com o provedor fake.** A Stripe real é exercitada só pela suíte
  de contrato, e os eventos `payment_intent.*` não têm prova de payload real.
- **O stack é levantado à mão.** Os serviços não estão no compose, e o e2e e o
  contrato não rodam no CI. Destinos registrados no `TECH_DEBT.md` (Fase 7 e
  Fase 10).
- **O CI cobre dois serviços.** auth, cart, inventory, notification e product
  passam localmente, mas não são verificados a cada PR (item M1).
- **O auth-service tem 17 testes**, o menor número do repositório (item M3).

## 5. Como reproduzir

1. Unitário: `npm run verify` em cada diretório de `services/`.
2. Integração: `npm run verify:integration` em inventory, order e payment, com
   o PostgreSQL de pé.
3. E2E: infraestrutura e migrations como na seção 2.3; os sete serviços com
   `node --env-file=.env dist/server.js`; `npm test` em `e2e/`. O caso de
   expiração espera a janela real (cerca de 1 a 2 minutos).
4. Contrato: sandbox com `stripe sandboxes create --from-git --non-interactive`,
   **antes** de qualquer `stripe login`; chave do perfil do CLI para o
   `services/payment-service/.env.contract` (coberto pelo `.gitignore`); e
   `npm run test:contract`.

## 6. Conclusão

Os critérios "Funcionando" e "Testado" da Fase 5 estão atendidos com
evidência: 1.383 testes unitários, 298 de integração, 31 e2e e 39 de contrato,
todos verdes, sem falha bloqueante. Os limites da seção 4 estão registrados com
destino, e nenhum deles é um fluxo que a fase diga entregar.
