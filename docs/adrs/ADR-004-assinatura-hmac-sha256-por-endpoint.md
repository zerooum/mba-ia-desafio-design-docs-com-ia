---
status: Aceito
date: 2026-12-20
deciders: Sofia (Segurança), Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (Produto)
tracker: docs/TRACKER.md
---

# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h

## Status

Aceito

## Contexto e Problema

- **ADR-004-CTX-01** Webhooks são outbound: eventos com dados de pedidos saem da nossa infraestrutura para endpoints dos clientes.
- **ADR-004-CTX-02** O cliente precisa validar que a requisição veio de nós e que o payload não foi adulterado.
- **ADR-004-CTX-03** Já houve cliente que vazou secret em log da própria aplicação.

Como autenticar o envio e limitar o impacto de vazamento de secret?

## Fatores de Decisão

- Padrão de mercado com bibliotecas disponíveis para os clientes.
- Isolar o raio de impacto de um vazamento.
- Permitir troca de secret sem downtime para o cliente.

## Alternativas Consideradas

- **ADR-004-ALT-01** Secret global única da plataforma.
- Secret por endpoint, com rotação (escolhida).

## Decisão

**ADR-004** Assinar o corpo do request com **HMAC-SHA256** e enviar a assinatura no header **`X-Signature`**.

- **ADR-004-DEC-01** Cada endpoint de webhook tem **secret única**, armazenada na configuração junto de URL, `customer_id` e estado ativo.
- **ADR-004-DEC-02** A secret é **gerada pela plataforma** e devolvida ao cliente na criação do webhook.
- **ADR-004-DEC-03** A secret é **rotacionável via API**. Após a rotação, a antiga continua válida por **24 h** em paralelo e depois é invalidada.

## Consequências

### Positivas
- **ADR-004-CONS-01** Vazamento de uma secret afeta um único endpoint.
- **ADR-004-CONS-02** HMAC-SHA256 é suportado por qualquer cliente sério; integração simples.
- **ADR-004-CONS-03** A rotação com grace period permite ao cliente migrar sem perder eventos.

### Negativas
- **ADR-004-CONS-04** Durante o grace period o sistema gerencia duas secrets válidas por endpoint, o que adiciona complexidade de modelo e de assinatura.
- **ADR-004-CONS-05** Secrets armazenadas no nosso banco exigem cuidado na geração e no armazenamento: revisão de segurança dedicada (≥ 2 dias úteis) antes do deploy.

### Trade-off explícito
- **ADR-004-TRD-01** Aceitamos mais complexidade de gestão de secrets (uma por endpoint, mais rotação) em troca de isolamento de vazamentos e rotação sem downtime.

## Prós e Contras das Alternativas

### Secret global (ADR-004-ALT-01)
- Bom: trivial de implementar.
- Ruim: "se vaza uma, vaza tudo", e rotacionar afetaria todos os clientes ao mesmo tempo.

## Referências

- [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](ADR-006-reuso-dos-padroes-existentes.md)
