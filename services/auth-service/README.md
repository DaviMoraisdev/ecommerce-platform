# auth-service

Serviço de autenticação e autorização da plataforma (Fase 2). Emite os tokens JWT que os demais serviços validam com o mesmo `JWT_SECRET`.

## Responsabilidades

- Cadastro e login, com senha protegida por bcrypt.
- Emissão de access token (JWT de curta duração) e refresh token, este persistido no registro do usuário.
- Papéis `ADMIN`, `SELLER` e `BUYER`, carregados no payload do token.
- Rate limiting global e um limite mais rígido no login.

## Stack

Node.js 22, Express, TypeScript, PostgreSQL via Prisma, `jsonwebtoken`, `bcrypt`, `helmet` e `express-rate-limit`.

## Endpoints

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/health` | público | liveness |
| POST | `/auth/register` | público | cria o usuário |
| POST | `/auth/login` | público, 5 tentativas por IP a cada 15 min | devolve access e refresh token |
| POST | `/auth/refresh` | refresh token válido | emite novo access token |
| GET | `/auth/me` | autenticado | dados do usuário do token |
| GET | `/auth/admin/users` | `ADMIN` | lista os usuários |

Todas as rotas passam pelo limite global de 100 requisições por IP a cada 15 minutos.

## Como rodar

1. Na raiz: `docker compose up -d postgres`.
2. `cp .env.example .env` e preencha as variáveis. `JWT_SECRET` não tem valor padrão de propósito; gere com `openssl rand -hex 32` e use o mesmo valor nos serviços que validam token.
3. `npm install && npx prisma migrate deploy`.
4. Opcional: `npm run seed` cria o usuário administrador a partir de `ADMIN_EMAIL`, `ADMIN_NAME` e `ADMIN_PASSWORD`.
5. `npm run dev`. A porta vem de `AUTH_PORT` (3001 no exemplo).

## Testes

| Comando | O que faz |
|---|---|
| `npm test` | typecheck + testes unitários (padrão seguro) |
| `npm run test:fast` | só os unitários, sem typecheck |
| `npm run verify` | `test` + `build` |

17 testes unitários em 4 suítes (medição do Bloco 10a da Fase 5).

## Limites conhecidos

Registrados em [`docs/TECH_DEBT.md`](../../docs/TECH_DEBT.md):

- é o único serviço com JWT sem validação de ambiente no boot (Fase 7, Segurança);
- `jwt.verify` sem `issuer` e `audience` explícitos (Fase 7, Segurança);
- `/auth/admin/users` sem paginação (Fase 7, Segurança);
- é o serviço menos testado do repositório (Manutenção, M3).
