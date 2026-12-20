# Tracker de Rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| RFC-CTX-01 | docs/RFC.md | Contexto | Atlas, MaxDistribuição e Nova Cargo pedem notificação de status e hoje fazem polling lento e caro | TRANSCRICAO | [09:00] Marcos |
| RFC-CTX-02 | docs/RFC.md | Contexto | Tempo real para os clientes é abaixo de 10 s | TRANSCRICAO | [09:02] Marcos |
| RFC-CTX-03 | docs/RFC.md | Contexto | Webhooks apenas de saída, da plataforma para o cliente | TRANSCRICAO | [09:02] Marcos; [09:03] Sofia |
| RFC-CTX-04 | docs/RFC.md | Contexto | Mudança de status já é transação pesada com pedido, histórico e estoque | TRANSCRICAO; CODIGO | [09:04] Bruno; src/modules/orders/order.service.ts:131 |
| RFC-CTX-05 | docs/RFC.md | Contexto | Time pequeno, infraestrutura nova é custosa | TRANSCRICAO | [09:07] Diego |
| RFC-CTX-06 | docs/RFC.md | Contexto | Clientes já ficaram 2 h fora do ar e já vazaram secret em log | TRANSCRICAO | [09:16] Diego; [09:22] Diego |
| RFC-OBJ-01 | docs/RFC.md | Objetivo | Notificar mudança de status em menos de 10 s eliminando polling | TRANSCRICAO | [09:00] Marcos; [09:02] Marcos |
| RFC-OBJ-02 | docs/RFC.md | Objetivo | Toda mudança efetivada gera notificação e mudança desfeita não gera | TRANSCRICAO | [09:06] Diego; [09:40] Bruno |
| RFC-OBJ-03 | docs/RFC.md | Objetivo | Cliente valida origem e integridade da notificação | TRANSCRICAO | [09:19] Sofia |
| RFC-PROP-01 | docs/RFC.md | Decisão | Evento registrado na mesma transação da mudança de status no banco atual, com rollback se falhar | TRANSCRICAO | [09:06] Diego; [09:08] Larissa; [09:40] Bruno |
| RFC-PROP-02 | docs/RFC.md | Decisão | Conteúdo do evento congelado no momento da mudança e enxuto | TRANSCRICAO | [09:52] Larissa; [09:43] Diego |
| RFC-PROP-03 | docs/RFC.md | Decisão | Webhook escolhe status de interesse e evento sem interessado não é registrado | TRANSCRICAO | [09:33] Marcos; [09:34] Bruno |
| RFC-PROP-04 | docs/RFC.md | Decisão | Processo de entrega dedicado e separado da API verificando pendências a cada 2 s | TRANSCRICAO | [09:09] Diego; [09:11] Diego |
| RFC-PROP-05 | docs/RFC.md | Decisão | Ordem por pedido com processo único e sem ordenação global | TRANSCRICAO | [09:12] Diego; [09:13] Larissa; [09:14] Marcos |
| RFC-PROP-06 | docs/RFC.md | Decisão | 5 retentativas em ~15 h e depois evento guardado para reenvio manual por admin auditado | TRANSCRICAO | [09:17] Larissa; [09:18] Diego; [09:36] Sofia |
| RFC-PROP-07 | docs/RFC.md | Decisão | Entrega at-least-once com identificador único por evento documentada no portal | TRANSCRICAO | [09:26] Larissa; [09:26] Marcos |
| RFC-PROP-08 | docs/RFC.md | Decisão | Envio assinado com chave por endpoint gerada pela plataforma e rotação com 24 h de convivência | TRANSCRICAO | [09:22] Sofia; [09:31] Marcos |
| RFC-PROP-09 | docs/RFC.md | Decisão | Somente endpoints HTTPS aceitos | TRANSCRICAO | [09:23] Sofia |
| RFC-PROP-10 | docs/RFC.md | Decisão | Cliente gerencia webhooks pela API e consulta histórico de entregas | TRANSCRICAO | [09:31] Marcos; [09:33] Bruno; [09:34] Marcos |
| RFC-PROP-11 | docs/RFC.md | Decisão | Funcionalidade como mais um módulo reusando padrões existentes sem infra nova | TRANSCRICAO | [09:30] Larissa; [09:29] Bruno |
| RFC-FES-01 | docs/RFC.md | Fora de escopo | Painel visual para o cliente fica com o time de frontend | TRANSCRICAO | [09:40] Larissa |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Envio síncrono dentro da mudança de status | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Sistema de filas dedicado como Redis Streams | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Gatilho do banco para acordar o processo de entrega | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Entregas dentro do processo da API | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa descartada | Apenas 3 tentativas ou retry indefinido | TRANSCRICAO | [09:15] Diego; [09:16] Bruno; [09:16] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa descartada | Chave de assinatura global da plataforma | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-07 | docs/RFC.md | Alternativa descartada | Entrega exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-08 | docs/RFC.md | Alternativa descartada | Guardar só referência ao pedido e montar conteúdo no envio | TRANSCRICAO | [09:51] Bruno; [09:52] Larissa |
| RFC-ALT-09 | docs/RFC.md | Alternativa descartada | Registrar todos os eventos e filtrar no envio | TRANSCRICAO | [09:34] Diego; [09:34] Bruno |
| RFC-Q-01 | docs/RFC.md | Questão em aberto | Rate limiting de envio por cliente a observar e decidir depois | TRANSCRICAO | [09:38] Diego; [09:39] Diego; [09:39] Larissa |
| RFC-Q-02 | docs/RFC.md | Questão em aberto | Aviso por e-mail ao cliente com falhas adiado para próxima fase | TRANSCRICAO | [09:37] Marcos; [09:37] Larissa |
| RFC-Q-03 | docs/RFC.md | Questão em aberto | Escalar para múltiplos processos de entrega mantendo ordem fica para o futuro | TRANSCRICAO | [09:13] Diego |
| RFC-Q-04 | docs/RFC.md | Questão em aberto | Retenção e arquivamento de eventos entregues sem política definida | TRANSCRICAO | [09:08] Diego |
| RFC-Q-05 | docs/RFC.md | Questão em aberto | Endurecer permissões do CRUD hoje aberto a qualquer autenticado | TRANSCRICAO | [09:36] Marcos; [09:37] Sofia |
| RFC-Q-06 | docs/RFC.md | Questão em aberto | Forma de informar o customer dono do webhook não definida, só que não vem do JWT | TRANSCRICAO | [09:32] Bruno; [09:32] Larissa |
| RFC-IMP-01 | docs/RFC.md | Consequência | Mudança de status ganha consulta de interesse e registro do evento na transação | TRANSCRICAO | [09:34] Bruno; [09:40] Bruno |
| RFC-IMP-02 | docs/RFC.md | Consequência | Novo processo para implantar, operar e monitorar | TRANSCRICAO | [09:11] Larissa; [09:11] Diego |
| RFC-IMP-03 | docs/RFC.md | Consequência | Clientes validam assinatura e deduplicam, com documentação no portal | TRANSCRICAO | [09:20] Sofia; [09:25] Sofia; [09:26] Marcos |
| RFC-IMP-04 | docs/RFC.md | Consequência | Estimativa de 3 sprints com revisão de segurança de no mínimo 2 dias úteis | TRANSCRICAO | [09:46] Larissa; [09:46] Sofia; [09:47] Larissa |
| RFC-RSC-01 | docs/RFC.md | Risco | Prazo de fim de novembro com ameaça de migração da Atlas | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos; [09:47] Marcos |
| RFC-RSC-02 | docs/RFC.md | Risco | Clientes sem dedup processam evento duplicado | TRANSCRICAO | [09:24] Diego; [09:26] Marcos |
| RFC-RSC-03 | docs/RFC.md | Risco | Vazamento de chave pelo cliente mitigado por chave por endpoint e rotação | TRANSCRICAO | [09:22] Diego; [09:21] Sofia |
| RFC-RSC-04 | docs/RFC.md | Risco | Chaves guardadas na plataforma exigem revisão de segurança dedicada | TRANSCRICAO | [09:21] Bruno; [09:46] Sofia |
| RFC-RSC-05 | docs/RFC.md | Risco | Cliente fora por mais de ~15 h depende de reenvio manual auditado | TRANSCRICAO | [09:17] Marcos; [09:18] Diego; [09:36] Sofia |
| RFC-RSC-06 | docs/RFC.md | Risco | Processo único limita vazão e escalar quebra ordem por pedido | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| RFC-RSC-07 | docs/RFC.md | Risco | Tabela de eventos cresce sem política de retenção | TRANSCRICAO | [09:08] Diego |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox na tabela webhook_outbox do MySQL, inserida na mesma transação da mudança de status | TRANSCRICAO; CODIGO | [09:06] Diego; [09:08] Larissa; src/modules/orders/order.service.ts:126 |
| ADR-001-CTX-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Contexto | Clientes B2B fazem polling em GET /orders e pedem notificação abaixo de 10 s | TRANSCRICAO | [09:00] Marcos; [09:02] Marcos |
| ADR-001-CTX-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Contexto | changeStatus roda em prisma.$transaction atualizando orders, history e estoque | TRANSCRICAO; CODIGO | [09:04] Bruno; src/modules/orders/order.service.ts:131 |
| ADR-001-CTX-03 | docs/adrs/ADR-001-outbox-no-mysql.md | Contexto | Todo status commitado gera evento e rollback não emite evento | TRANSCRICAO | [09:06] Diego |
| ADR-001-ALT-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Disparo HTTP síncrono dentro de changeStatus | TRANSCRICAO | [09:03] Larissa; [09:04] Bruno |
| ADR-001-ALT-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Redis Streams / Redis Cluster como fila externa | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| ADR-001-DEC-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Falha ao inserir na outbox faz rollback da transação inteira | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| ADR-001-DEC-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Modelo de dados | Índices em status e created_at; worker lê pendentes em batch pequeno | TRANSCRICAO | [09:08] Diego |
| ADR-001-CONS-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | Atomicidade entre status e evento sem inconsistência | TRANSCRICAO | [09:06] Diego |
| ADR-001-CONS-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | Nenhuma infraestrutura nova, reusa MySQL existente | TRANSCRICAO | [09:07] Diego |
| ADR-001-CONS-03 | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | Cliente lento não trava mudança de status de outros pedidos | TRANSCRICAO | [09:04] Bruno |
| ADR-001-CONS-04 | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | Tabela cresce; arquivamento após ~30 dias fora de escopo | TRANSCRICAO | [09:08] Diego |
| ADR-001-CONS-05 | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | INSERT extra na transação e latência mínima atrelada ao polling | TRANSCRICAO | [09:10] Larissa; [09:40] Bruno |
| ADR-001-TRD-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Consistência e simplicidade em troca de latência e throughput de broker dedicado | TRANSCRICAO | [09:07] Diego; [09:08] Larissa |
| ADR-001-Q-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Questão em aberto | Fala diz que changeStatus sempre decrementa estoque; código debita e repõe de forma condicional | TRANSCRICAO; CODIGO | [09:04] Bruno; src/modules/orders/order.service.ts:150 |
| ADR-002 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Worker em processo separado src/worker.ts com polling a cada 2 s | TRANSCRICAO | [09:09] Diego; [09:10] Larissa; [09:11] Larissa |
| ADR-002-CTX-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Contexto | Necessidade de consumir a outbox | TRANSCRICAO | [09:08] Larissa |
| ADR-002-CTX-02 | docs/adrs/ADR-002-worker-separado-em-polling.md | Contexto | MySQL não tem NOTIFY/LISTEN; trigger só executa SQL | TRANSCRICAO | [09:09] Diego |
| ADR-002-CTX-03 | docs/adrs/ADR-002-worker-separado-em-polling.md | Contexto | Única entry-point atual é src/server.ts com PrismaClient de src/config/database.ts | CODIGO | src/server.ts; src/config/database.ts |
| ADR-002-ALT-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa descartada | Trigger no banco para acordar o worker | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| ADR-002-ALT-02 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa descartada | Worker dentro do processo da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-DEC-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Mesmo banco e DATABASE_URL com PrismaClient próprio por processo | TRANSCRICAO; CODIGO | [09:11] Bruno; [09:30] Bruno; src/config/database.ts |
| ADR-002-DEC-02 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Single-worker com ordenação implícita por order_id via created_at | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| ADR-002-CONS-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Consequência | Latência de pior caso ~2 s dentro do requisito de 10 s | TRANSCRICAO | [09:09] Diego; [09:10] Marcos |
| ADR-002-CONS-02 | docs/adrs/ADR-002-worker-separado-em-polling.md | Consequência | Reinício da API não derruba a entrega | TRANSCRICAO | [09:11] Diego |
| ADR-002-CONS-03 | docs/adrs/ADR-002-worker-separado-em-polling.md | Consequência | Mesma stack e mesmo banco, sem infra nova | TRANSCRICAO | [09:11] Diego |
| ADR-002-CONS-04 | docs/adrs/ADR-002-worker-separado-em-polling.md | Consequência | Consultas periódicas mesmo sem eventos | TRANSCRICAO | [09:09] Diego |
| ADR-002-CONS-05 | docs/adrs/ADR-002-worker-separado-em-polling.md | Consequência | Escalar para múltiplos workers quebra ordering; partição ou lock no futuro | TRANSCRICAO | [09:12] Diego; [09:13] Diego |
| ADR-002-CONS-06 | docs/adrs/ADR-002-worker-separado-em-polling.md | Consequência | Novo processo e script npm run worker para operar | TRANSCRICAO; CODIGO | [09:11] Larissa; package.json |
| ADR-002-TRD-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Trade-off | Latência mínima de 2 s e teto single-worker em troca de simplicidade e ordering por pedido | TRANSCRICAO | [09:10] Larissa; [09:13] Larissa |
| ADR-003 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Decisão | 5 tentativas com backoff 1m/5m/30m/2h/12h e DLQ em webhook_dead_letter | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-003-CTX-01 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Contexto | Clientes já tiveram indisponibilidade de 2 h em manutenção | TRANSCRICAO | [09:16] Diego |
| ADR-003-CTX-02 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Contexto | Política deve evitar evento pendurado para sempre | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-01 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Alternativa descartada | Apenas 3 tentativas | TRANSCRICAO | [09:16] Bruno; [09:16] Diego |
| ADR-003-ALT-02 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Alternativa descartada | Retry indefinido com backoff | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-03 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Alternativa descartada | Marcar failed na própria outbox | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-003-DEC-01 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Decisão | Replay manual via POST /admin/webhooks/dead-letter/:id/replay recolocando na outbox | TRANSCRICAO | [09:18] Diego; [09:35] Diego |
| ADR-003-DEC-02 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Decisão | Replay exige role ADMIN e log de auditoria de quem executou | TRANSCRICAO; CODIGO | [09:36] Sofia; [09:36] Larissa; src/middlewares/auth.middleware.ts:49 |
| ADR-003-CONS-01 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Consequência | Cobre indisponibilidades de até ~15 h | TRANSCRICAO | [09:17] Diego |
| ADR-003-CONS-02 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Consequência | Outbox limpa e DLQ como evidência para debug | TRANSCRICAO | [09:18] Diego |
| ADR-003-CONS-03 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Consequência | Após 15 h só entrega com ação manual de ADMIN | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| ADR-003-CONS-04 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Consequência | Tabela e endpoint administrativo adicionais para manter | TRANSCRICAO | [09:18] Diego |
| ADR-003-TRD-01 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Trade-off | Vida finita do evento (~15 h) em troca de previsibilidade | TRANSCRICAO | [09:17] Marcos; [09:15] Diego |
| ADR-004 | docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md | Decisão | HMAC-SHA256 sobre o corpo no header X-Signature | TRANSCRICAO | [09:20] Sofia; [09:22] Sofia |
| ADR-004-CTX-01 | docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md | Contexto | Webhooks apenas outbound | TRANSCRICAO | [09:02] Marcos; [09:03] Sofia |
| ADR-004-CTX-02 | docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md | Contexto | Cliente precisa validar origem e integridade do payload | TRANSCRICAO | [09:19] Sofia |
| ADR-004-CTX-03 | docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md | Contexto | Cliente já vazou secret em log | TRANSCRICAO | [09:22] Diego |
| ADR-004-ALT-01 | docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md | Alternativa descartada | Secret global única da plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DEC-01 | docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md | Decisão | Secret única por endpoint guardada com url, customer_id e estado ativo | TRANSCRICAO | [09:21] Sofia; [09:21] Bruno |
| ADR-004-DEC-02 | docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md | Decisão | Secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| ADR-004-DEC-03 | docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md | Decisão | Rotação via API com secret antiga válida por 24 h | TRANSCRICAO | [09:21] Sofia; [09:22] Sofia |
| ADR-004-CONS-01 | docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md | Consequência | Vazamento afeta um único endpoint | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CONS-02 | docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md | Consequência | HMAC-SHA256 tem biblioteca em qualquer cliente | TRANSCRICAO | [09:20] Sofia |
| ADR-004-CONS-03 | docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md | Consequência | Grace period permite migração sem perda de eventos | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CONS-04 | docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md | Consequência | Duas secrets válidas simultâneas durante grace period | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CONS-05 | docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md | Consequência | Revisão de segurança de no mínimo 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| ADR-004-TRD-01 | docs/adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md | Trade-off | Mais complexidade de gestão de secrets por isolamento e rotação sem downtime | TRANSCRICAO | [09:21] Sofia; [09:22] Sofia |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | At-least-once com UUID no header X-Event-Id para dedup no cliente | TRANSCRICAO | [09:24] Diego; [09:25] Diego; [09:26] Larissa |
| ADR-005-CTX-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Contexto | Cliente pode receber o mesmo evento duas vezes | TRANSCRICAO | [09:24] Diego |
| ADR-005-ALT-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Alternativa descartada | Exactly-once com coordenação entre os dois lados | TRANSCRICAO | [09:25] Diego |
| ADR-005-DEC-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | Dedup documentada em destaque no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| ADR-005-CONS-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Consequência | Implementação simples, padrão Stripe e GitHub | TRANSCRICAO | [09:25] Diego |
| ADR-005-CONS-02 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Consequência | Compatível com retries sem perda de eventos | TRANSCRICAO | [09:24] Diego |
| ADR-005-CONS-03 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Consequência | Responsabilidade de dedup transferida ao cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-005-CONS-04 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Consequência | Cliente sem dedup processa duplicatas | TRANSCRICAO | [09:24] Diego |
| ADR-005-TRD-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Trade-off | Simplicidade at-least-once em troca de idempotência no consumidor | TRANSCRICAO | [09:25] Diego |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Decisão | Webhooks como módulo igual aos outros reusando padrões existentes | TRANSCRICAO | [09:30] Larissa |
| ADR-006-CTX-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Contexto | Domínios em src/modules com controller, service, repository, routes e schemas | TRANSCRICAO; CODIGO | [09:27] Bruno; src/modules/orders/order.service.ts |
| ADR-006-CTX-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Contexto | AppError com códigos, Pino, error middleware, requireRole e UUID já existem | TRANSCRICAO; CODIGO | [09:28] Bruno; [09:29] Bruno; src/shared/errors/http-errors.ts; src/shared/logger/index.ts; src/middlewares/error.middleware.ts; src/middlewares/auth.middleware.ts:49; prisma/schema.prisma |
| ADR-006-CTX-03 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Contexto | changeStatus precisa enfileirar evento na transação atual | TRANSCRICAO; CODIGO | [09:40] Bruno; src/modules/orders/order.service.ts:126 |
| ADR-006-ALT-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Alternativa descartada | Injetar repository de webhooks inteiro no OrderService | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| ADR-006-ALT-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Alternativa descartada | Estrutura, logger e erros próprios para o módulo | TRANSCRICAO | [09:29] Bruno |
| ADR-006-DEC-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Decisão | Pasta src/modules/webhooks e processor no módulo com entry src/worker.ts | TRANSCRICAO | [09:27] Bruno; [09:28] Bruno |
| ADR-006-DEC-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Decisão | Subclasses de AppError com códigos prefixados WEBHOOK_ | TRANSCRICAO; CODIGO | [09:28] Bruno; [09:29] Larissa; src/shared/errors/app-error.ts |
| ADR-006-DEC-03 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Decisão | Logs via Pino sem biblioteca nova | TRANSCRICAO; CODIGO | [09:29] Bruno; src/shared/logger/index.ts |
| ADR-006-DEC-04 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Decisão | Função publishWebhookEvent(tx, order, fromStatus, toStatus) chamada por changeStatus | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| ADR-006-DEC-05 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Decisão | requireRole ADMIN no replay e apenas autenticação no CRUD | TRANSCRICAO; CODIGO | [09:36] Larissa; [09:37] Sofia; src/middlewares/auth.middleware.ts:49 |
| ADR-006-DEC-06 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Decisão | IDs das novas tabelas em UUID | TRANSCRICAO; CODIGO | [09:51] Larissa; prisma/schema.prisma |
| ADR-006-CONS-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Consequência | Time já conhece os padrões | TRANSCRICAO | [09:30] Larissa |
| ADR-006-CONS-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Consequência | Erros do módulo tratados sem alterar o error middleware | TRANSCRICAO; CODIGO | [09:29] Bruno; src/middlewares/error.middleware.ts |
| ADR-006-CONS-03 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Consequência | OrderService depende só de função que recebe tx | TRANSCRICAO | [09:41] Diego |
| ADR-006-CONS-04 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Consequência | Acoplamento explícito de orders com webhooks | TRANSCRICAO | [09:41] Bruno |
| ADR-006-CONS-05 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Consequência | Error middleware HTTP não cobre o worker, que trata erros com Pino | CODIGO | src/middlewares/error.middleware.ts; src/shared/logger/index.ts |
| ADR-006-TRD-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Trade-off | Consistência e velocidade sobre liberdade de desenho com acoplamento pequeno | TRANSCRICAO | [09:30] Larissa; [09:41] Bruno |
| ADR-007 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Decisão | Payload renderizado e persistido na inserção da outbox | TRANSCRICAO | [09:52] Larissa; [09:52] Diego; [09:52] Bruno |
| ADR-007-CTX-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Contexto | Pedido pode mudar enquanto o evento aguarda envio | TRANSCRICAO | [09:52] Larissa |
| ADR-007-CTX-02 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Contexto | Payload enxuto com campos básicos e sem items | TRANSCRICAO | [09:43] Diego; [09:44] Bruno |
| ADR-007-ALT-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Alternativa descartada | Guardar só order_id e renderizar no envio | TRANSCRICAO | [09:51] Bruno |
| ADR-007-CONS-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Consequência | Evento fiel ao estado no momento da transição | TRANSCRICAO | [09:52] Larissa |
| ADR-007-CONS-02 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Consequência | Retries e replays reenviam o mesmo corpo | TRANSCRICAO | [09:52] Diego; [09:25] Diego |
| ADR-007-CONS-03 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Consequência | Worker não precisa ler orders | TRANSCRICAO | [09:52] Larissa |
| ADR-007-CONS-04 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Consequência | Mais armazenamento por linha mitigado pelo payload enxuto | TRANSCRICAO | [09:43] Diego |
| ADR-007-CONS-05 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Consequência | Eventos já enfileirados mantêm formato antigo | TRANSCRICAO | [09:52] Larissa |
| ADR-007-TRD-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Trade-off | Fidelidade histórica sobre frescor; estado atual via GET /orders/:id | TRANSCRICAO | [09:43] Diego; [09:52] Larissa |
| ADR-008 | docs/adrs/ADR-008-filtro-de-eventos-na-insercao-da-outbox.md | Decisão | Filtro por status de interesse aplicado na inserção da outbox | TRANSCRICAO | [09:33] Marcos; [09:34] Bruno |
| ADR-008-CTX-01 | docs/adrs/ADR-008-filtro-de-eventos-na-insercao-da-outbox.md | Contexto | Cada webhook define lista de status de interesse | TRANSCRICAO | [09:33] Bruno; [09:33] Marcos |
| ADR-008-ALT-01 | docs/adrs/ADR-008-filtro-de-eventos-na-insercao-da-outbox.md | Alternativa descartada | Filtrar na hora do envio | TRANSCRICAO | [09:34] Diego |
| ADR-008-CONS-01 | docs/adrs/ADR-008-filtro-de-eventos-na-insercao-da-outbox.md | Consequência | Economiza linhas na outbox | TRANSCRICAO | [09:34] Bruno |
| ADR-008-CONS-02 | docs/adrs/ADR-008-filtro-de-eventos-na-insercao-da-outbox.md | Consequência | Consulta extra de configuração dentro da transação de changeStatus | TRANSCRICAO; CODIGO | [09:34] Bruno; src/modules/orders/order.service.ts:131 |
| ADR-008-CONS-03 | docs/adrs/ADR-008-filtro-de-eventos-na-insercao-da-outbox.md | Consequência | Mudança de filtro não afeta eventos já descartados ou enfileirados | TRANSCRICAO | [09:34] Bruno |
| ADR-008-TRD-01 | docs/adrs/ADR-008-filtro-de-eventos-na-insercao-da-outbox.md | Trade-off | Leitura extra na transação para não gravar eventos sem destinatário | TRANSCRICAO | [09:34] Bruno; [09:34] Diego |
