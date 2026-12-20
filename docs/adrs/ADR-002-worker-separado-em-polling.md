---
status: Aceito
date: 2026-12-20
deciders: Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (Produto)
tracker: docs/TRACKER.md
---

# ADR-002: Worker em processo separado com polling de 2 segundos

## Status

Aceito

## Contexto e Problema

- **ADR-002-CTX-01** Com a outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), alguém precisa ler os eventos pendentes e entregá-los.
- **ADR-002-CTX-02** O MySQL não tem um mecanismo nativo de notificação a processos externos (como `NOTIFY/LISTEN` do Postgres); triggers apenas executam SQL.
- **ADR-002-CTX-03** Hoje a única entry-point é a API (`src/server.ts`), que cria o `PrismaClient` via `src/config/database.ts`.

Como e onde o consumo da outbox deve rodar?

## Fatores de Decisão

- Requisito de latência < 10 s.
- Resiliência a reinícios da API.
- Simplicidade e reuso da stack.

## Alternativas Consideradas

- **ADR-002-ALT-01** Trigger no banco / mecanismo reativo para acordar o worker.
- **ADR-002-ALT-02** Worker rodando dentro do mesmo processo da API.
- Processo separado em polling (escolhida).

## Decisão

**ADR-002** O worker roda em **processo Node separado**, com nova entry-point `src/worker.ts` e script `npm run worker`, fazendo **polling a cada 2 segundos** dos eventos pendentes mais antigos.

- **ADR-002-DEC-01** Mesmo banco e mesma `DATABASE_URL`, mas **instância própria de `PrismaClient`**, porque o client é por processo.
- **ADR-002-DEC-02** Execução **single-worker**: eventos processados em ordem de `created_at`, o que dá ordenação implícita por `order_id`. Não há garantia de ordenação global.

## Consequências

### Positivas
- **ADR-002-CONS-01** Latência de pior caso ~2 s, dentro dos < 10 s pedidos.
- **ADR-002-CONS-02** Reinício ou deploy da API não derruba a entrega, e vice-versa.
- **ADR-002-CONS-03** Sem infraestrutura nova; mesma stack e mesmo banco.

### Negativas
- **ADR-002-CONS-04** Consultas periódicas ao banco mesmo sem eventos.
- **ADR-002-CONS-05** Limitação conhecida: escalar para múltiplos workers quebra a ordenação. Particionar por `order_id` ou usar lock pessimista fica para o futuro.
- **ADR-002-CONS-06** Mais um processo para operar e monitorar.

### Trade-off explícito
- **ADR-002-TRD-01** Aceitamos latência mínima de 2 s e um teto de throughput (single-worker) em troca de simplicidade e de ordenação por pedido sem coordenação.

## Prós e Contras das Alternativas

### Trigger / reativo (ADR-002-ALT-01)
- Bom: menor latência.
- Ruim: trigger MySQL não notifica processos externos; exigiria improviso (escrever em arquivo, chamar endpoint).

### Worker dentro da API (ADR-002-ALT-02)
- Bom: um processo a menos.
- Ruim: se a API reinicia, o worker morre junto; acopla carga de entrega à API.

## Referências

- `src/server.ts`, `src/config/database.ts`, `package.json` (scripts)
- [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md)
