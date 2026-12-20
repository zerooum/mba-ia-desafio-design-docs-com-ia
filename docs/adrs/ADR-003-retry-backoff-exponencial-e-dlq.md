---
status: Aceito
date: 2026-12-20
deciders: Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Sofia (Segurança), Marcos (Produto)
tracker: docs/TRACKER.md
---

# ADR-003: Retry com backoff exponencial (5 retentativas) e DLQ em tabela separada

## Contexto e Problema

- **ADR-003-CTX-01** O endpoint do cliente pode estar fora do ar ou lento. Já houve cliente com indisponibilidade de duas horas em manutenção planejada.
- **ADR-003-CTX-02** Precisamos de uma política que tolere indisponibilidades longas sem deixar eventos pendurados para sempre.

Quantas vezes, com que intervalo, e o que fazer com eventos que esgotaram as tentativas?

## Fatores de Decisão

- Cobrir janelas de indisponibilidade de horas.
- Encerrar eventos de clientes que "sumiram".
- Manter a outbox enxuta e permitir debug e reprocessamento.

## Alternativas Consideradas

- **ADR-003-ALT-01** 3 tentativas, mais agressivo.
- **ADR-003-ALT-02** Retry indefinido com backoff.
- **ADR-003-ALT-03** Marcar como `failed` na própria outbox em vez de tabela separada.
- Envio inicial + 5 retentativas + DLQ separada (escolhida).

## Decisão

**ADR-003** **Backoff exponencial com 5 retentativas após o envio inicial** (6 envios no total), intervalos **1 min, 5 min, 30 min, 2 h, 12 h** (≈15 h entre a primeira falha e a última tentativa). A reunião falou em "5 tentativas"; só com 5 retentativas os 5 intervalos se aplicam e a janela chega a ~15 h. Esgotadas as tentativas, o evento vai para a tabela **`webhook_dead_letter`** com payload, motivo da falha e timestamp.

- **ADR-003-DEC-01** Reprocessamento manual via `POST /admin/webhooks/dead-letter/:id/replay`, que devolve o evento à outbox como pendente.
- **ADR-003-DEC-02** O replay exige role **ADMIN** e registra em log quem o executou, para auditoria.

## Consequências

### Positivas
- **ADR-003-CONS-01** Cobre indisponibilidades de até ~15 h sem intervenção.
- **ADR-003-CONS-02** Falhas permanentes saem da outbox; a tabela principal fica limpa e a DLQ serve de evidência para debug.

### Negativas
- **ADR-003-CONS-03** Após 15 h o evento só é entregue com ação manual de um ADMIN.
- **ADR-003-CONS-04** Mais uma tabela e um endpoint administrativo para manter.

### Trade-off explícito
- **ADR-003-TRD-01** Trocamos garantia de entrega eventual infinita por previsibilidade: o evento tem vida finita (~15 h) e exige ação humana depois disso. Um cliente fora por 15 h "já está com problema sério dele".

## Prós e Contras das Alternativas

### 3 tentativas (ADR-003-ALT-01)
- Bom: libera recursos mais cedo.
- Ruim: em ~30 min descarta o evento; não cobre manutenções de 2 h.

### Retry indefinido (ADR-003-ALT-02)
- Bom: nunca desiste.
- Ruim: evento pendurado para sempre se o cliente sumiu.

### `failed` na própria outbox (ADR-003-ALT-03)
- Bom: uma tabela a menos.
- Ruim: polui a leitura da outbox principal; mistura fila ativa com histórico de falhas.

## Referências

- `src/middlewares/auth.middleware.ts` (`requireRole`)
- [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-006](ADR-006-reuso-dos-padroes-existentes.md)
