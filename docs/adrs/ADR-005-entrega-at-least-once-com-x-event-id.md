---
status: Aceito
date: 2026-12-20
deciders: Diego (Plataforma), Larissa (Tech Lead), Sofia (Segurança), Marcos (Produto)
tracker: docs/TRACKER.md
---

# ADR-005: Garantia de entrega at-least-once com idempotência via X-Event-Id

## Status

Aceito

## Contexto e Problema

- **ADR-005-CTX-01** Com outbox, worker e retries ([ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md)), um evento pode ser reenviado, por exemplo por timeout depois que o cliente já processou.

Qual garantia de entrega oferecemos e como o cliente lida com duplicatas?

## Fatores de Decisão

- Simplicidade de implementação.
- Alinhamento com o padrão de mercado.
- Capacidade de o cliente deduplicar.

## Alternativas Consideradas

- **ADR-005-ALT-01** Exactly-once.
- At-least-once com identificador de evento (escolhida).

## Decisão

**ADR-005** Garantia **at-least-once**. Cada evento recebe um **UUID gerado quando entra na outbox**, enviado no header **`X-Event-Id`**. O cliente deduplica pelo `event_id` do lado dele.

- **ADR-005-DEC-01** O comportamento de duplicatas e a deduplicação são documentados com destaque no portal do desenvolvedor.

## Consequências

### Positivas
- **ADR-005-CONS-01** Implementação simples, sem coordenação entre os dois lados; é o mesmo modelo de Stripe e GitHub.
- **ADR-005-CONS-02** Combina com retries agressivos sem risco de perder eventos.

### Negativas
- **ADR-005-CONS-03** Transfere ao cliente a responsabilidade de deduplicar.
- **ADR-005-CONS-04** Clientes que não implementarem dedup podem processar o mesmo evento duas vezes.

### Trade-off explícito
- **ADR-005-TRD-01** Trocamos a conveniência de exactly-once pela simplicidade de at-least-once, transferindo a idempotência para o consumidor. Resolve ~99% dos casos.

## Prós e Contras das Alternativas

### Exactly-once (ADR-005-ALT-01)
- Bom: cliente não precisa deduplicar.
- Ruim: exige coordenação dos dois lados; complexidade muito maior.

## Referências

- [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-backoff-exponencial-e-dlq.md), [ADR-007](ADR-007-snapshot-do-payload-na-insercao.md)
