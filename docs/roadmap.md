# Roadmap — Retrospectiva de 2026 e Cronograma

Atualizado em 2026-12-09: Fase 5 concluída e data de compromisso definida (seção 2.5). Metade das dez fases está concluída.

## 1. Retrospectiva de 2026

### 1.1 Números do ano

Medidos no repositório, até o merge do PR #80 (`8192403`):

| Indicador | Valor |
|---|---|
| Início | 2026-05-24 |
| Commits | 550 |
| Pull requests mergeados | 80 |
| Serviços com código | 7 |
| Testes automatizados | 1.383 unitários, 298 de integração, 31 e2e, 39 de contrato |

Commits por mês:

| Mês | Commits |
|---|---|
| maio (desde o dia 24) | 3 |
| junho | 82 |
| julho | 107 |
| agosto | 210 |
| setembro | 106 |
| outubro | 25 |
| novembro | 12 |
| dezembro (até o dia 8) | 5 |

### 1.2 Planejado contra realizado

As datas reais são as dos PDFs de revisão de cada fase.

| Fase | Plano | Real | Razão real/plano |
|---|---|---|---|
| 1 e 2 | 5 semanas | 2,3 semanas (até 2026-06-09) | 0,5 |
| 3 | 2 semanas | 3,9 semanas (até 2026-07-06) | 1,9 |
| 4 | 3 semanas | 4,3 semanas (até 2026-08-05) | 1,4 |
| **1 a 4** | **10 semanas** | **10,4 semanas** | **1,04** |
| 5 | 2 semanas | cerca de 18 semanas (desde 2026-08-05) | cerca de 9 |

### 1.3 O que os números dizem

- **As Fases 1 a 4 saíram no prazo somado.** O atraso das Fases 3 e 4 foi compensado pela velocidade das Fases 1 e 2.
- **A Fase 5 levou nove vezes o planejado, e o motivo é escopo, não ritmo.** O plano previa integração em sandbox, webhook e atualização do pedido. O que foi construído inclui, além disso: idempotência em duas camadas, outbox e inbox transacionais, reconciliação de tentativas presas, quarentena de webhooks, expiração com compensação da saga, reembolso com evento próprio, CI, uma bateria de testes de concorrência e um adapter real validado por suíte de contrato contra a API da Stripe. Cada um desses itens nasceu de um defeito concreto encontrado em review ou em sabotagem de teste.
- **Outubro e novembro tiveram pouca atividade** (25 e 12 commits, contra 106 a 210 nos meses anteriores). Esse é o maior risco do cronograma abaixo: ele assume ritmo constante.

### 1.4 O que foi aprendido

O detalhamento técnico de cada fase está nos PDFs de revisão. As lições de método que valem para as próximas fases:

- Verificar antes de afirmar em artefato durável: commit, README, TECH_DEBT e descrição de PR só levam fato que um comando comprovou.
- Um teste só prova o mecanismo que ele nomeia se a sabotagem desse mecanismo o derrubar.
- Um contrato validado contra uma única implementação codifica os acidentes dela; o adapter real da Stripe refutou uma suposição que o Fake confirmava.
- Escopo cresce por defeito encontrado, não por plano. Estimar fase sem considerar as dívidas que ela herda subestima a fase.

## 2. Cronograma

### 2.1 Premissas

- **Disponibilidade:** 10 horas por semana (2 horas por dia, 5 dias por semana).
- **Equivalência (suposição):** uma "semana" do plano original vale cerca de 10 horas. Não há registro de horas de 2026 que permita verificar isso.
- **Dívida herdada:** as Fases 7 e 10 recebem a maior parte do [`TECH_DEBT`](TECH_DEBT.md). Por isso as estimativas delas são as que mais se afastam do plano original.
- **Manutenção antes da Fase 6:** os itens M1 a M9 do TECH_DEBT, um PR por item.
- **Pausas não estão incluídas:** cada semana parada (férias, provas) adia todas as datas em uma semana.

### 2.2 Estimativa por etapa (semanas)

