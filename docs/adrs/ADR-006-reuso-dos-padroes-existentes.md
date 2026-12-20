---
status: Aceito
date: 2026-12-20
deciders: Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma), Sofia (Segurança)
tracker: docs/TRACKER.md
---

# ADR-006: Reuso máximo dos padrões existentes do projeto

## Status

Aceito

## Contexto e Problema

- **ADR-006-CTX-01** A codebase organiza cada domínio em `src/modules/<dominio>` com controller, service, repository, routes e schemas (ex.: `src/modules/orders/`).
- **ADR-006-CTX-02** Já existem: `AppError` (`src/shared/errors/app-error.ts`) e subclasses com códigos como `INSUFFICIENT_STOCK` e `INVALID_STATUS_TRANSITION` (`src/shared/errors/http-errors.ts`); logger Pino (`src/shared/logger/index.ts`); error middleware centralizado que trata `AppError`, `ZodError` e erros do Prisma (`src/middlewares/error.middleware.ts`); `requireRole` (`src/middlewares/auth.middleware.ts`); IDs UUID em todos os modelos (`prisma/schema.prisma`).
- **ADR-006-CTX-03** `OrderService.changeStatus` precisa enfileirar o evento na transação atual ([ADR-001](ADR-001-outbox-no-mysql.md)).

Como encaixar a feature de webhooks na arquitetura existente?

## Fatores de Decisão

- Consistência com a codebase.
- Menor curva de aprendizado e revisão.
- Baixo acoplamento entre os módulos `orders` e `webhooks`.

## Alternativas Consideradas

- **ADR-006-ALT-01** Injetar o repository inteiro de webhooks no `OrderService`.
- **ADR-006-ALT-02** Estrutura, logger e tratamento de erros próprios para o módulo de webhooks.
- Reuso dos padrões e função `publishWebhookEvent(tx, …)` (escolhida).

## Decisão

**ADR-006** Webhooks é um **módulo igual aos outros**, reaproveitando ao máximo o que já existe:

- **ADR-006-DEC-01** Pasta `src/modules/webhooks` com controller, service, repository, routes e schemas Zod. A lógica de processamento do worker fica no módulo (`webhook.worker.ts` ou `webhook.processor.ts`), e a entry-point em `src/worker.ts`.
- **ADR-006-DEC-02** Erros como subclasses de `AppError`, com códigos prefixados por **`WEBHOOK_`** (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`), tratados sem mudanças pelo error middleware.
- **ADR-006-DEC-03** Logs via Pino; nenhuma biblioteca nova de logging.
- **ADR-006-DEC-04** Integração com pedidos via função **`publishWebhookEvent(tx, order, fromStatus, toStatus)`**, que recebe o client da transação corrente e é chamada por `changeStatus`.
- **ADR-006-DEC-05** Replay da DLQ protegido com o `requireRole('ADMIN')` existente; o CRUD de configuração exige apenas autenticação.
- **ADR-006-DEC-06** IDs das novas tabelas em UUID, como no resto do schema.

## Consequências

### Positivas
- **ADR-006-CONS-01** O time já conhece todos os padrões; a revisão fica focada na regra de negócio.
- **ADR-006-CONS-02** Erros do módulo saem no mesmo formato HTTP sem tocar no error middleware.
- **ADR-006-CONS-03** `OrderService` depende só de uma função que recebe `tx`, não do repository inteiro.

### Negativas
- **ADR-006-CONS-04** O módulo `orders` passa a importar algo de `webhooks`, criando acoplamento entre domínios.
- **ADR-006-CONS-05** Padrões feitos para HTTP request/response (ex.: error middleware) não cobrem o worker; ele precisa de tratamento de erro próprio, mas usando Pino.

### Trade-off explícito
- **ADR-006-TRD-01** Priorizamos consistência e velocidade de entrega sobre liberdade de desenho específica para o módulo, aceitando um acoplamento pequeno e explícito de `orders` com `webhooks`.

## Prós e Contras das Alternativas

### Injetar repository (ADR-006-ALT-01)
- Bom: padrão OO familiar.
- Ruim: expõe ao `OrderService` mais do que ele precisa; uma função pura recebendo `tx` basta.

### Estrutura própria (ADR-006-ALT-02)
- Bom: liberdade de desenho.
- Ruim: inconsistência e duplicação de logger e tratamento de erros; mais revisão.

## Referências

- `src/modules/orders/order.service.ts`, `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/shared/logger/index.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/auth.middleware.ts`, `prisma/schema.prisma`
- [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md)
