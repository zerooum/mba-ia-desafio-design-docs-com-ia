---
título: Notificação de mudança de status de pedidos via webhooks
autor: Larissa (Tech Lead)
status: Em revisão
data: 2026-12-20
revisores: Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenharia de Segurança)
rfc: docs/RFC.md
adrs: docs/adrs/
tracker: docs/TRACKER.md
---

# FDD: Notificação de mudança de status de pedidos via webhooks

Este documento descreve **como construir** a feature proposta no [RFC](RFC.md) e decidida nos [ADRs](adrs/). Ele é a referência de implementação: modelo de dados, fluxos, contratos, erros, resiliência, observabilidade e pontos exatos de integração com o código atual. Decisões de arquitetura não são rediscutidas aqui; cada seção aponta para o ADR que a sustenta.

## Sumário

1. [Contexto e motivação técnica](#1-contexto-e-motivação-técnica)
2. [Objetivos técnicos](#2-objetivos-técnicos)
3. [Escopo e exclusões](#3-escopo-e-exclusões)
4. [Modelo de dados](#4-modelo-de-dados)
5. [Fluxos detalhados](#5-fluxos-detalhados)
6. [Contratos públicos](#6-contratos-públicos)
7. [Matriz de erros](#7-matriz-de-erros)
8. [Estratégias de resiliência](#8-estratégias-de-resiliência)
9. [Observabilidade](#9-observabilidade)
10. [Integração com o sistema existente](#10-integração-com-o-sistema-existente)
11. [Dependências e compatibilidade](#11-dependências-e-compatibilidade)
12. [Critérios de aceite técnicos](#12-critérios-de-aceite-técnicos)
13. [Riscos e mitigação](#13-riscos-e-mitigação)
14. [Questões em aberto](#14-questões-em-aberto)
15. [Sequência de implementação](#15-sequência-de-implementação)

---

## 1. Contexto e motivação técnica

- **FDD-CTX-01** Clientes B2B fazem polling em `GET /api/v1/orders` para descobrir mudanças de status. Querem ser notificados em menos de 10 s.
- **FDD-CTX-02** A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de um `prisma.$transaction` que lê o pedido, valida a transição (`canTransition`), debita estoque só em `PENDING → PAID` (`shouldDebitStock`), repõe estoque só em cancelamentos de `PAID`/`PROCESSING` (`shouldReplenishStock`), atualiza `orders.status` e insere em `order_status_history`. Qualquer I/O externo nesse trecho afeta todos os pedidos.
- **FDD-CTX-03** A stack é Node ≥ 20 + TypeScript (ESM), Express 4, Prisma 5 sobre MySQL 8, Zod, Pino e Vitest. Não existe broker de mensagens nem segundo processo: a única entry-point é `src/server.ts`.
- **FDD-CTX-04** As decisões estruturais já estão fechadas: outbox transacional no MySQL ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)), worker separado com polling de 2 s ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md)), retry 1m/5m/30m/2h/12h com DLQ ([ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)), HMAC-SHA256 com secret por endpoint ([ADR-004](adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md)), at-least-once com `X-Event-Id` ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)), reuso de padrões ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes.md)), snapshot do payload ([ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md)) e filtro na inserção ([ADR-008](adrs/ADR-008-filtro-de-eventos-na-insercao-da-outbox.md)).

## 2. Objetivos técnicos

| ID | Objetivo | Como medir |
|---|---|---|
| **FDD-OBJ-01** | Latência entre commit da mudança de status e primeira tentativa de entrega ≤ 10 s (alvo: ≤ 2 s + tempo de resposta do cliente). | `webhook.delivery.lag_ms` = `attempted_at - outbox.created_at` da 1ª tentativa (seção 9). |
| **FDD-OBJ-02** | Atomicidade: todo `changeStatus` commitado com webhook interessado gera exatamente 1 linha de outbox por webhook; rollback não gera nenhuma. | Teste de integração com falha forçada (CA-02, CA-03). |
| **FDD-OBJ-03** | Nenhuma chamada HTTP externa dentro da transação de pedidos; disponibilidade do cliente não afeta `PATCH /orders/:id/status`. | Revisão de código + teste com endpoint fora do ar (CA-04). |
| **FDD-OBJ-04** | Toda requisição de saída é assinada com HMAC-SHA256 sobre o corpo, com a secret do endpoint. | Teste verificando `X-Signature` (CA-07). |
| **FDD-OBJ-05** | Zero dependência ou infraestrutura nova; reuso de `AppError`, Pino, error middleware, `validate`, `requireRole` e padrão de módulos. | `package.json` sem novas dependências de runtime. |

## 3. Escopo e exclusões

### No escopo

- **FDD-ESC-01** Módulo `src/modules/webhooks` com CRUD de configuração de webhook, rotação de secret e histórico de entregas.
- **FDD-ESC-02** Função `publishWebhookEvent(tx, order, fromStatus, toStatus)` chamada por `changeStatus` dentro da transação.
- **FDD-ESC-03** Worker em processo separado (`src/worker.ts`, scripts `worker` e `worker:dev`) com polling, assinatura, envio, retry e DLQ.
- **FDD-ESC-04** Endpoints administrativos (role `ADMIN`) para listar a DLQ e reprocessar um item.
- **FDD-ESC-05** Migração Prisma com as tabelas `webhooks`, `webhook_outbox`, `webhook_deliveries` e `webhook_dead_letter`.

### Fora do escopo

- **FDD-FES-01** Webhooks de entrada (cliente → plataforma). A feature é apenas outbound.
- **FDD-FES-02** Notificação por e-mail quando o webhook do cliente falha repetidamente (próxima fase).
- **FDD-FES-03** Painel visual para o cliente (projeto do time de frontend). Nesta fase só API.
- **FDD-FES-04** Rate limiting de envio por cliente: observar em produção e decidir depois.
- **FDD-FES-05** Múltiplas instâncias do worker e particionamento por `order_id`.
- **FDD-FES-06** Arquivamento/limpeza de linhas `DELIVERED` da outbox (citado "~30 dias", sem política definida).
- **FDD-FES-07** Evento na **criação** do pedido. `OrderService.create` grava o status inicial `PENDING` direto no histórico, sem passar por `changeStatus`; só transições feitas por `changeStatus` geram evento.
- **FDD-FES-08** Garantia exactly-once e ordenação global entre pedidos.

## 4. Modelo de dados

Todas as tabelas novas usam UUID `CHAR(36)` como PK, como o restante do `prisma/schema.prisma`.

### 4.1 Schema Prisma (adição a `prisma/schema.prisma`)

```prisma
enum WebhookOutboxStatus {
  PENDING     // aguardando 1ª tentativa
  PROCESSING  // reivindicado pelo worker, envio em andamento
  FAILED      // última tentativa falhou; aguarda next_attempt_at
  DELIVERED   // entregue com 2xx (estado final)
}

enum WebhookDeliveryResult {
  SUCCESS
  FAILURE
}

model Webhook {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  events                  Json      // array de OrderStatus de interesse, ex.: ["SHIPPED","DELIVERED"]
  secretEncrypted         String    @db.VarChar(512)
  previousSecretEncrypted String?   @db.VarChar(512)
  previousSecretExpiresAt DateTime?
  active                  Boolean   @default(true)
  deletedAt               DateTime? // soft delete (FDD-DADOS-08)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer    Customer            @relation(fields: [customerId], references: [id])
  outbox      WebhookOutbox[]
  deliveries  WebhookDelivery[]
  deadLetters WebhookDeadLetter[]

  @@index([customerId, active])
  @@map("webhooks")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36)
  eventId       String              @db.Char(36)
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36) // sem FK: o pedido pode ser apagado; o snapshot basta
  eventType     String              @db.VarChar(64)
  payload       String              @db.MediumText // JSON serializado; bytes exatos que serão assinados
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime            @default(now())
  lockedAt      DateTime?
  lastError     String?             @db.VarChar(1000)
  deliveredAt   DateTime?
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt

  webhook Webhook @relation(fields: [webhookId], references: [id])

  @@unique([eventId, webhookId])
  @@index([status, nextAttemptAt])
  @@index([createdAt])
  @@index([orderId])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id             String                @id @default(uuid()) @db.Char(36)
  webhookId      String                @db.Char(36)
  outboxId       String                @db.Char(36)
  eventId        String                @db.Char(36)
  attempt        Int
  result         WebhookDeliveryResult
  requestPayload String                @db.MediumText
  responseStatus Int?
  responseBody   String?               @db.VarChar(2048) // truncado
  durationMs     Int?
  errorCode      String?               @db.VarChar(64)
  attemptedAt    DateTime              @default(now())

  webhook Webhook @relation(fields: [webhookId], references: [id])

  @@index([webhookId, attemptedAt])
  @@index([eventId])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id             String    @id @default(uuid()) @db.Char(36)
  outboxId       String    @db.Char(36)
  eventId        String    @db.Char(36)
  webhookId      String    @db.Char(36)
  orderId        String    @db.Char(36)
  eventType      String    @db.VarChar(64)
  payload        String    @db.MediumText
  reason         String    @db.VarChar(64)   // código WEBHOOK_* da falha final
  lastError      String?   @db.VarChar(1000)
  lastStatusCode Int?
  attempts       Int
  failedAt       DateTime  @default(now())
  replayedAt     DateTime?
  replayedById   String?   @db.Char(36)
  replayOutboxId String?   @db.Char(36)

  webhook Webhook @relation(fields: [webhookId], references: [id])

  @@index([webhookId, failedAt])
  @@index([replayedAt])
  @@map("webhook_dead_letter")
}
```

E, no model `Customer` existente, adicionar a relação inversa `webhooks Webhook[]`.

### 4.2 Regras do modelo

- **FDD-DADOS-01** `webhooks` guarda URL, secret, `customer_id`, lista de status de interesse (`events`) e estado ativo. Um customer pode ter **vários** webhooks; cada um recebe seu próprio evento.
- **FDD-DADOS-02** `webhook_outbox` tem **uma linha por par (evento, webhook)**. `event_id` é um UUID gerado na inserção e **compartilhado** pelas linhas do mesmo evento (mesma transição) para webhooks diferentes; `@@unique([eventId, webhookId])` impede duplicar o par.
- **FDD-DADOS-03** Status da outbox: `PENDING`, `PROCESSING`, `FAILED` (falha temporária aguardando retry), `DELIVERED`. Índices em `(status, next_attempt_at)` e `created_at` sustentam a leitura do worker. Eventos que esgotam as tentativas **saem** da outbox e vão para `webhook_dead_letter`.
- **FDD-DADOS-04** `payload` é armazenado como **texto JSON serializado** (snapshot), não como coluna `JSON`. O MySQL normaliza a ordem das chaves em colunas `JSON`; com texto, o corpo enviado, o tamanho medido e o corpo reenviado em retry/replay são byte a byte iguais.
- **FDD-DADOS-05** `webhook_deliveries` registra **cada tentativa** (sucesso ou falha) com payload enviado, status HTTP, corpo da resposta truncado em 2 KB, duração e código de erro. Alimenta `GET /webhooks/:id/deliveries`.
- **FDD-DADOS-06** A secret fica na própria configuração do webhook, junto de URL, `customer_id` e estado ativo. Hash não serve: o worker precisa da secret em claro para calcular o HMAC. A forma de proteção em repouso não foi decidida na reunião; a proposta deste FDD (cifra AES-256-GCM com `node:crypto` e chave `WEBHOOK_SECRET_ENCRYPTION_KEY`, formato `base64(iv).base64(authTag).base64(ciphertext)`) depende da revisão de segurança (FDD-Q-06).
- **FDD-DADOS-07** `webhook_outbox.order_id` **não** tem FK para `orders`: `DELETE /orders/:id` é permitido em `CANCELLED`, e um cascade apagaria eventos de cancelamento ainda não entregues. O snapshot torna o pedido desnecessário para o envio.
- **FDD-DADOS-08** Webhooks não são apagados fisicamente: `DELETE` faz **soft delete** (`deletedAt = now`, `active = false`). Outbox, histórico de entregas e DLQ do webhook são preservados como evidência para debug e reprocessamento; por isso as relações não usam `onDelete: Cascade`.

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox (dentro de `changeStatus`)

```mermaid
sequenceDiagram
    autonumber
    participant API as PATCH /orders/:id/status
    participant OS as OrderService.changeStatus
    participant PWE as publishWebhookEvent(tx,…)
    participant DB as MySQL (mesma transação)
    API->>OS: changeStatus(id, {toStatus, reason}, userId)
    OS->>DB: BEGIN; SELECT order + items
    OS->>OS: canTransition / debit / replenish (inalterado)
    OS->>DB: UPDATE orders.status; INSERT order_status_history
    OS->>PWE: publishWebhookEvent(tx, order, from, to)
    PWE->>DB: SELECT webhooks WHERE customer_id = ? AND active = true
    PWE->>PWE: filtra webhooks cujo events contém toStatus
    alt nenhum interessado
        PWE-->>OS: 0 (nada inserido)
    else ≥ 1 interessado
        PWE->>PWE: eventId = uuidv4(); renderiza payload (snapshot)
        PWE->>DB: INSERT webhook_outbox (1 linha por webhook)
        PWE-->>OS: n linhas
    end
    OS->>DB: SELECT order refreshed; COMMIT
    Note over OS,DB: Qualquer erro (inclusive no INSERT da outbox) → ROLLBACK de tudo
```

- **FDD-FLX-01** `publishWebhookEvent` é chamada **depois** de `tx.orderStatusHistory.create` e **antes** da releitura `refreshed`, usando o mesmo `tx`. Erro na consulta ou no INSERT propaga e faz rollback da mudança de status (atomicidade do ADR-001).
- **FDD-FLX-02** Filtro na inserção: busca webhooks `active = true` do `order.customerId` e mantém os que têm `toStatus` em `events`. O filtro roda em memória (poucos webhooks por customer), evitando dependência de operadores JSON do MySQL no Prisma. Sem interessados, nada é inserido.
- **FDD-FLX-03** Snapshot do payload (seção 6.8) é renderizado com os dados do `order` lido no início da transação; `changeStatus` só altera `status`, então os demais campos (`orderNumber`, `customerId`, `subtotalCents`, `discountCents`, `totalCents`) são os vigentes no commit. `timestamp` = instante da transição (um único `new Date()` por evento).
- **FDD-FLX-04** Inserção com `tx.webhookOutbox.createMany`, `status = PENDING`, `attempts = 0`, `nextAttemptAt = now()`. Com N webhooks interessados, N linhas com o mesmo `eventId`.

Assinatura e esqueleto (arquivo `src/modules/webhooks/webhook.publisher.ts`):

```ts
import type { Order, OrderStatus, Prisma } from '@prisma/client';
import { v4 as uuidv4 } from 'uuid';

export const ORDER_STATUS_CHANGED = 'order.status_changed';

export async function publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: Order,
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<number> {
  const webhooks = await tx.webhook.findMany({
    where: { customerId: order.customerId, active: true },
    select: { id: true, events: true },
  });
  const targets = webhooks.filter((w) => (w.events as OrderStatus[]).includes(toStatus));
  if (targets.length === 0) return 0;

  const eventId = uuidv4();
  const payload = JSON.stringify(buildOrderStatusChangedPayload(eventId, order, fromStatus, toStatus, new Date()));

  await tx.webhookOutbox.createMany({
    data: targets.map((w) => ({
      eventId,
      webhookId: w.id,
      orderId: order.id,
      eventType: ORDER_STATUS_CHANGED,
      payload,
    })),
  });
  return targets.length;
}
```

### 5.2 Processamento pelo worker

```mermaid
flowchart TD
    A[tick a cada 2 s] --> B[SELECT outbox<br/>status IN PENDING,FAILED<br/>AND next_attempt_at <= now<br/>ORDER BY created_at LIMIT batch]
    B -->|vazio| A
    B --> C[UPDATE status=PROCESSING, locked_at=now<br/>WHERE id IN ... AND status IN PENDING,FAILED]
    C --> D[processa o batch em sequência<br/>na ordem de created_at]
    D --> E{webhook ativo?<br/>secret presente?<br/>payload <= 64 KB?}
    E -->|não| DLQ[move para DLQ<br/>sem retry]
    E -->|sim| F[assina corpo HMAC-SHA256<br/>monta headers]
    F --> G[POST url<br/>timeout 10 s, sem seguir redirect]
    G -->|2xx| H[status=DELIVERED, delivered_at<br/>+ delivery SUCCESS]
    G -->|timeout / rede / não-2xx| I{attempts <= 5?}
    I -->|sim| J[status=FAILED<br/>next_attempt_at = now + backoff]
    I -->|não| DLQ
    H --> A
    J --> A
    DLQ --> A
```

- **FDD-FLX-05** Loop com `setTimeout` encadeado (não `setInterval`): o próximo tick só é agendado 2 s após o fim do anterior, evitando sobreposição de ticks.
- **FDD-FLX-06** Leitura: `findMany` com `status IN (PENDING, FAILED)`, `nextAttemptAt <= now`, `orderBy createdAt asc`, `take = WEBHOOK_WORKER_BATCH_SIZE` (padrão 20, "batch pequeno").
- **FDD-FLX-07** Claim: `updateMany` para `PROCESSING` + `lockedAt = now`, condicionado ao status ainda ser `PENDING`/`FAILED`. Com single-worker é uma salvaguarda, não um mecanismo de concorrência.
- **FDD-FLX-08** Ordenação: o worker único processa o batch **em sequência**, na ordem de `createdAt`, uma chamada por vez. Isso dá a ordem por `order_id` no caminho feliz, sem particionamento. Consequência aceita: um cliente lento (até 10 s por chamada) atrasa os eventos seguintes do batch. Paralelismo por pedido dentro do worker fica como questão em aberto (FDD-Q-07).
- **FDD-FLX-09** Pré-checagens sem chamada HTTP, que levam direto à DLQ (falhas não retentáveis): webhook inativo (`WEBHOOK_INACTIVE`), secret ausente/ilegível (`WEBHOOK_SECRET_REQUIRED`), payload > 65 536 bytes (`WEBHOOK_PAYLOAD_TOO_LARGE`).
- **FDD-FLX-10** Envio: `fetch(url, { method: 'POST', body: payload, headers, redirect: 'manual', signal: AbortSignal.timeout(10_000) })`. Headers na seção 6.8. A assinatura é calculada **a cada tentativa** com a secret vigente (permite rotação no meio de retries); o corpo é sempre o mesmo.
- **FDD-FLX-11** Sucesso = status HTTP 2xx. Em uma única transação: outbox → `DELIVERED`, `deliveredAt`, `attempts + 1`, `lockedAt = null`; insere `webhook_deliveries` com `SUCCESS`.
- **FDD-FLX-12** Recuperação na partida: ao iniciar, o worker devolve para `PENDING` toda linha em `PROCESSING` (com single-worker, qualquer `PROCESSING` na partida é órfã de um processo que morreu). Pode gerar reenvio de algo que o cliente já recebeu, o que é coberto pelo at-least-once.

### 5.3 Retry

- **FDD-FLX-13** Falha retentável = timeout (`WEBHOOK_DELIVERY_TIMEOUT`), erro de rede/TLS/DNS (`WEBHOOK_DELIVERY_NETWORK_ERROR`) ou resposta não-2xx, incluindo 3xx não seguidos (`WEBHOOK_DELIVERY_HTTP_ERROR`). Não há distinção entre 4xx e 5xx nesta fase: todas retentam.
- **FDD-FLX-14** Agenda: `attempts` conta chamadas HTTP já feitas. Após a falha da chamada nº `n` (1 ≤ n ≤ 5), `status = FAILED` e `nextAttemptAt = now + BACKOFF[n-1]`, com `BACKOFF = [1 min, 5 min, 30 min, 2 h, 12 h]`. Ou seja: **1 tentativa inicial + 5 retentativas = 6 chamadas**, ~14,6 h entre a primeira falha e a última tentativa. (Decidido em FDD-Q-01.)
- **FDD-FLX-15** Cada tentativa (sucesso ou falha) grava uma linha em `webhook_deliveries` e atualiza `lastError` na outbox, na mesma transação da mudança de status da linha.

| Chamada | Quando ocorre (relativo à 1ª falha) | Se falhar |
|---|---|---|
| 1 (inicial) | ≤ 2 s após o commit | agenda +1 min |
| 2 | +1 min | agenda +5 min |
| 3 | +6 min | agenda +30 min |
| 4 | +36 min | agenda +2 h |
| 5 | +2 h 36 min | agenda +12 h |
| 6 | +14 h 36 min | DLQ (`WEBHOOK_RETRIES_EXHAUSTED`) |

### 5.4 Dead letter (DLQ) e replay

- **FDD-FLX-16** Mover para DLQ, em uma transação: `INSERT webhook_dead_letter` (payload, `reason`, `lastError`, `lastStatusCode`, `attempts`, `failedAt`) + `DELETE webhook_outbox` da linha + `INSERT webhook_deliveries` da última tentativa. A outbox fica só com fila ativa e histórico de entregues.
- **FDD-FLX-17** Replay (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`, role `ADMIN`), em uma transação: valida que o item existe e não foi reprocessado, valida que o webhook está ativo, cria **nova** linha de outbox com o **mesmo `eventId` e o mesmo `payload`**, `status = PENDING`, `attempts = 0`, `nextAttemptAt = now`; marca a DLQ com `replayedAt`, `replayedById = req.user.id` e `replayOutboxId`. O ciclo recomeça do zero (6 chamadas); se falhar de novo, gera nova linha na DLQ.
- **FDD-FLX-18** Auditoria do replay: log Pino `info` `webhook_dead_letter_replayed` com `deadLetterId`, `eventId`, `webhookId`, `adminUserId` e `requestId`, além do registro persistido em `replayedById`/`replayedAt`.

### 5.5 Rotação de secret

- **FDD-FLX-19** `POST /webhooks/:id/secret/rotate`: gera nova secret (32 bytes aleatórios de `crypto.randomBytes`, hex), move a atual para `previousSecretEncrypted`, define `previousSecretExpiresAt = now + 24 h` e devolve a nova secret **uma única vez**. Enquanto `previousSecretExpiresAt > now`, o worker envia **duas** assinaturas em `X-Signature` (atual e anterior); depois, só a atual. O comportamento de uma nova rotação durante o grace period não foi definido na reunião (FDD-Q-08).

## 6. Contratos públicos

Convenções herdadas da API atual: prefixo `/api/v1` (montado em `src/app.ts`), autenticação `Authorization: Bearer <JWT>` (`authenticate`), corpo e respostas em JSON **camelCase**, paginação `{ data, pagination }` (`src/shared/http/response.ts`), erros `{ error: { code, message, details? } }` (`src/middlewares/error.middleware.ts`), `X-Request-Id` ecoado pelo `requestLogger`. O **payload enviado ao cliente** (seção 6.8) usa **snake_case**, conforme definido na reunião.

| ID | Método e rota | Autorização | Sucesso |
|---|---|---|---|
| FDD-CONTRATO-01 | `POST /api/v1/webhooks` | autenticado | 201 |
| FDD-CONTRATO-02 | `GET /api/v1/customers/:customerId/webhooks` | autenticado | 200 |
| FDD-CONTRATO-03 | `GET /api/v1/webhooks/:id` | autenticado | 200 |
| FDD-CONTRATO-04 | `PATCH /api/v1/webhooks/:id` | autenticado | 200 |
| FDD-CONTRATO-05 | `DELETE /api/v1/webhooks/:id` | autenticado | 204 |
| FDD-CONTRATO-06 | `POST /api/v1/webhooks/:id/secret/rotate` | autenticado | 200 |
| FDD-CONTRATO-07 | `GET /api/v1/webhooks/:id/deliveries` | autenticado | 200 |
| FDD-CONTRATO-08 | `POST {url do cliente}` (saída) | HMAC | 2xx do cliente |
| FDD-CONTRATO-09 | `GET /api/v1/admin/webhooks/dead-letter` | `ADMIN` | 200 |
| FDD-CONTRATO-10 | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` | `ADMIN` | 202 |

### 6.1 FDD-CONTRATO-01 — Criar webhook

`customerId` vai **no body** (não vem do JWT, que representa o operador). A secret é **gerada pela plataforma** e só aparece nesta resposta e na rotação. Enviar `secret` no body é rejeitado (schema `strict`).

Request:

```http
POST /api/v1/webhooks
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{
  "customerId": "3b1f6c2e-9a4d-4e1b-8c55-0d9a7f2e6b10",
  "url": "https://hooks.atlascomercial.com.br/oms/orders",
  "events": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created`:

```json
{
  "id": "c9a0e7d4-51b2-4f3e-9d61-7e2a4b8c1f05",
  "customerId": "3b1f6c2e-9a4d-4e1b-8c55-0d9a7f2e6b10",
  "url": "https://hooks.atlascomercial.com.br/oms/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "5f0c2a9e8b7d4c1f3a6e9b2d8c4f7a1e0b3d6c9f2e5a8b1d4c7f0a3e6b9c2d5f",
  "previousSecretExpiresAt": null,
  "createdAt": "2026-12-20T14:00:00.000Z",
  "updatedAt": "2026-12-20T14:00:00.000Z"
}
```

Validação (Zod, `webhook.schemas.ts`):

```ts
const subscribableStatus = z.enum(['PAID', 'PROCESSING', 'SHIPPED', 'DELIVERED', 'CANCELLED']);

export const createWebhookSchema = z
  .object({
    customerId: z.string().uuid(),
    url: z.string().url().max(2048),
    events: z.array(subscribableStatus).min(1).transform((e) => [...new Set(e)]),
    active: z.boolean().default(true),
  })
  .strict();
```

`PENDING` não é assinável: pela tabela de transições (`src/modules/orders/order.status.ts`) nenhum status transita para `PENDING`, então nunca haveria evento.

Status: `201`; `400 VALIDATION_ERROR` (schema); `400 WEBHOOK_INVALID_URL` (não-HTTPS); `401 UNAUTHORIZED`; `404 NOT_FOUND` (customer inexistente).

### 6.2 FDD-CONTRATO-02 — Listar webhooks de um customer

```http
GET /api/v1/customers/3b1f6c2e-9a4d-4e1b-8c55-0d9a7f2e6b10/webhooks?page=1&pageSize=20
Authorization: Bearer eyJhbGciOi...
```

Response `200 OK` (secret nunca é listada):

```json
{
  "data": [
    {
      "id": "c9a0e7d4-51b2-4f3e-9d61-7e2a4b8c1f05",
      "customerId": "3b1f6c2e-9a4d-4e1b-8c55-0d9a7f2e6b10",
      "url": "https://hooks.atlascomercial.com.br/oms/orders",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "previousSecretExpiresAt": null,
      "createdAt": "2026-12-20T14:00:00.000Z",
      "updatedAt": "2026-12-20T14:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

`customerId` vai **no path** (não vem do JWT). Webhooks removidos (soft delete) não são listados.

Status: `200`; `400 VALIDATION_ERROR` (`customerId` inválido); `401`; `404 NOT_FOUND` (customer inexistente).

### 6.3 FDD-CONTRATO-03 — Detalhar webhook

`GET /api/v1/webhooks/:id` → `200` com o mesmo objeto de um item da listagem; `404 WEBHOOK_NOT_FOUND`; `401`.

### 6.4 FDD-CONTRATO-04 — Editar webhook

Campos editáveis: `url`, `events`, `active`. `customerId` e `secret` não são editáveis. Alterar `events` vale para **próximas** mudanças de status; eventos já gravados ou já descartados não mudam (ADR-008).

```http
PATCH /api/v1/webhooks/c9a0e7d4-51b2-4f3e-9d61-7e2a4b8c1f05
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{ "events": ["PROCESSING", "SHIPPED", "DELIVERED"], "active": true }
```

Response `200 OK`: objeto atualizado (sem `secret`).

Status: `200`; `400 VALIDATION_ERROR` (body vazio ou inválido); `400 WEBHOOK_INVALID_URL`; `401`; `404 WEBHOOK_NOT_FOUND`.

### 6.5 FDD-CONTRATO-05 — Remover webhook

`DELETE /api/v1/webhooks/:id` → `204 No Content`. **Soft delete** (FDD-DADOS-08): marca `deletedAt` e `active = false`; nada é apagado. Eventos ainda pendentes na outbox caem na pré-checagem do worker e vão para a DLQ com `WEBHOOK_INACTIVE` (FDD-FLX-09), preservando a evidência. A partir daí o webhook some da listagem e `GET`, `PATCH`, `deliveries` e `rotate` respondem `404 WEBHOOK_NOT_FOUND`. Para pausar de forma reversível, usar `PATCH { "active": false }`.

Status: `204`; `401`; `404 WEBHOOK_NOT_FOUND`.

### 6.6 FDD-CONTRATO-06 — Rotacionar secret

```http
POST /api/v1/webhooks/c9a0e7d4-51b2-4f3e-9d61-7e2a4b8c1f05/secret/rotate
Authorization: Bearer eyJhbGciOi...
```

Response `200 OK`:

```json
{
  "id": "c9a0e7d4-51b2-4f3e-9d61-7e2a4b8c1f05",
  "secret": "a8d3f1c6e9b2d5a8f1c4e7b0d3a6f9c2e5b8d1a4f7c0e3b6d9a2f5c8e1b4d7a0",
  "previousSecretExpiresAt": "2026-12-21T15:30:00.000Z"
}
```

Status: `200`; `401`; `404 WEBHOOK_NOT_FOUND`; `409 WEBHOOK_INACTIVE`.

### 6.7 FDD-CONTRATO-07 — Histórico de entregas

Lista as tentativas mais recentes primeiro. `pageSize` padrão **100**, máximo 100 ("últimos 100 webhooks").

```http
GET /api/v1/webhooks/c9a0e7d4-51b2-4f3e-9d61-7e2a4b8c1f05/deliveries?page=1&pageSize=100
Authorization: Bearer eyJhbGciOi...
```

Response `200 OK`:

```json
{
  "data": [
    {
      "id": "0e6b2f9a-7c41-4d8e-b3a5-91f0c2d7e8a4",
      "eventId": "8f14e45f-ceea-4f6a-9c2b-3d2a1b0c9e11",
      "attempt": 2,
      "result": "SUCCESS",
      "responseStatus": 200,
      "responseBody": "{\"received\":true}",
      "durationMs": 184,
      "errorCode": null,
      "requestPayload": "{\"event_id\":\"8f14e45f-ceea-4f6a-9c2b-3d2a1b0c9e11\",\"event_type\":\"order.status_changed\",...}",
      "attemptedAt": "2026-12-20T14:04:13.022Z"
    },
    {
      "id": "5a2d8c1e-3f6b-4a9d-8e7c-2b1f0a9d6c3e",
      "eventId": "8f14e45f-ceea-4f6a-9c2b-3d2a1b0c9e11",
      "attempt": 1,
      "result": "FAILURE",
      "responseStatus": 503,
      "responseBody": "Service Unavailable",
      "durationMs": 97,
      "errorCode": "WEBHOOK_DELIVERY_HTTP_ERROR",
      "requestPayload": "{\"event_id\":\"8f14e45f-ceea-4f6a-9c2b-3d2a1b0c9e11\",...}",
      "attemptedAt": "2026-12-20T14:03:13.010Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 2, "totalPages": 1 }
}
```

Status: `200`; `400 VALIDATION_ERROR`; `401`; `404 WEBHOOK_NOT_FOUND`.

### 6.8 FDD-CONTRATO-08 — Requisição enviada ao cliente

```http
POST https://hooks.atlascomercial.com.br/oms/orders
Content-Type: application/json
X-Event-Id: 8f14e45f-ceea-4f6a-9c2b-3d2a1b0c9e11
X-Webhook-Id: c9a0e7d4-51b2-4f3e-9d61-7e2a4b8c1f05
X-Timestamp: 2026-12-20T14:03:13.004Z
X-Signature: sha256=4b6f0c9d2e7a1f8b3c5d6e9a0b2c4d7f8e1a3b5c6d9f0e2a4b7c8d1e3f5a6b9c

{
  "event_id": "8f14e45f-ceea-4f6a-9c2b-3d2a1b0c9e11",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-20T14:03:12.481Z",
  "order_id": "d2c4b6a8-1e3f-4a5b-9c7d-0f2e4a6b8c1d",
  "order_number": "ORD-000123",
  "customer_id": "3b1f6c2e-9a4d-4e1b-8c55-0d9a7f2e6b10",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "subtotal_cents": 18000,
  "discount_cents": 1000,
  "total_cents": 17000
}
```

| Header | Valor | Semântica |
|---|---|---|
| `Content-Type` | `application/json` | Corpo é o JSON do snapshot. |
| `X-Event-Id` | UUID | Identificador do evento, gerado na inserção na outbox. Igual em retries e replays. **Chave de deduplicação** do cliente. |
| `X-Webhook-Id` | UUID | Qual cadastro de webhook originou o envio (clientes com vários endpoints). |
| `X-Timestamp` | ISO 8601 UTC | Momento **desta tentativa** de envio. Permite ao cliente rejeitar requisições antigas (proteção opcional contra replay). |
| `X-Signature` | `sha256=<hex>` ou `sha256=<hex_atual>, sha256=<hex_anterior>` | HMAC-SHA256, em hex minúsculo, dos **bytes exatos do corpo**, com a secret do webhook. Durante o grace period de rotação vêm as duas assinaturas; basta uma conferir. |

Semântica do payload:

- **`timestamp`** é o momento da transição (snapshot), não do envio. Campos de itens **não** são enviados; detalhes via `GET /api/v1/orders/:id`.
- **Resposta esperada do cliente:** qualquer `2xx` em até 10 s confirma a entrega; o corpo da resposta é ignorado (apenas guardado truncado no histórico). Qualquer outra coisa gera retry.
- **Duplicatas:** a entrega é at-least-once. O cliente deve deduplicar por `X-Event-Id` (+ `X-Webhook-Id` se tiver vários endpoints).
- **Ordem:** eventos de um mesmo pedido saem em ordem no caminho feliz; não há ordem global entre pedidos (ver FDD-Q-02 sobre ordem durante retries). O par `from_status`/`to_status` permite ao cliente reconciliar.

Verificação de referência para o portal do desenvolvedor:

```ts
import { createHmac, timingSafeEqual } from 'node:crypto';

export function isValidSignature(rawBody: Buffer, header: string, secret: string): boolean {
  const expected = createHmac('sha256', secret).update(rawBody).digest('hex');
  return header
    .split(',')
    .map((part) => part.trim().replace(/^sha256=/, ''))
    .some((sig) => sig.length === expected.length && timingSafeEqual(Buffer.from(sig), Buffer.from(expected)));
}
```

### 6.9 FDD-CONTRATO-09 — Listar DLQ (admin)

```http
GET /api/v1/admin/webhooks/dead-letter?webhookId=c9a0e7d4-51b2-4f3e-9d61-7e2a4b8c1f05&replayed=false&page=1&pageSize=20
Authorization: Bearer <JWT com role ADMIN>
```

Response `200 OK`:

```json
{
  "data": [
    {
      "id": "7d3e9b1a-2c4f-4e6a-8b0d-5f1c3a7e9d2b",
      "eventId": "8f14e45f-ceea-4f6a-9c2b-3d2a1b0c9e11",
      "webhookId": "c9a0e7d4-51b2-4f3e-9d61-7e2a4b8c1f05",
      "orderId": "d2c4b6a8-1e3f-4a5b-9c7d-0f2e4a6b8c1d",
      "eventType": "order.status_changed",
      "reason": "WEBHOOK_RETRIES_EXHAUSTED",
      "lastError": "connect ECONNREFUSED",
      "lastStatusCode": null,
      "attempts": 6,
      "failedAt": "2026-12-21T04:39:13.120Z",
      "replayedAt": null,
      "replayedById": null
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

Status: `200`; `400 VALIDATION_ERROR`; `401 UNAUTHORIZED`; `403 FORBIDDEN` (role não-ADMIN).

### 6.10 FDD-CONTRATO-10 — Replay de item da DLQ (admin)

```http
POST /api/v1/admin/webhooks/dead-letter/7d3e9b1a-2c4f-4e6a-8b0d-5f1c3a7e9d2b/replay
Authorization: Bearer <JWT com role ADMIN>
```

Response `202 Accepted` (o envio é assíncrono, feito pelo worker):

```json
{
  "deadLetterId": "7d3e9b1a-2c4f-4e6a-8b0d-5f1c3a7e9d2b",
  "outboxId": "1a9c7e5b-3d2f-4b8a-9e6c-0d4f2a8b6c1e",
  "eventId": "8f14e45f-ceea-4f6a-9c2b-3d2a1b0c9e11",
  "status": "PENDING",
  "replayedAt": "2026-12-21T09:12:44.501Z",
  "replayedById": "6e2b8d4f-0a1c-4e3b-9d7f-5c2a8e0b4d6f"
}
```

Status: `202`; `401`; `403 FORBIDDEN`; `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`; `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`; `409 WEBHOOK_INACTIVE`.

## 7. Matriz de erros

Erros HTTP são subclasses de `AppError` em `src/modules/webhooks/webhook.errors.ts` e saem pelo `errorMiddleware` sem alteração, no formato `{ error: { code, message, details? } }`. Erros do worker **não** passam pelo middleware: viram `errorCode` em `webhook_deliveries`, `reason` em `webhook_dead_letter` e logs Pino.

| ID | Código | HTTP | Onde | Quando | Retentável | Classe / tratamento |
|---|---|---|---|---|---|---|
| FDD-ERRO-01 | `WEBHOOK_NOT_FOUND` | 404 | API | `:id` de webhook inexistente | — | `WebhookNotFoundError extends AppError` (não estende `NotFoundError`, que fixa o código `NOT_FOUND`) |
| FDD-ERRO-02 | `WEBHOOK_INVALID_URL` | 400 | API | URL não usa `https:` (create/patch) | — | `WebhookInvalidUrlError extends BadRequestError`, lançado no service |
| FDD-ERRO-03 | `WEBHOOK_SECRET_REQUIRED` | — | Worker | Webhook sem secret ou secret que não decifra | Não → DLQ | Pré-checagem do worker; log `error` (indica corrupção ou chave de cifra errada) |
| FDD-ERRO-04 | `WEBHOOK_INACTIVE` | 409 / — | API e Worker | API: rotação ou replay em webhook inativo. Worker: evento pendente de webhook desativado | Não → DLQ (worker) | `WebhookInactiveError extends ConflictError` |
| FDD-ERRO-06 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | API (admin) | `:id` de DLQ inexistente | — | `WebhookDeadLetterNotFoundError extends AppError` |
| FDD-ERRO-07 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | API (admin) | Item da DLQ já reprocessado (`replayedAt` preenchido) | — | `WebhookDeadLetterAlreadyReplayedError extends ConflictError` |
| FDD-ERRO-08 | `WEBHOOK_PAYLOAD_TOO_LARGE` | — | Worker | Corpo serializado > 65 536 bytes | Não → DLQ | Pré-checagem; não envia nem trunca |
| FDD-ERRO-09 | `WEBHOOK_DELIVERY_TIMEOUT` | — | Worker | Cliente não respondeu em 10 s | Sim | `AbortSignal.timeout` → `TimeoutError` |
| FDD-ERRO-10 | `WEBHOOK_DELIVERY_HTTP_ERROR` | — | Worker | Resposta não-2xx (inclui 3xx não seguido) | Sim | `responseStatus` gravado |
| FDD-ERRO-11 | `WEBHOOK_DELIVERY_NETWORK_ERROR` | — | Worker | DNS, conexão recusada, TLS inválido, reset | Sim | `err.cause.code` em `lastError` |
| FDD-ERRO-12 | `WEBHOOK_RETRIES_EXHAUSTED` | — | Worker | 6ª chamada falhou | Não → DLQ | `reason` da DLQ; `lastError` guarda a causa da última falha |
| FDD-ERRO-13 | `WEBHOOK_OUTBOX_WRITE_FAILED` | 500 | API (`PATCH /orders/:id/status`) | Falha ao consultar webhooks ou gravar a outbox dentro de `changeStatus` | Cliente da API pode repetir | `publishWebhookEvent` captura erro do Prisma, loga e relança `AppError(…, 500, 'WEBHOOK_OUTBOX_WRITE_FAILED')`; transação faz rollback |

Erros genéricos reaproveitados sem novo código: `VALIDATION_ERROR` (400, Zod via `validate`), `UNAUTHORIZED` (401, `authenticate`), `FORBIDDEN` (403, `requireRole('ADMIN')`), `NOT_FOUND` (404, `NotFoundError('Customer')` quando `customerId` não existe).

Exemplo de resposta:

```json
{
  "error": {
    "code": "WEBHOOK_INVALID_URL",
    "message": "Webhook URL must use HTTPS",
    "details": { "url": "http://hooks.atlascomercial.com.br/oms/orders" }
  }
}
```

## 8. Estratégias de resiliência

- **FDD-RES-01 Timeout:** 10 s por chamada HTTP (`WEBHOOK_HTTP_TIMEOUT_MS=10000`), via `AbortSignal.timeout`. Estourou, é falha retentável.
- **FDD-RES-02 Retries e backoff:** exponencial fixo `1m, 5m, 30m, 2h, 12h` (seção 5.3), persistido em `next_attempt_at`: sobrevive a reinícios do worker. Sem jitter: com um único worker e intervalos longos não há efeito manada relevante.
- **FDD-RES-03 Fallback:** esgotadas as tentativas, DLQ + replay manual auditado por `ADMIN`. Não há fallback automático (e-mail está fora de escopo). O cliente pode recuperar o estado atual por `GET /api/v1/orders/:id`.
- **FDD-RES-04 Isolamento da transação de pedidos:** nenhuma chamada HTTP no caminho de `changeStatus`; o custo adicional é 1 `SELECT` em `webhooks` (índice `customer_id, active`) e no máximo 1 `INSERT` multi-linha.
- **FDD-RES-05 Cliente lento no worker:** com processamento sequencial (FDD-FLX-08), o pior caso de um tick é `BATCH_SIZE × 10 s`; um cliente lento atrasa os eventos dos demais naquele tick. Limitação conhecida do single-worker, acompanhada por `webhook.delivery.duration_ms` e `webhook.outbox.oldest_pending_age_ms` (seção 9.2); evolução em FDD-Q-07.
- **FDD-RES-06 Tolerância a queda do worker:** estado completo no banco. Na partida, linhas `PROCESSING` voltam para `PENDING` (FDD-FLX-12). Encerramento gracioso em `SIGINT`/`SIGTERM`: para de agendar ticks, aguarda o batch em andamento (até 15 s) e chama `prisma.$disconnect()`.
- **FDD-RES-07 Falha de banco no worker:** erro em qualquer passo do tick é logado (`webhook_worker_tick_failed`) e o loop segue no próximo tick; o worker não encerra por erro transitório.
- **FDD-RES-08 Redirect e TLS:** `redirect: 'manual'` impede que um 3xx leve o envio para outra URL (inclusive `http:`); validação de certificado TLS padrão do Node, sem opção de desligar.
- **FDD-RES-09 Limite de payload:** 64 KB; acima disso não envia nem trunca: DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE` (não deve ocorrer com o payload enxuto; se ocorrer, é bug).

Configuração (`src/config/env.ts`):

| Variável | Padrão | Uso |
|---|---|---|
| `WEBHOOK_WORKER_POLL_INTERVAL_MS` | `2000` | Intervalo entre ticks |
| `WEBHOOK_WORKER_BATCH_SIZE` | `20` | Linhas por tick |
| `WEBHOOK_HTTP_TIMEOUT_MS` | `10000` | Timeout por chamada |
| `WEBHOOK_SECRET_ENCRYPTION_KEY` | — (obrigatória se FDD-Q-06 confirmar a cifra) | 32 bytes em base64 para AES-256-GCM |

## 9. Observabilidade

Sem bibliotecas novas: tudo via Pino (`src/shared/logger/index.ts`) em JSON estruturado. O worker usa `logger.child({ component: 'webhook-worker' })`; a API usa `logger.child({ component: 'webhooks' })`.

### 9.1 Logs

| ID | Evento (`msg`) | Nível | Campos |
|---|---|---|---|
| FDD-OBS-01 | `webhook_event_enqueued` | info | `eventId`, `orderId`, `customerId`, `fromStatus`, `toStatus`, `webhookCount` |
| FDD-OBS-02 | `webhook_delivery_succeeded` | info | `eventId`, `outboxId`, `webhookId`, `orderId`, `attempt`, `statusCode`, `durationMs`, `lagMs` |
| FDD-OBS-03 | `webhook_delivery_failed` | warn | idem + `errorCode`, `error`, `nextAttemptAt` |
| FDD-OBS-04 | `webhook_event_dead_lettered` | error | `eventId`, `outboxId`, `deadLetterId`, `webhookId`, `reason`, `attempts` |
| FDD-OBS-05 | `webhook_dead_letter_replayed` | info | `deadLetterId`, `eventId`, `webhookId`, `adminUserId`, `requestId` (auditoria) |
| FDD-OBS-06 | `webhook_secret_rotated` | info | `webhookId`, `customerId`, `userId`, `previousSecretExpiresAt` (nunca a secret) |
| FDD-OBS-07 | `webhook_worker_stats` | info | a cada 30 s: `pending`, `failed`, `processing`, `oldestPendingAgeMs`, `deadLetterUnreplayed`, `deliveredLastWindow`, `failedLastWindow` |
| FDD-OBS-08 | `webhook_worker_started` / `webhook_worker_stopped` / `webhook_worker_tick_failed` | info / info / error | `pollIntervalMs`, `batchSize`, `recoveredProcessing`, `err` |

- **FDD-OBS-09 Proteção de segredos em log:** adicionar a `redactPaths` de `src/shared/logger/index.ts` os caminhos `*.secret`, `*.secretEncrypted`, `*.previousSecretEncrypted`. Headers da requisição de saída (com `X-Signature`) nunca são logados.

### 9.2 Métricas

Não há biblioteca de métricas no projeto; as métricas são **derivadas dos logs** acima pela ferramenta de agregação de logs, mais os gauges do `webhook_worker_stats` (contagens SQL baratas sobre índices).

| ID | Métrica | Fonte | Alerta inicial |
|---|---|---|---|
| FDD-OBS-10 | `webhook.delivery.lag_ms` (p50/p95/p99) — commit → 1ª tentativa | `lagMs` em `webhook_delivery_succeeded/failed` com `attempt=1` | p95 > 10 s por 5 min |
| FDD-OBS-11 | `webhook.outbox.oldest_pending_age_ms` | `webhook_worker_stats` | > 10 s por 5 min (worker parado ou atrasado) |
| FDD-OBS-12 | `webhook.delivery.success_rate` por `webhookId` | contagem de succeeded / (succeeded + failed) | queda brusca → investigar cliente |
| FDD-OBS-13 | `webhook.delivery.duration_ms` (p95) | `durationMs` | p95 próximo de 10 s indica clientes lentos |
| FDD-OBS-14 | `webhook.dead_letter.count` (não reprocessados) e taxa de entrada | `webhook_worker_stats`, `webhook_event_dead_lettered` | qualquer entrada nova → notificar canal do time |
| FDD-OBS-15 | `webhook.worker.heartbeat` | presença de `webhook_worker_stats` | ausência > 90 s → worker fora do ar |
| FDD-OBS-16 | `webhook.events.enqueued` por customer/min | `webhook_event_enqueued` | sem alerta; insumo para decidir rate limiting (FDD-FES-04) |

### 9.3 Tracing

- **FDD-OBS-17** Não há tracing distribuído no projeto e não será adicionada biblioteca nesta fase. A rastreabilidade ponta a ponta é feita por **IDs de correlação** presentes em todos os logs: `orderId` (liga o `http_request` de `PATCH /orders/:id/status`, que já carrega `requestId`, ao `webhook_event_enqueued`), `eventId` (liga enfileiramento, tentativas, DLQ e replay, e é o mesmo `X-Event-Id` que o cliente recebe, permitindo correlacionar com os logs dele), `outboxId`, `webhookId` e `deadLetterId`. Consulta típica: "por que o cliente X não recebeu o pedido Y" = filtrar logs por `orderId`, pegar `eventId`, seguir as tentativas e conferir `GET /webhooks/:id/deliveries`.

## 10. Integração com o sistema existente

Arquivos novos ficam em `src/modules/webhooks/`, seguindo o padrão dos demais módulos:

```
src/modules/webhooks/
├── webhook.routes.ts          # buildWebhookRouter + buildCustomerWebhookRouter + buildAdminWebhookRouter
├── webhook.controller.ts      # handlers no padrão try/next(err)
├── webhook.service.ts         # CRUD, rotação, replay, validação de HTTPS
├── webhook.repository.ts      # acesso Prisma a webhooks/deliveries/dead_letter
├── webhook.schemas.ts         # Zod: create, update, list, deliveries, dead-letter
├── webhook.errors.ts          # subclasses de AppError com códigos WEBHOOK_*
├── webhook.publisher.ts       # publishWebhookEvent(tx, order, from, to) + payload
├── webhook.processor.ts       # tick do worker: claim, envio, retry, DLQ
├── webhook.signer.ts          # HMAC-SHA256 e montagem de headers
└── webhook.crypto.ts          # geração e cifra/decifra de secrets (AES-256-GCM)
src/worker.ts                  # nova entry-point
```

Pontos de integração com o código existente:

- **FDD-INT-01 `src/modules/orders/order.service.ts` — extensão de `changeStatus`.** Única alteração no módulo de pedidos: importar `publishWebhookEvent` de `../webhooks/webhook.publisher.js` e chamá-la dentro do callback de `this.prisma.$transaction`, logo após `tx.orderStatusHistory.create(...)` e antes da releitura `refreshed`, passando o `tx` corrente, o `order` lido no início da transação, `from` e `to`. O construtor de `OrderService`, as validações (`canTransition`), débito/reposição de estoque e o retorno (`OrderWithRelations`) não mudam. `create` e `delete` não emitem eventos.

  ```ts
        await tx.orderStatusHistory.create({
          data: { orderId: id, fromStatus: from, toStatus: to, changedById: userId, reason: input.reason ?? null },
        });

        await publishWebhookEvent(tx, order, from, to); // novo: mesma transação; erro => rollback

        const refreshed = await tx.order.findUnique({ /* inalterado */ });
  ```

- **FDD-INT-02 `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` — reuso das classes de erro.** `webhook.errors.ts` estende `AppError` (para 404 com código próprio, já que `NotFoundError` fixa `NOT_FOUND`), `BadRequestError` (`WEBHOOK_INVALID_URL`) e `ConflictError` (`WEBHOOK_INACTIVE`, `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`), que já aceitam `code` e `details` no construtor, como faz `InvalidStatusTransitionError`. `NotFoundError('Customer')` é reutilizado sem alteração. Nenhuma mudança nesses arquivos.

  ```ts
  import { AppError, BadRequestError, ConflictError } from '../../shared/errors/index.js';

  export class WebhookNotFoundError extends AppError {
    constructor() { super('Webhook not found', 404, 'WEBHOOK_NOT_FOUND'); }
  }
  export class WebhookInvalidUrlError extends BadRequestError {
    constructor(url: string) { super('Webhook URL must use HTTPS', 'WEBHOOK_INVALID_URL', { url }); }
  }
  ```

- **FDD-INT-03 `src/middlewares/error.middleware.ts` — tratamento de erros HTTP sem alteração.** Como os erros do módulo são `instanceof AppError`, o middleware já devolve `statusCode` e `{ error: { code, message, details } }`; `ZodError` e erros conhecidos do Prisma (P2002, P2025) também já são tratados. O worker não tem Express: captura erros no próprio `webhook.processor.ts` e loga com Pino.

- **FDD-INT-04 `src/middlewares/auth.middleware.ts` — `authenticate` e `requireRole`.** `buildWebhookRouter` e `buildCustomerWebhookRouter` fazem `router.use(authenticate)` (qualquer role autenticada). `buildAdminWebhookRouter` faz `router.use(authenticate, requireRole('ADMIN'))`. O controller de replay usa `req.user.id` (preenchido por `authenticate`) como `replayedById` e no log de auditoria.

- **FDD-INT-05 `src/middlewares/validate.middleware.ts` — validação Zod.** Rotas usam `validate({ params, query, body })` com os schemas de `webhook.schemas.ts`, como em `order.routes.ts`. Falhas de schema saem como `VALIDATION_ERROR`; a regra "URL tem que ser HTTPS" fica no service para produzir `WEBHOOK_INVALID_URL`.

- **FDD-INT-06 `src/app.ts` e `src/routes/index.ts` — composição.** Em `buildControllers`, instanciar `WebhookRepository(prisma)`, `WebhookService(repository, prisma)` e `WebhookController(service)` e devolvê-lo como `webhooks`. Em `routes/index.ts`, adicionar `webhooks: WebhookController` ao tipo `Controllers` e montar `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))`, `router.use('/customers/:customerId/webhooks', buildCustomerWebhookRouter(controllers.webhooks))` (com `Router({ mergeParams: true })` para ler `:customerId`; as rotas atuais de `customer.routes.ts` não casam com `/:id/webhooks` e seguem inalteradas) e `router.use('/admin/webhooks', buildAdminWebhookRouter(controllers.webhooks))`, ficando sob o prefixo `/api/v1` já aplicado em `buildApp`.

- **FDD-INT-07 `src/server.ts` e `src/config/database.ts` — nova entry-point `src/worker.ts`.** `src/worker.ts` replica a estrutura de `server.ts`: `bootstrap()` assíncrono, `logger.fatal` + `process.exit(1)` em falha de bootstrap, handlers de `SIGINT`/`SIGTERM` com `prisma.$disconnect()`. Usa o `prisma` exportado por `src/config/database.ts`: por ser outro processo Node, é uma instância própria de `PrismaClient` com a mesma `DATABASE_URL`. Não sobe servidor HTTP.

- **FDD-INT-08 `src/config/env.ts` e `.env.example` — configuração.** Acrescentar ao `envSchema` as variáveis da seção 8 com `z.coerce.number()` e defaults; `WEBHOOK_SECRET_ENCRYPTION_KEY` validada como base64 de 32 bytes. Como API e worker importam o mesmo `env`, ambos falham rápido na partida se a configuração estiver inválida. Documentar as variáveis em `.env.example`.

- **FDD-INT-09 `src/shared/logger/index.ts` — logger e redaction.** Reusar o `logger` exportado (com `child` por componente) e estender `redactPaths` com os campos de secret (FDD-OBS-09).

- **FDD-INT-10 `prisma/schema.prisma` — migração.** Adicionar enums e models da seção 4.1 e a relação `webhooks Webhook[]` em `Customer`. Gerar com `npm run db:migrate -- --name add_webhooks`, criando um novo diretório em `prisma/migrations/`. `OrderStatus` existente é reusado no Zod (`events`).

- **FDD-INT-11 `src/shared/http/response.ts` — paginação.** Listagens (`webhooks`, `deliveries`, `dead-letter`) retornam `paginated(items, page, pageSize, total)`, no mesmo formato de `GET /orders`.

- **FDD-INT-12 `package.json` — scripts.** Adicionar `"worker:dev": "tsx watch --env-file=.env src/worker.ts"` e `"worker": "node --env-file=.env dist/worker.js"`. O `build` existente (`tsc -p tsconfig.build.json`, que inclui `src/**/*.ts`) já compila `src/worker.ts` para `dist/worker.js`.

- **FDD-INT-13 `tests/setup.ts` — limpeza entre testes.** No `beforeEach`, apagar `webhookDelivery`, `webhookDeadLetter`, `webhookOutbox` e `webhook` **antes** de `customer.deleteMany()` (FK de `webhooks.customer_id`).

## 11. Dependências e compatibilidade

- **FDD-DEP-01 Sem novas dependências de runtime.** HTTP de saída com `fetch` global do Node ≥ 20 (`engines` do `package.json`); HMAC, `randomBytes`, `timingSafeEqual` e AES-256-GCM com `node:crypto`; UUID com o pacote `uuid` já usado pelo `requestLogger`; validação com Zod; logs com Pino.
- **FDD-DEP-02 Banco:** MySQL 8 existente (`docker-compose.yml`), mesma `DATABASE_URL`. A migração só **adiciona** tabelas e uma relação; nenhuma coluna existente muda. Rollback da migração = `DROP` das 4 tabelas.
- **FDD-DEP-03 Compatibilidade da API de pedidos:** `PATCH /api/v1/orders/:id/status` mantém request, response e códigos de erro atuais; acrescenta apenas o caso `500 WEBHOOK_OUTBOX_WRITE_FAILED`. Sem webhooks cadastrados, o comportamento é idêntico ao atual (1 `SELECT` extra).
- **FDD-DEP-04 Ordem de deploy:** (1) migração; (2) API (passa a gravar outbox); (3) worker. Entre (2) e (3) eventos só acumulam como `PENDING` e são enviados quando o worker sobe, sem perda.
- **FDD-DEP-05 Operação:** o worker é um processo adicional, com **exatamente uma** instância em execução (single-worker). Rodar duas instâncias quebra a ordem por pedido e pode duplicar envios.
- **FDD-DEP-06 Consumidores:** clientes precisam (a) expor endpoint HTTPS, (b) validar `X-Signature`, (c) deduplicar por `X-Event-Id`, (d) responder 2xx em até 10 s. Documentado no portal do desenvolvedor.
- **FDD-DEP-07 Revisão de segurança:** no mínimo 2 dias úteis de revisão da Sofia antes do deploy, focada em geração/armazenamento de secret (`webhook.crypto.ts`) e assinatura (`webhook.signer.ts`).

## 12. Critérios de aceite técnicos

Testes com Vitest + Supertest, como em `tests/orders.test.ts`. O worker é testado chamando o tick do `webhook.processor.ts` diretamente contra um servidor `node:http` local; nesses testes o webhook é criado via Prisma (sem passar pela validação de HTTPS do service), sem bibliotecas novas.

- **FDD-CA-01** `PATCH /orders/:id/status` para um status assinado por 2 webhooks ativos do customer cria 2 linhas `PENDING` na outbox com o mesmo `eventId` e payload contendo `from_status`/`to_status` corretos.
- **FDD-CA-02** Mudança para status que nenhum webhook do customer assina, ou só assinado por webhook inativo, não cria linha na outbox.
- **FDD-CA-03** Se a escrita na outbox falhar (simulada), a resposta é `500 WEBHOOK_OUTBOX_WRITE_FAILED` e `orders.status`, `order_status_history` e `products.stock_quantity` permanecem inalterados.
- **FDD-CA-04** Com o endpoint do cliente fora do ar, `PATCH /orders/:id/status` responde normalmente, com o mesmo tempo de resposta de antes (sem I/O externo).
- **FDD-CA-05** Um tick do worker entrega um evento `PENDING` com 2xx: outbox `DELIVERED`, `deliveredAt` preenchido, 1 linha `SUCCESS` em `webhook_deliveries`.
- **FDD-CA-06** A requisição recebida contém `Content-Type`, `X-Event-Id` (= `event_id` do corpo), `X-Webhook-Id`, `X-Timestamp` e `X-Signature`.
- **FDD-CA-07** `X-Signature` confere com `HMAC-SHA256(secret, corpo bruto)` usando a secret devolvida na criação; durante o grace period, o header traz duas assinaturas e ambas conferem com a secret nova e a antiga.
- **FDD-CA-08** Resposta 500, timeout de 10 s e conexão recusada geram `FAILED` com `nextAttemptAt` = agora + 1 min, + 5 min, + 30 min, + 2 h, + 12 h nas falhas 1 a 5 (relógio controlado com `vi.useFakeTimers`/injeção de `now`).
- **FDD-CA-09** A 6ª falha move o evento para `webhook_dead_letter` com `reason = WEBHOOK_RETRIES_EXHAUSTED`, `attempts = 6`, e remove a linha da outbox.
- **FDD-CA-10** Payload > 64 KB, webhook inativo ou secret ausente vão direto para a DLQ com o código correspondente, sem chamada HTTP.
- **FDD-CA-11** Replay por `ADMIN` retorna 202, cria outbox `PENDING` com o mesmo `eventId` e payload, e preenche `replayedAt`/`replayedById`; segundo replay do mesmo item retorna `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`; `OPERATOR` recebe `403 FORBIDDEN`.
- **FDD-CA-12** `POST /webhooks` com URL `http://` retorna `400 WEBHOOK_INVALID_URL`; com `secret` no body retorna `400 VALIDATION_ERROR`; a resposta 201 traz a secret, e `GET` nunca a traz.
- **FDD-CA-13** Rotação devolve a nova secret uma única vez e define `previousSecretExpiresAt = now + 24 h`; até esse instante o header traz as duas assinaturas, depois só a nova.
- **FDD-CA-14** `GET /webhooks/:id/deliveries` retorna as tentativas mais recentes primeiro, `pageSize` padrão 100, com `result`, `responseStatus`, `responseBody`, `durationMs` e `requestPayload`.
- **FDD-CA-15** Dois eventos do mesmo pedido no mesmo batch chegam ao cliente na ordem de `createdAt`.
- **FDD-CA-16** Linha deixada em `PROCESSING` volta para `PENDING` na partida do worker e é entregue no tick seguinte.
- **FDD-CA-17** Nenhum log emitido nos testes contém a secret em claro.
- **FDD-CA-18** `npm run lint` e `npm test` passam; `package.json` não ganha dependências de runtime.
- **FDD-CA-19** `DELETE /webhooks/:id` responde 204, o webhook some de `GET /customers/:customerId/webhooks` e passa a responder 404, enquanto suas linhas em `webhook_deliveries` e `webhook_dead_letter` continuam no banco; evento pendente dele vai para a DLQ com `WEBHOOK_INACTIVE`.

## 13. Riscos e mitigação

| ID | Risco | Probabilidade / impacto | Mitigação |
|---|---|---|---|
| **FDD-RSC-01** | Transação de `changeStatus` fica mais longa (SELECT + INSERT extras) e se aproxima do timeout padrão de transação interativa do Prisma. | Baixa / médio | Índice `(customer_id, active)`, `createMany` único, nenhuma I/O externa. Medir duração do `PATCH` antes/depois; se necessário, passar `timeout` explícito ao `$transaction`. |
| **FDD-RSC-02** | Cliente lento (10 s por chamada) atrasa outros clientes no single-worker sequencial. | Média / médio | Batch pequeno, métricas de `duration_ms` e `oldest_pending_age_ms` com alerta; paralelismo por pedido avaliado em FDD-Q-07. |
| **FDD-RSC-03** | Duas instâncias do worker em execução por erro de deploy: envios duplicados e ordem quebrada. | Baixa / médio | Deploy com réplica única documentado (FDD-DEP-05); claim condicional ao status reduz duplicidade; at-least-once já prevê duplicatas. |
| **FDD-RSC-04** | Vazamento da chave `WEBHOOK_SECRET_ENCRYPTION_KEY` expõe todas as secrets. | Baixa / alto | Chave só em variável de ambiente do runtime, fora do repositório; revisão de segurança; rotação da chave fica como evolução. |
| **FDD-RSC-05** | Secret aparece em log. | Média / alto | Redaction no Pino (FDD-OBS-09), secret exibida só em create/rotate, CA-17. |
| **FDD-RSC-06** | Rajada de eventos para um cliente (muitos pedidos mudando ao mesmo tempo). | Média / baixo | Fora de escopo; métrica `webhook.events.enqueued` por customer subsidia a decisão. |
| **FDD-RSC-07** | Crescimento contínuo de `webhook_outbox` (`DELIVERED`) e `webhook_deliveries`. | Alta / baixo no curto prazo | Índices adequados; política de retenção fora de escopo e acompanhada. |
| **FDD-RSC-08** | Cliente não deduplica e processa o mesmo evento duas vezes. | Média / médio | `X-Event-Id` estável em retries e replays; documentação em destaque no portal. |
| **FDD-RSC-09** | Prazo de 3 sprints apertado com revisão de segurança no fim. | Média / alto | Sequência da seção 15 com entregáveis testáveis por sprint; revisão agendada com antecedência. |

## 14. Questões em aberto

- **FDD-Q-01 Contagem de tentativas (resolvida).** "5 tentativas" com intervalos 1m/5m/30m/2h/12h só soma ~15 h se os 5 intervalos separarem 6 chamadas. Decidido: **1 inicial + 5 retentativas**, alinhado em PRD, RFC e ADR-003.
- **FDD-Q-02 Ordem durante retries.** Com o evento A de um pedido em `FAILED` aguardando retry, o evento B do mesmo pedido pode ser entregue antes. Bloquear B atrás de A (head-of-line) seguraria eventos por até ~15 h. Proposta: não bloquear e orientar o cliente a reconciliar por `from_status`/`to_status`/`timestamp`. Precisa de validação com produto.
- **FDD-Q-03 `X-Timestamp` fora da assinatura.** A decisão é assinar só o corpo; um atacante que capture uma requisição pode reenviá-la com outro `X-Timestamp`. Avaliar na revisão de segurança assinar `timestamp + "." + corpo`.
- **FDD-Q-04 SSRF.** A validação atual exige só `https`. Um cadastro apontando para host interno faria o worker chamar a rede interna. Avaliar na revisão de segurança bloquear IPs privados/loopback na resolução DNS.
- **FDD-Q-05 Dono do webhook.** `customerId` vem no body (cadastro) ou no path (listagem) e qualquer usuário autenticado gerencia webhooks de qualquer customer. Vínculo usuário ↔ customer e endurecimento de permissões ficam para depois.
- **FDD-Q-06 Proteção da secret em repouso.** A reunião decidiu secret por endpoint e pediu revisão de segurança da geração de secret, mas não definiu como guardá-la. Proposta: cifra AES-256-GCM (FDD-DADOS-06). Decidir na revisão de segurança.
- **FDD-Q-07 Paralelismo por pedido no worker.** O processamento sequencial deixa um cliente lento atrasar os demais. Particionar por `order_id` foi adiado na reunião; avaliar depois de medir `duration_ms` em produção.
- **FDD-Q-08 Rotação durante o grace period.** Se o cliente pedir nova rotação antes de expirar a secret anterior, a anterior é descartada na hora, a rotação é recusada ou passam a valer três secrets? Definir com Segurança.

## 15. Sequência de implementação

- **FDD-PLAN-01 Sprint 1 — modelagem de outbox e DLQ:** migração (seção 4), `webhook.repository.ts`, `webhook.publisher.ts` (payload e filtro) com testes unitários.
- **FDD-PLAN-02 Sprint 2 — worker e retry:** `src/worker.ts`, `webhook.processor.ts`, retry, DLQ, recuperação na partida e logs/stats, com CA-05, CA-08 a CA-10, CA-15 e CA-16.
- **FDD-PLAN-03 Sprint 3 — API, integração e segurança:** CRUD, rotação, deliveries e endpoints admin (meia sprint); integração em `changeStatus` (FDD-INT-01) e testes ponta a ponta (meia sprint); `webhook.signer.ts`, `webhook.crypto.ts`, schemas e validações; fecha com a **revisão de segurança de no mínimo 2 dias úteis** antes do deploy. Cobre os CAs restantes.
