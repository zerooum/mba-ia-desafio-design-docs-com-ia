---
status: Aceito
date: 2026-12-20
deciders: Bruno (Pedidos), Diego (Plataforma), Marcos (Produto)
tracker: docs/TRACKER.md
---

# ADR-008: Filtro de eventos por status aplicado na inserção da outbox

## Status

Aceito

## Contexto e Problema

- **ADR-008-CTX-01** Cada webhook cadastrado define uma lista de status de interesse (ex.: só `SHIPPED` e `DELIVERED`).

Em que ponto aplicar o filtro: ao gravar na outbox ou ao enviar?

## Fatores de Decisão

- Volume da tabela de outbox.
- Trabalho desnecessário do worker.

## Alternativas Consideradas

- **ADR-008-ALT-01** Inserir todo evento e filtrar na hora do envio.
- Filtrar na inserção (escolhida).

## Decisão

**ADR-008** O filtro é aplicado **na inserção**: em `publishWebhookEvent`, só é gravado evento para webhooks do customer que escutam o `to_status`. Se nenhum webhook do customer quer aquele status, **nada é inserido**.

## Consequências

### Positivas
- **ADR-008-CONS-01** Economiza linhas na outbox e ciclos do worker.

### Negativas
- **ADR-008-CONS-02** Consulta extra à configuração de webhooks dentro da transação de `changeStatus`.
- **ADR-008-CONS-03** Alterar o filtro de um webhook não afeta eventos já descartados ou já enfileirados.

### Trade-off explícito
- **ADR-008-TRD-01** Aceitamos uma leitura a mais na transação de pedidos para evitar gravar e processar eventos que ninguém vai receber.

## Prós e Contras das Alternativas

### Filtrar no envio (ADR-008-ALT-01)
- Bom: transação de pedidos não consulta configuração de webhooks; o filtro vale com o valor mais recente.
- Ruim: a outbox enche de eventos inúteis; o worker gasta ciclos descartando.

## Referências

- `src/modules/orders/order.service.ts` (`changeStatus`)
- [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-006](ADR-006-reuso-dos-padroes-existentes.md)