| Etapa | Plano original | Otimista | Base | Conservador |
|---|---|---|---|---|
| Fechamento da Fase 5 | — | 2 | 3 | 4 |
| Manutenção M1 a M9 | — | 3 | 4 | 6 |
| Fase 6 — Notificações | 1 | 2 | 3 | 4 |
| Fase 7 — Gateway, segurança e infraestrutura | 1 | 4 | 6 | 8 |
| Fase 8 — Frontend e user-service | 4 | 6 | 8 | 12 |
| Fase 9 — Painel administrativo | 2 | 2 | 3 | 4 |
| Fase 10 — CI/CD, observabilidade e documentação | 2 | 4 | 5 | 7 |
| **Total** | **10** | **23** | **32** | **45** |

### 2.3 Datas de término (a partir de 2026-12-07)

| Etapa | Otimista | Base | Conservador |
|---|---|---|---|
| Fechamento da Fase 5 | 2026-12-21 | 2026-12-28 | 2027-01-04 |
| Manutenção | 2027-01-11 | 2027-01-25 | 2027-02-15 |
| Fase 6 | 2027-01-25 | 2027-02-15 | 2027-03-15 |
| Fase 7 | 2027-02-22 | 2027-03-29 | 2027-05-10 |
| Fase 8 | 2027-04-05 | 2027-05-24 | 2027-08-02 |
| Fase 9 | 2027-04-19 | 2027-06-14 | 2027-08-30 |
| **Fase 10 (conclusão)** | **2027-05-17** | **2027-07-19** | **2027-10-18** |

Estas datas não descontam pausas. O calendário que vale é o da seção 2.5.

O cenário conservador não é pessimismo: é o que acontece se só a Fase 8, a de maior incerteza por envolver uma stack nova (React), repetir metade do crescimento de escopo da Fase 5.

### 2.4 Regra de recalibração

Ao fim de cada fase, compara-se a duração real com a do cenário base:

- até 1,5 vez o base: as datas seguintes são mantidas;
- acima de 1,5 vez: as fases restantes são reestimadas com a razão medida, e este documento é atualizado no PR de fechamento da fase.

### 2.5 Calendário e data de compromisso

Definidos em 2026-12-09, no fechamento da Fase 5, que levou 1 semana das 3 estimadas.

Pausas descontadas:

- fim de ano: semanas de 2026-12-21 e 2026-12-28;
- provas da faculdade: semanas de 2027-04-19 e 2027-06-21. As semanas exatas são **suposição** até o calendário acadêmico ser publicado; trocar a semana desloca os marcos vizinhos, não a data final.

| Etapa | Início | Marco (fim) |
|---|---|---|
| Manutenção M1 a M9 | 2026-12-14 | 2027-01-22 |
| Fase 6 — Notificações | 2027-01-25 | 2027-02-12 |
| Fase 7 — Gateway, segurança e infraestrutura | 2027-02-15 | 2027-03-26 |
| Fase 8 — Frontend e user-service | 2027-03-29 | 2027-05-28 |
| Fase 9 — Painel administrativo | 2027-05-31 | 2027-06-18 |
| Fase 10 — CI/CD, observabilidade e documentação | 2027-06-28 | 2027-07-30 |

**Conclusão prevista (cenário base): 30 de julho de 2027.**

**Data de compromisso: sexta-feira, 27 de agosto de 2027.** São quatro semanas de folga sobre o último marco, o suficiente para a Fase 8 crescer 50% sem mover a data.

Regras:

- cada fase fecha com o seu PR de revisão, que compara a data real com o marco desta tabela;
- atraso acumulado de até quatro semanas é absorvido pela folga, e a data de compromisso não muda;
- atraso acumulado acima de quatro semanas obriga a replanejar as fases restantes e a atualizar este documento no mesmo PR, com o motivo;
- pausa não prevista desloca os marcos seguintes pelo mesmo número de semanas e consome a folga.

## 3. Escopo restante por fase

| Fase | Escopo principal |
|---|---|
| 6 | E-mail real no notification-service (Nodemailer e templates), com efeito e claim atômicos; separação da DLQ |
| 7 | Nginx como gateway, Dockerfiles e serviços no compose, readiness, autenticação entre serviços, HTTPS, CORS e rate limit global; dívidas da seção Fase 7 do TECH_DEBT |
| 8 | Frontend web (React, Vite, Tailwind, Zustand) e user-service |
| 9 | Painel administrativo para `ADMIN` e `SELLER` |
| 10 | Pipeline completo de CI/CD, compose de produção, Prometheus e Grafana, OpenAPI, reconciliações pendentes e documentação final |
