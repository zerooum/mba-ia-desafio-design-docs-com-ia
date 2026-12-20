---
status: Aceito
date: 2026-12-20
deciders: Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
tracker: docs/TRACKER.md
---

# ADR-001: Padrão Outbox no MySQL, atômico com a mudança de status

## Status

Aceito

## Contexto e Problema

- **ADR-001-CTX-01** Clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) fazem polling em `GET /orders` e pedem notificação "em tempo real" (< 10 s) quando o status de um pedido muda.
- **ADR-001-CTX-02** A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de um `prisma.$transaction` que já atualiza `orders`, insere em `order_status_history` e mexe no estoque dos produtos.
- **ADR-001-CTX-03** Precisamos garantir que **todo** status commitado gere um evento de webhook e que nenhum evento seja emitido para uma mudança que sofreu rollback.

Como registrar o evento de webhook de forma consistente com a mudança de status, sem acoplar a latência/disponibilidade do cliente à transação de pedidos?

## Fatores de Decisão

- Consistência entre status do pedido e evento emitido.
- Não degradar a transação de `changeStatus` com I/O externo.
- Time pequeno: evitar nova infraestrutura.

## Alternativas Consideradas

- **ADR-001-ALT-01** Disparo HTTP síncrono dentro de `changeStatus`.
- **ADR-001-ALT-02** Fila externa (Redis Streams / Redis Cluster).
- Outbox na tabela `webhook_outbox` do MySQL existente (escolhida).

## Decisão

**ADR-001** Adotar o padrão **Transactional Outbox no MySQL**: dentro da mesma transação de `changeStatus`, inserir uma linha em `webhook_outbox` com o evento. Um worker separado (ver [ADR-002](ADR-002-worker-separado-em-polling.md)) lê a tabela e faz as chamadas HTTP.

- **ADR-001-DEC-01** Se a inserção na outbox falhar, a transação inteira faz rollback: não existe status alterado sem evento.
- **ADR-001-DEC-02** A tabela tem índices em `status` (pendente, processando, falhou, entregue) e `created_at`; o worker lê pendentes em batch pequeno.

## Consequências

### Positivas
- **ADR-001-CONS-01** Atomicidade: commit registra o evento, rollback o descarta. Sem inconsistência.
- **ADR-001-CONS-02** Nenhuma infraestrutura nova: reaproveita MySQL e Prisma já existentes.
- **ADR-001-CONS-03** Cliente lento ou fora do ar não trava a mudança de status de outros pedidos.

### Negativas
- **ADR-001-CONS-04** A tabela cresce continuamente; arquivamento de linhas entregues (~30 dias) fica fora do escopo desta feature.
- **ADR-001-CONS-05** A transação de `changeStatus` ganha um INSERT extra e a latência mínima de entrega passa a depender do intervalo de polling.

### Trade-off explícito
- **ADR-001-TRD-01** Trocamos latência e throughput de um broker dedicado por consistência transacional e simplicidade operacional, aceitáveis para o requisito de < 10 s e para o tamanho do time.

## Prós e Contras das Alternativas

### Síncrono no service (ADR-001-ALT-01)
- Bom: latência mínima, sem componente extra.
- Ruim: HTTP dentro da transação já pesada; cliente lento trava outros pedidos; cliente fora do ar obrigaria rollback da mudança de status, o que é inaceitável.

### Redis Streams (ADR-001-ALT-02)
- Bom: reatividade e escala.
- Ruim: nova infraestrutura para um time pequeno ("overengineering"); escrita dual (MySQL + Redis) reintroduz o risco de inconsistência.

## Questões em aberto

- **ADR-001-Q-01** Na reunião, a transação foi descrita como "decrementa stock_quantity" em toda mudança; no código, débito e reposição de estoque são condicionais (`shouldDebitStock` / `shouldReplenishStock`). Não altera a decisão, mas o FDD deve descrever o fluxo conforme o código.

## Referências

- `src/modules/orders/order.service.ts` (`changeStatus`)
- `prisma/schema.prisma`
- [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](ADR-006-reuso-dos-padroes-existentes.md), [ADR-008](ADR-008-filtro-de-eventos-na-insercao-da-outbox.md)
