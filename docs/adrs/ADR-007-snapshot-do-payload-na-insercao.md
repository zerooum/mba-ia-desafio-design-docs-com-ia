---
status: Aceito
date: 2026-12-20
deciders: Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
tracker: docs/TRACKER.md
---

# ADR-007: Payload renderizado (snapshot) no momento da inserção na outbox

## Status

Aceito

## Contexto e Problema

- **ADR-007-CTX-01** O evento pode ficar horas na outbox por causa de retries ([ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md)), e o pedido pode mudar nesse meio-tempo.
- **ADR-007-CTX-02** O payload é enxuto: `event_id`, `event_type`, timestamp, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos como `total_cents`, sem items.

A outbox guarda o payload pronto ou só a referência ao pedido?

## Fatores de Decisão

- O evento deve refletir o estado do pedido no momento da transição.
- Retries devem reenviar exatamente o mesmo conteúdo.

## Alternativas Consideradas

- **ADR-007-ALT-01** Guardar só `order_id` e renderizar o payload na hora do envio.
- Snapshot na inserção (escolhida).

## Decisão

**ADR-007** O payload é **renderizado e persistido na inserção** na outbox, dentro da transação de `changeStatus`. O worker envia o conteúdo armazenado sem consultar o pedido.

## Consequências

### Positivas
- **ADR-007-CONS-01** O evento é fiel ao momento da mudança de status; não há caso "esquisito" de payload com estado posterior.
- **ADR-007-CONS-02** Retries e replays da DLQ reenviam o mesmo corpo, coerente com o `X-Event-Id` ([ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)).
- **ADR-007-CONS-03** O worker não precisa ler `orders`, o que dá menos queries e menos acoplamento.

### Negativas
- **ADR-007-CONS-04** Mais armazenamento por linha da outbox (JSON completo).
- **ADR-007-CONS-05** Mudança no formato do payload não afeta eventos já enfileirados, que saem no formato antigo.

### Trade-off explícito
- **ADR-007-TRD-01** Trocamos espaço em disco e frescor dos dados por fidelidade histórica e reenvios determinísticos. Quem quiser o estado atual consulta `GET /orders/:id`.

## Prós e Contras das Alternativas

### Renderizar no envio (ADR-007-ALT-01)
- Bom: linha menor; sempre o formato atual.
- Ruim: o payload pode refletir um estado posterior à transição notificada; leitura extra de `orders` por envio.

## Referências

- `src/modules/orders/order.service.ts` (`changeStatus`)
- [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)
