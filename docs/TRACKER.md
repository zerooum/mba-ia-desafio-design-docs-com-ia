# Tracker de Rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-CTX-01 | docs/PRD.md | Contexto | Plataforma permite consultar e mudar status de pedidos mas não notifica; clientes consultam periodicamente | TRANSCRICAO; CODIGO | [09:00] Marcos; src/modules/orders/order.routes.ts |
| PRD-CTX-02 | docs/PRD.md | Contexto | Feature notifica clientes B2B em menos de 10 s em endereços cadastrados por eles, motivada por pedido formal e risco de churn | TRANSCRICAO | [09:00] Marcos; [09:02] Marcos; [09:31] Marcos |
| PRD-PRB-01 | docs/PRD.md | Contexto | Atlas, MaxDistribuição e Nova Cargo pediram notificação; polling atual é lento e caro | TRANSCRICAO | [09:00] Marcos |
| PRD-PRB-02 | docs/PRD.md | Contexto | Atlas pode migrar para concorrente se não houver entrega no prazo | TRANSCRICAO | [09:00] Marcos |
| PRD-PRB-03 | docs/PRD.md | Contexto | Tempo real para os clientes é abaixo de 10 s sem atualização manual | TRANSCRICAO | [09:02] Marcos |
| PRD-PUB-01 | docs/PRD.md | Público | Clientes B2B integrados precisam de aviso rápido, verificar origem e tratar duplicidade | TRANSCRICAO | [09:00] Marcos; [09:19] Sofia; [09:24] Diego |
| PRD-PUB-02 | docs/PRD.md | Público | Usuários que representam o cliente cadastram webhooks pela API, sem painel | TRANSCRICAO | [09:32] Marcos; [09:40] Larissa |
| PRD-PUB-03 | docs/PRD.md | Público | Administradores reprocessam falhas com registro de quem fez | TRANSCRICAO; CODIGO | [09:36] Sofia; prisma/schema.prisma |
| PRD-PUB-04 | docs/PRD.md | Público | Operação de pedidos não pode ser afetada por cliente lento ou fora do ar | TRANSCRICAO | [09:04] Bruno |
| PRD-CEN-01 | docs/PRD.md | Cenário de uso | Webhook que só quer SHIPPED e DELIVERED | TRANSCRICAO | [09:33] Marcos |
| PRD-CEN-02 | docs/PRD.md | Cenário de uso | Pedido muda PAID, PROCESSING, SHIPPED em sequência e cliente recebe em ordem | TRANSCRICAO | [09:12] Larissa; [09:12] Diego |
| PRD-CEN-03 | docs/PRD.md | Cenário de uso | Cliente em manutenção planejada de 2 h recebe pendentes ao voltar | TRANSCRICAO | [09:16] Diego |
| PRD-CEN-04 | docs/PRD.md | Cenário de uso | Cliente vaza chave em log e rotaciona com 24 h para migrar | TRANSCRICAO | [09:21] Sofia; [09:22] Diego |
| PRD-CEN-05 | docs/PRD.md | Cenário de uso | Cliente com vários webhooks identifica qual cadastro originou o aviso | TRANSCRICAO | [09:44] Sofia |
| PRD-CEN-06 | docs/PRD.md | Cenário de uso | Cliente consulta últimos avisos com resultado, conteúdo, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| PRD-CEN-07 | docs/PRD.md | Cenário de uso | Administrador reenvia manualmente avisos que esgotaram retentativas | TRANSCRICAO | [09:18] Diego |
| PRD-CEN-08 | docs/PRD.md | Cenário de uso | Cliente consulta o pedido na API para obter itens após o aviso | TRANSCRICAO | [09:43] Diego |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Avisar em menos de 10 s eliminando consultas periódicas | TRANSCRICAO | [09:00] Marcos; [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Atender os três clientes e reter a Atlas no prazo | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Nenhum aviso perdido nem indevido conforme mudança efetivada ou desfeita | TRANSCRICAO | [09:06] Diego; [09:40] Bruno |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | Cliente confirma origem e integridade do aviso | TRANSCRICAO | [09:19] Sofia |
| PRD-MET-01 | docs/PRD.md | Métrica | Tempo entre mudança de status e aviso menor que 10 s | TRANSCRICAO | [09:02] Marcos; [09:10] Larissa |
| PRD-MET-02 | docs/PRD.md | Métrica | 3 clientes solicitantes recebendo avisos em produção | TRANSCRICAO | [09:00] Marcos; [09:47] Marcos |
| PRD-MET-03 | docs/PRD.md | Métrica | Zero mudanças efetivadas sem aviso registrado para webhooks interessados | TRANSCRICAO | [09:06] Diego; [09:40] Bruno |
| PRD-MET-04 | docs/PRD.md | Métrica | Redução das consultas periódicas dos clientes sem base nem meta definidas | TRANSCRICAO | [09:00] Marcos; [09:37] Larissa |
| PRD-GRD-01 | docs/PRD.md | Métrica | Mudança de status não falha nem espera por cliente lento ou fora do ar | TRANSCRICAO | [09:04] Bruno |
| PRD-GRD-02 | docs/PRD.md | Métrica | Nenhum aviso some em silêncio; falha permanente fica guardada para reenvio | TRANSCRICAO | [09:15] Diego; [09:18] Diego |
| PRD-GRD-03 | docs/PRD.md | Métrica | Nenhum aviso enviado para endereço sem HTTPS | TRANSCRICAO | [09:23] Sofia |
| PRD-ESC-01 | docs/PRD.md | Escopo | Aviso de saída a cada mudança de status de pedido | TRANSCRICAO | [09:00] Marcos; [09:02] Marcos |
| PRD-ESC-02 | docs/PRD.md | Escopo | Cadastrar, editar, remover e listar webhooks escolhendo status pela API | TRANSCRICAO | [09:31] Marcos; [09:33] Bruno; [09:33] Marcos |
| PRD-ESC-03 | docs/PRD.md | Escopo | Histórico de entregas consultável pelo cliente | TRANSCRICAO | [09:34] Marcos |
| PRD-ESC-04 | docs/PRD.md | Escopo | Assinatura com chave por webhook, rotação com 24 h e HTTPS obrigatório | TRANSCRICAO | [09:22] Sofia; [09:23] Sofia |
| PRD-ESC-05 | docs/PRD.md | Escopo | Retentativas automáticas e reenvio manual por administrador | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| PRD-ESC-06 | docs/PRD.md | Escopo | Documentação de integração no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |
| PRD-FES-01 | docs/PRD.md | Fora de escopo | Webhooks de entrada descartados | TRANSCRICAO | [09:02] Marcos; [09:03] Sofia |
| PRD-FES-02 | docs/PRD.md | Fora de escopo | E-mail ao cliente após falhas adiado para próxima fase | TRANSCRICAO | [09:37] Larissa; [09:38] Marcos |
| PRD-FES-03 | docs/PRD.md | Fora de escopo | Painel visual descartado, projeto do time de frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-FES-04 | docs/PRD.md | Fora de escopo | Limite de vazão por cliente adiado para observação | TRANSCRICAO | [09:39] Diego; [09:39] Larissa |
| PRD-FES-05 | docs/PRD.md | Fora de escopo | Arquivamento de avisos entregues fora desta feature | TRANSCRICAO | [09:08] Diego |
| PRD-FES-06 | docs/PRD.md | Fora de escopo | Várias instâncias de entrega mantendo ordem adiado | TRANSCRICAO | [09:13] Diego |
| PRD-FES-07 | docs/PRD.md | Fora de escopo | Entrega exactly-once descartada | TRANSCRICAO | [09:25] Diego |
| PRD-FES-08 | docs/PRD.md | Fora de escopo | Ordenação global entre pedidos descartada | TRANSCRICAO | [09:13] Larissa; [09:14] Marcos |
| PRD-FES-09 | docs/PRD.md | Fora de escopo | Restringir cadastro de webhooks a perfis específicos adiado | TRANSCRICAO | [09:36] Marcos; [09:37] Sofia |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook com URL e status de interesse; chave gerada devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Editar webhook incluindo estado ativo | TRANSCRICAO | [09:33] Bruno; [09:21] Bruno |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Listar webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Receber apenas status escolhidos por webhook | TRANSCRICAO | [09:33] Marcos; [09:34] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Aviso com id do evento, tipo, data, pedido, status anterior e novo, cliente e total, sem itens | TRANSCRICAO | [09:43] Diego |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Verificar assinatura do aviso com a chave do webhook | TRANSCRICAO | [09:19] Sofia; [09:20] Sofia; [09:22] Sofia |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Pedir nova chave pela API com antiga válida por 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Identificador único por evento para descartar duplicados | TRANSCRICAO | [09:25] Diego |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Identificar qual webhook originou o aviso | TRANSCRICAO | [09:44] Sofia; [09:45] Diego |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Momento do envio informado para detectar reenvio malicioso | TRANSCRICAO | [09:44] Diego |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Consultar últimos 100 avisos com resultado, conteúdo, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Administrador reenvia manualmente aviso que esgotou retentativas | TRANSCRICAO | [09:18] Diego; [09:35] Diego |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Aviso em menos de 10 s com espera de até 2 s pela verificação de pendências | TRANSCRICAO | [09:02] Marcos; [09:09] Diego; [09:10] Larissa |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Mudança efetivada gera aviso; falha no registro desfaz a mudança | TRANSCRICAO | [09:06] Diego; [09:40] Bruno |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Cliente lento ou fora do ar não afeta mudança de status | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Entrega pelo menos uma vez com cliente tratando duplicidade | TRANSCRICAO | [09:24] Diego; [09:26] Larissa |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Envio inicial mais 5 retentativas em 1m/5m/30m/2h/12h por quase 15 h e depois falha permanente guardada | TRANSCRICAO | [09:17] Diego; [09:17] Larissa; [09:18] Diego |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Cliente tem 10 s para responder ou conta como falha | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Ordem garantida por pedido e não entre pedidos | TRANSCRICAO | [09:12] Diego; [09:13] Larissa; [09:14] Marcos |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Só HTTPS; HTTP recusado com erro de validação | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Chave exclusiva por webhook | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | Limite de 64 KB; acima não envia nem trunca e trata como erro | TRANSCRICAO | [09:23] Sofia; [09:24] Diego; [09:24] Larissa |
| PRD-NFR-11 | docs/PRD.md | Requisito Não Funcional | Reenvio manual registra o administrador | TRANSCRICAO | [09:36] Sofia |
| PRD-NFR-12 | docs/PRD.md | Requisito Não Funcional | Reinício da API não interrompe envios | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-13 | docs/PRD.md | Requisito Não Funcional | Aviso reflete o pedido no momento da mudança | TRANSCRICAO | [09:52] Larissa; [09:52] Bruno |
| PRD-NFR-14 | docs/PRD.md | Requisito Não Funcional | Gerenciar webhooks exige autenticação; reenvio exige ADMIN | TRANSCRICAO; CODIGO | [09:36] Larissa; [09:37] Sofia; src/middlewares/auth.middleware.ts |
| PRD-DEC-01 | docs/PRD.md | Decisão | Aviso registrado junto com a mudança no banco existente | TRANSCRICAO | [09:06] Diego; [09:08] Larissa |
| PRD-DEC-02 | docs/PRD.md | Decisão | Processo dedicado separado da API verificando a cada 2 s | TRANSCRICAO | [09:10] Larissa; [09:11] Diego |
| PRD-DEC-03 | docs/PRD.md | Decisão | Retentativas por ~15 h e depois só reenvio manual por administrador | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| PRD-DEC-04 | docs/PRD.md | Decisão | Assinatura com chave por webhook gerada pela plataforma e rotação com 24 h | TRANSCRICAO | [09:22] Sofia; [09:31] Marcos |
| PRD-DEC-05 | docs/PRD.md | Decisão | Entrega pelo menos uma vez com identificador por evento | TRANSCRICAO | [09:25] Diego; [09:26] Larissa |
| PRD-DEC-06 | docs/PRD.md | Decisão | Reuso de padrões e infraestrutura atuais sem infra nova | TRANSCRICAO | [09:07] Diego; [09:30] Larissa |
| PRD-DEC-07 | docs/PRD.md | Decisão | Conteúdo do aviso congelado no momento da mudança | TRANSCRICAO | [09:52] Larissa; [09:52] Bruno |
| PRD-DEC-08 | docs/PRD.md | Decisão | Mudança sem webhook interessado não gera aviso | TRANSCRICAO | [09:34] Bruno; [09:34] Diego |
| PRD-DEC-09 | docs/PRD.md | Decisão | Ordem só por pedido com instância única de entrega | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| PRD-DEP-01 | docs/PRD.md | Dependência | Revisão de segurança da Sofia com no mínimo 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia; [09:49] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Documentação no portal do desenvolvedor por Marcos | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Comunicação com clientes e confirmação do prazo com a Atlas por Marcos | TRANSCRICAO | [09:47] Marcos; [09:49] Marcos |
| PRD-DEP-04 | docs/PRD.md | Dependência | Clientes expõem HTTPS, validam assinatura e deduplicam | TRANSCRICAO | [09:20] Sofia; [09:23] Sofia; [09:24] Diego |
| PRD-DEP-05 | docs/PRD.md | Dependência | Revisão do desenho com Bruno e Diego antes de codar, por Larissa | TRANSCRICAO | [09:50] Larissa |
| PRD-RSC-01 | docs/PRD.md | Risco | Atraso no prazo e perda da Atlas para concorrente | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos; [09:46] Larissa |
| PRD-RSC-02 | docs/PRD.md | Risco | Cliente sem dedup processa aviso duplicado | TRANSCRICAO | [09:24] Diego; [09:26] Marcos |
| PRD-RSC-03 | docs/PRD.md | Risco | Cliente vaza a chave do webhook | TRANSCRICAO | [09:21] Sofia; [09:22] Diego |
| PRD-RSC-04 | docs/PRD.md | Risco | Cliente fora por mais de ~15 h depende de reenvio manual | TRANSCRICAO | [09:17] Marcos; [09:18] Diego |
| PRD-RSC-05 | docs/PRD.md | Risco | Rajada de avisos para cliente com muitos pedidos mudando | TRANSCRICAO | [09:38] Diego; [09:39] Diego |
| PRD-RSC-06 | docs/PRD.md | Risco | Escalar a entrega quebra ordem por pedido | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| PRD-CA-01 | docs/PRD.md | Critério de aceitação | Cadastro HTTPS cria webhook e devolve chave na criação | TRANSCRICAO | [09:31] Marcos; [09:37] Sofia |
| PRD-CA-02 | docs/PRD.md | Critério de aceitação | Cadastro HTTP recusado com erro de validação | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-03 | docs/PRD.md | Critério de aceitação | Editar, listar e remover refletem na listagem e remoção cessa avisos | TRANSCRICAO | [09:33] Bruno |
| PRD-CA-04 | docs/PRD.md | Critério de aceitação | Status não escolhido não gera aviso; escolhido chega em menos de 10 s com campos combinados | TRANSCRICAO | [09:33] Marcos; [09:43] Diego; [09:02] Marcos |
| PRD-CA-05 | docs/PRD.md | Critério de aceitação | Assinatura confere só com a chave do próprio webhook | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia |
| PRD-CA-06 | docs/PRD.md | Critério de aceitação | Após rotação, chaves antiga e nova valem 24 h e depois só a nova | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-07 | docs/PRD.md | Critério de aceitação | Reenvio mantém o identificador do evento | TRANSCRICAO | [09:25] Diego |
| PRD-CA-08 | docs/PRD.md | Critério de aceitação | Cliente fora ou lento não afeta mudança e aviso é retentado nos intervalos acordados | TRANSCRICAO | [09:04] Bruno; [09:17] Larissa; [09:42] Diego |
| PRD-CA-09 | docs/PRD.md | Critério de aceitação | Administrador reenvia com registro e não administrador é negado | TRANSCRICAO | [09:36] Sofia; [09:36] Larissa |
| PRD-CA-10 | docs/PRD.md | Critério de aceitação | Falha no registro do aviso desfaz a mudança e nada é enviado | TRANSCRICAO | [09:40] Bruno |
| PRD-CA-11 | docs/PRD.md | Critério de aceitação | Histórico mostra últimos 100 avisos com detalhes | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-12 | docs/PRD.md | Critério de aceitação | Três mudanças rápidas do mesmo pedido chegam em ordem | TRANSCRICAO | [09:12] Larissa; [09:12] Diego |
| PRD-CA-13 | docs/PRD.md | Critério de aceitação | Aviso identifica webhook de origem e momento do envio | TRANSCRICAO | [09:44] Diego; [09:44] Sofia |
| PRD-CA-14 | docs/PRD.md | Critério de aceitação | Aviso acima de 64 KB não é enviado nem truncado | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa |
| PRD-CA-15 | docs/PRD.md | Critério de aceitação | Aviso entregue reflete o estado do momento da mudança | TRANSCRICAO | [09:52] Larissa |
| PRD-CA-16 | docs/PRD.md | Critério de aceitação | Reinício da API não interrompe envio de pendentes | TRANSCRICAO | [09:11] Diego |
| PRD-TST-01 | docs/PRD.md | Estratégia de teste | Testes automatizados ponta a ponta no padrão dos testes de pedidos | TRANSCRICAO; CODIGO | [09:46] Larissa; tests/orders.test.ts |
| PRD-TST-02 | docs/PRD.md | Estratégia de teste | Testes de falha, retentativa, falha permanente e reenvio manual | TRANSCRICAO; CODIGO | [09:46] Larissa; tests/orders.test.ts |
| PRD-TST-03 | docs/PRD.md | Estratégia de teste | Revisão de segurança de no mínimo 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia; [09:47] Larissa |
| PRD-TST-04 | docs/PRD.md | Estratégia de teste | Revisão do desenho por Bruno e Diego antes de codar | TRANSCRICAO | [09:50] Larissa |
| PRD-Q-01 | docs/PRD.md | Questão em aberto | Data-alvo diverge entre fim do trimestre e fim de novembro e aguarda confirmação com a Atlas | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos; [09:47] Marcos |
| PRD-Q-02 | docs/PRD.md | Questão em aberto | Indicador de impacto, base e meta não definidos; medição decide fase do e-mail | TRANSCRICAO | [09:00] Marcos; [09:37] Larissa |
| PRD-Q-03 | docs/PRD.md | Questão em aberto | 5 tentativas versus intervalos que somam ~15 h, resolvida como 1 envio inicial mais 5 retentativas | TRANSCRICAO | [09:15] Diego; [09:17] Diego; [09:17] Larissa |
| PRD-Q-04 | docs/PRD.md | Questão em aberto | Ordem por pedido quando aviso anterior aguarda retentativa | TRANSCRICAO | [09:12] Diego; [09:15] Diego |
| PRD-Q-05 | docs/PRD.md | Questão em aberto | Volume a partir do qual limitar vazão por cliente, a observar | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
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
| RFC-PROP-06 | docs/RFC.md | Decisão | Envio inicial mais 5 retentativas em ~15 h e depois evento guardado para reenvio manual por admin auditado | TRANSCRICAO | [09:17] Larissa; [09:18] Diego; [09:36] Sofia |
| RFC-PROP-07 | docs/RFC.md | Decisão | Entrega at-least-once com identificador único por evento documentada no portal | TRANSCRICAO | [09:26] Larissa; [09:26] Marcos |
| RFC-PROP-08 | docs/RFC.md | Decisão | Envio assinado com chave por endpoint gerada pela plataforma e rotação com 24 h de convivência | TRANSCRICAO | [09:22] Sofia; [09:31] Marcos |
| RFC-PROP-09 | docs/RFC.md | Decisão | Somente endpoints HTTPS aceitos | TRANSCRICAO | [09:23] Sofia |
| RFC-PROP-10 | docs/RFC.md | Decisão | Cliente gerencia webhooks pela API e consulta histórico; customer informado no corpo ou no caminho, não pelo JWT | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa; [09:33] Bruno; [09:34] Marcos |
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
| RFC-IMP-01 | docs/RFC.md | Consequência | Mudança de status ganha consulta de interesse e registro do evento na transação | TRANSCRICAO | [09:34] Bruno; [09:40] Bruno |
| RFC-IMP-02 | docs/RFC.md | Consequência | Novo processo para implantar, operar e monitorar | TRANSCRICAO | [09:11] Larissa; [09:11] Diego |
| RFC-IMP-03 | docs/RFC.md | Consequência | Clientes validam assinatura e deduplicam, com documentação no portal | TRANSCRICAO | [09:20] Sofia; [09:25] Sofia; [09:26] Marcos |
| RFC-IMP-04 | docs/RFC.md | Consequência | Estimativa de 3 sprints com revisão de segurança de no mínimo 2 dias úteis | TRANSCRICAO | [09:46] Larissa; [09:46] Sofia; [09:47] Larissa |
| RFC-RSC-01 | docs/RFC.md | Risco | Prazo citado como fim do trimestre e fim de novembro, a confirmar, com ameaça de migração da Atlas | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos; [09:47] Marcos |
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
| ADR-001-Q-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Questão em aberto | Fala diz que changeStatus sempre decrementa estoque; código debita e repõe de forma condicional | TRANSCRICAO; CODIGO | [09:04] Bruno; src/modules/orders/order.service.ts:151 |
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
| ADR-003 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Decisão | Envio inicial mais 5 retentativas com backoff 1m/5m/30m/2h/12h e DLQ em webhook_dead_letter | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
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
| FDD-CTX-01 | docs/FDD.md | Contexto | Clientes fazem polling em GET /orders e querem notificação abaixo de 10 s | TRANSCRICAO | [09:00] Marcos; [09:02] Marcos |
| FDD-CTX-02 | docs/FDD.md | Contexto | changeStatus roda em $transaction com canTransition, débito e reposição condicionais de estoque, update e history | TRANSCRICAO; CODIGO | [09:04] Bruno; src/modules/orders/order.service.ts:131; src/modules/orders/order.status.ts:29 |
| FDD-CTX-03 | docs/FDD.md | Contexto | Stack Node 20, Express, Prisma 5, MySQL, Zod, Pino, Vitest e única entry-point src/server.ts | CODIGO | package.json; src/server.ts; prisma/schema.prisma |
| FDD-CTX-04 | docs/FDD.md | Contexto | Decisões estruturais fechadas no resumo final da reunião e nos ADRs | TRANSCRICAO | [09:48] Larissa |
| FDD-OBJ-01 | docs/FDD.md | Objetivo | Primeira tentativa de entrega em até 10 s após commit com alvo de 2 s | TRANSCRICAO | [09:02] Marcos; [09:10] Larissa |
| FDD-OBJ-02 | docs/FDD.md | Objetivo | Commit gera linha na outbox e rollback não gera | TRANSCRICAO | [09:06] Diego; [09:40] Bruno |
| FDD-OBJ-03 | docs/FDD.md | Objetivo | Nenhuma chamada HTTP dentro da transação de pedidos | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| FDD-OBJ-04 | docs/FDD.md | Objetivo | Toda requisição de saída assinada com HMAC-SHA256 sobre o corpo | TRANSCRICAO | [09:22] Sofia |
| FDD-OBJ-05 | docs/FDD.md | Objetivo | Sem dependência ou infra nova e reuso dos padrões existentes | TRANSCRICAO | [09:29] Bruno; [09:30] Larissa |
| FDD-ESC-01 | docs/FDD.md | Escopo | Módulo src/modules/webhooks com CRUD, rotação de secret e histórico de entregas | TRANSCRICAO | [09:27] Bruno; [09:33] Bruno; [09:21] Sofia; [09:34] Marcos |
| FDD-ESC-02 | docs/FDD.md | Escopo | publishWebhookEvent chamada por changeStatus na transação | TRANSCRICAO | [09:41] Bruno |
| FDD-ESC-03 | docs/FDD.md | Escopo | Worker separado em src/worker.ts com script npm run worker | TRANSCRICAO | [09:11] Larissa; [09:28] Bruno |
| FDD-ESC-04 | docs/FDD.md | Escopo | Endpoints admin com role ADMIN para DLQ e replay | TRANSCRICAO | [09:18] Diego; [09:36] Larissa |
| FDD-ESC-05 | docs/FDD.md | Escopo | Migração com tabelas de configuração, outbox, entregas e dead letter | TRANSCRICAO; CODIGO | [09:18] Diego; [09:21] Bruno; prisma/schema.prisma |
| FDD-FES-01 | docs/FDD.md | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos; [09:03] Sofia |
| FDD-FES-02 | docs/FDD.md | Fora de escopo | E-mail ao cliente com falhas fica para próxima fase | TRANSCRICAO | [09:37] Larissa |
| FDD-FES-03 | docs/FDD.md | Fora de escopo | Painel visual do cliente com time de frontend | TRANSCRICAO | [09:40] Larissa |
| FDD-FES-04 | docs/FDD.md | Fora de escopo | Rate limiting de envio observado e decidido depois | TRANSCRICAO | [09:39] Diego; [09:39] Larissa |
| FDD-FES-05 | docs/FDD.md | Fora de escopo | Múltiplos workers e particionamento por order_id | TRANSCRICAO | [09:13] Diego |
| FDD-FES-06 | docs/FDD.md | Fora de escopo | Arquivamento de linhas entregues após ~30 dias | TRANSCRICAO | [09:08] Diego |
| FDD-FES-07 | docs/FDD.md | Fora de escopo | Criação do pedido não emite evento pois não passa por changeStatus | TRANSCRICAO; CODIGO | [09:40] Bruno; src/modules/orders/order.service.ts:95 |
| FDD-FES-08 | docs/FDD.md | Fora de escopo | Exactly-once e ordenação global | TRANSCRICAO | [09:25] Diego; [09:14] Marcos |
| FDD-DADOS-01 | docs/FDD.md | Modelo de dados | Tabela webhooks com url, secret, customer_id, events e ativo, vários por customer | TRANSCRICAO | [09:21] Bruno; [09:33] Marcos; [09:44] Sofia |
| FDD-DADOS-02 | docs/FDD.md | Modelo de dados | Outbox com uma linha por par evento e webhook e event_id UUID gerado na inserção | TRANSCRICAO | [09:25] Diego; [09:51] Larissa |
| FDD-DADOS-03 | docs/FDD.md | Modelo de dados | Status pendente, processando, falhou e entregue com índices em status e created_at | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-04 | docs/FDD.md | Modelo de dados | Payload snapshot guardado como texto JSON serializado para bytes estáveis na assinatura | TRANSCRICAO | [09:52] Larissa; [09:22] Sofia |
| FDD-DADOS-05 | docs/FDD.md | Modelo de dados | webhook_deliveries por tentativa com payload, resposta, status e tempo | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-06 | docs/FDD.md | Modelo de dados | Secret guardada na configuração do webhook; proteção em repouso pendente da revisão de segurança | TRANSCRICAO | [09:21] Bruno; [09:46] Sofia |
| FDD-DADOS-07 | docs/FDD.md | Modelo de dados | order_id sem FK pois pedido cancelado pode ser apagado | CODIGO | src/modules/orders/order.service.ts:181 |
| FDD-DADOS-08 | docs/FDD.md | Modelo de dados | Soft delete de webhook preserva outbox, entregas e DLQ como evidência | TRANSCRICAO | [09:33] Bruno; [09:18] Diego |
| FDD-FLX-01 | docs/FDD.md | Fluxo | publishWebhookEvent após history e antes do refresh, erro faz rollback | TRANSCRICAO; CODIGO | [09:40] Bruno; src/modules/orders/order.service.ts:159 |
| FDD-FLX-02 | docs/FDD.md | Fluxo | Filtro na inserção por webhooks ativos do customer que escutam to_status | TRANSCRICAO | [09:34] Bruno; [09:21] Bruno |
| FDD-FLX-03 | docs/FDD.md | Fluxo | Snapshot renderizado com dados do pedido no momento da transição | TRANSCRICAO; CODIGO | [09:52] Larissa; src/modules/orders/order.service.ts:132 |
| FDD-FLX-04 | docs/FDD.md | Fluxo | Inserção PENDING com tentativas zeradas, uma linha por webhook | TRANSCRICAO | [09:06] Diego |
| FDD-FLX-05 | docs/FDD.md | Fluxo | Loop de polling a cada 2 s sem sobreposição de ticks | TRANSCRICAO | [09:09] Diego |
| FDD-FLX-06 | docs/FDD.md | Fluxo | Worker lê pendentes mais antigos em batch pequeno ordenado por created_at | TRANSCRICAO | [09:08] Diego; [09:12] Diego |
| FDD-FLX-07 | docs/FDD.md | Fluxo | Claim para processando antes do envio | TRANSCRICAO | [09:08] Diego |
| FDD-FLX-08 | docs/FDD.md | Fluxo | Worker único processa o batch em sequência por created_at, sem particionar por pedido | TRANSCRICAO | [09:12] Diego; [09:13] Diego |
| FDD-FLX-09 | docs/FDD.md | Fluxo | Webhook inativo, secret ausente ou payload acima de 64 KB vão direto para DLQ | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa; [09:21] Bruno |
| FDD-FLX-10 | docs/FDD.md | Fluxo | Envio POST com timeout de 10 s e assinatura recalculada por tentativa | TRANSCRICAO | [09:42] Diego; [09:22] Sofia |
| FDD-FLX-11 | docs/FDD.md | Fluxo | Sucesso marca entregue e registra delivery | TRANSCRICAO | [09:08] Diego; [09:34] Marcos |
| FDD-FLX-12 | docs/FDD.md | Fluxo | Recuperação de linhas processando na partida do worker | TRANSCRICAO | [09:11] Diego; [09:24] Diego |
| FDD-FLX-13 | docs/FDD.md | Fluxo | Timeout, erro de rede e resposta não-2xx são falhas retentáveis | TRANSCRICAO | [09:42] Diego; [09:15] Diego |
| FDD-FLX-14 | docs/FDD.md | Fluxo | Backoff 1m/5m/30m/2h/12h como 1 tentativa inicial mais 5 retentativas | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| FDD-FLX-15 | docs/FDD.md | Fluxo | Cada tentativa gravada no histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| FDD-FLX-16 | docs/FDD.md | Fluxo | Mover para webhook_dead_letter com payload, motivo e timestamp saindo da outbox | TRANSCRICAO | [09:18] Diego |
| FDD-FLX-17 | docs/FDD.md | Fluxo | Replay recoloca na outbox como pendente com mesmo event_id e payload | TRANSCRICAO | [09:18] Diego; [09:52] Diego |
| FDD-FLX-18 | docs/FDD.md | Fluxo | Replay registra quem executou para auditoria | TRANSCRICAO | [09:36] Sofia |
| FDD-FLX-19 | docs/FDD.md | Fluxo | Rotação gera nova secret e mantém a antiga válida 24 h assinando com as duas | TRANSCRICAO | [09:21] Sofia; [09:31] Marcos |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST /webhooks com customerId no body, url, events e secret gerada devolvida | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | GET /customers/:customerId/webhooks lista webhooks do customer informado no path | TRANSCRICAO | [09:32] Larissa; [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | GET /webhooks/:id detalha um webhook | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | PATCH /webhooks/:id edita url, events e ativo | TRANSCRICAO | [09:33] Bruno; [09:21] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | DELETE /webhooks/:id remove webhook por soft delete mantendo DLQ e histórico | TRANSCRICAO | [09:33] Bruno; [09:18] Diego |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | POST /webhooks/:id/secret/rotate gera nova secret | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | GET /webhooks/:id/deliveries com últimos 100 envios | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Requisição de saída com payload enxuto e headers X-Event-Id, X-Webhook-Id, X-Timestamp, X-Signature | TRANSCRICAO | [09:43] Diego; [09:44] Diego; [09:44] Sofia |
| FDD-CONTRATO-09 | docs/FDD.md | Contrato | GET /admin/webhooks/dead-letter para consultar DLQ como evidência | TRANSCRICAO; CODIGO | [09:18] Diego; src/middlewares/auth.middleware.ts:49 |
| FDD-CONTRATO-10 | docs/FDD.md | Contrato | POST /admin/webhooks/dead-letter/:id/replay com role ADMIN | TRANSCRICAO; CODIGO | [09:35] Diego; [09:36] Sofia; src/middlewares/auth.middleware.ts:49 |
| FDD-ERRO-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND 404 estendendo AppError | TRANSCRICAO; CODIGO | [09:28] Bruno; src/shared/errors/http-errors.ts:27 |
| FDD-ERRO-02 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL 400 para URL não HTTPS | TRANSCRICAO; CODIGO | [09:28] Bruno; [09:23] Sofia; src/shared/errors/http-errors.ts:3 |
| FDD-ERRO-03 | docs/FDD.md | Erro | WEBHOOK_SECRET_REQUIRED quando webhook não tem secret utilizável | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-04 | docs/FDD.md | Erro | WEBHOOK_INACTIVE para webhook desativado | TRANSCRICAO | [09:21] Bruno; [09:29] Larissa |
| FDD-ERRO-06 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND para item de DLQ inexistente | TRANSCRICAO | [09:18] Diego; [09:29] Larissa |
| FDD-ERRO-07 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED para replay repetido | TRANSCRICAO | [09:18] Diego; [09:29] Larissa |
| FDD-ERRO-08 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE acima de 64 KB sem envio | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa |
| FDD-ERRO-09 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_TIMEOUT após 10 s com retry | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-10 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_HTTP_ERROR para resposta não-2xx com retry | TRANSCRICAO | [09:15] Diego |
| FDD-ERRO-11 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_NETWORK_ERROR para cliente fora do ar com retry | TRANSCRICAO | [09:14] Larissa; [09:15] Diego |
| FDD-ERRO-12 | docs/FDD.md | Erro | WEBHOOK_RETRIES_EXHAUSTED como motivo da DLQ | TRANSCRICAO | [09:15] Diego; [09:18] Diego |
| FDD-ERRO-13 | docs/FDD.md | Erro | WEBHOOK_OUTBOX_WRITE_FAILED 500 com rollback da mudança de status | TRANSCRICAO; CODIGO | [09:40] Bruno; src/middlewares/error.middleware.ts:15 |
| FDD-RES-01 | docs/FDD.md | Decisão | Timeout HTTP de 10 s tratado como falha | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Decisão | Backoff exponencial persistido em next_attempt_at | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-03 | docs/FDD.md | Decisão | Fallback via DLQ e replay manual sem e-mail | TRANSCRICAO | [09:18] Diego; [09:37] Larissa |
| FDD-RES-04 | docs/FDD.md | Decisão | Transação de pedidos sem HTTP, só consulta de interesse e insert | TRANSCRICAO | [09:04] Bruno; [09:34] Bruno |
| FDD-RES-05 | docs/FDD.md | Decisão | Processamento sequencial: cliente lento atrasa o tick, limitação conhecida do single-worker | TRANSCRICAO | [09:12] Diego; [09:42] Diego |
| FDD-RES-06 | docs/FDD.md | Decisão | Worker separado tolera reinício com estado no banco e shutdown gracioso | TRANSCRICAO; CODIGO | [09:11] Diego; src/server.ts:13 |
| FDD-RES-07 | docs/FDD.md | Decisão | Erro de tick é logado e o loop continua | TRANSCRICAO; CODIGO | [09:29] Bruno; src/shared/logger/index.ts |
| FDD-RES-08 | docs/FDD.md | Decisão | Sem seguir redirect para manter TLS obrigatório | TRANSCRICAO | [09:23] Sofia |
| FDD-RES-09 | docs/FDD.md | Decisão | Limite de 64 KB com erro em vez de truncar | TRANSCRICAO | [09:23] Sofia; [09:24] Diego; [09:24] Larissa |
| FDD-OBS-01 | docs/FDD.md | Decisão | Log de evento enfileirado via Pino | TRANSCRICAO; CODIGO | [09:29] Bruno; src/shared/logger/index.ts |
| FDD-OBS-02 | docs/FDD.md | Decisão | Log de entrega com status, duração e lag | TRANSCRICAO | [09:34] Marcos; [09:29] Bruno |
| FDD-OBS-03 | docs/FDD.md | Decisão | Log de falha de entrega com próximo retry | TRANSCRICAO | [09:15] Diego; [09:29] Bruno |
| FDD-OBS-04 | docs/FDD.md | Decisão | Log de evento movido para DLQ | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-05 | docs/FDD.md | Decisão | Log de auditoria de quem fez o replay | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-06 | docs/FDD.md | Decisão | Log de rotação de secret sem expor a secret | TRANSCRICAO | [09:21] Sofia; [09:22] Diego |
| FDD-OBS-07 | docs/FDD.md | Decisão | Log periódico de contagens por status da outbox | TRANSCRICAO | [09:08] Diego |
| FDD-OBS-08 | docs/FDD.md | Decisão | Logs de ciclo de vida do worker como processo separado | TRANSCRICAO; CODIGO | [09:11] Diego; src/server.ts:10 |
| FDD-OBS-09 | docs/FDD.md | Decisão | Redaction de secrets no logger Pino | TRANSCRICAO; CODIGO | [09:22] Diego; src/shared/logger/index.ts:4 |
| FDD-OBS-10 | docs/FDD.md | Métrica | Lag commit até primeira tentativa com alerta acima de 10 s | TRANSCRICAO | [09:02] Marcos; [09:10] Larissa |
| FDD-OBS-11 | docs/FDD.md | Métrica | Idade do pendente mais antigo na outbox | TRANSCRICAO | [09:02] Marcos; [09:08] Diego |
| FDD-OBS-12 | docs/FDD.md | Métrica | Taxa de sucesso de entrega por webhook | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-13 | docs/FDD.md | Métrica | Duração das chamadas ao cliente | TRANSCRICAO | [09:34] Marcos; [09:42] Diego |
| FDD-OBS-14 | docs/FDD.md | Métrica | Tamanho e entrada da DLQ | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-15 | docs/FDD.md | Métrica | Heartbeat do worker separado | TRANSCRICAO | [09:11] Diego |
| FDD-OBS-16 | docs/FDD.md | Métrica | Eventos enfileirados por customer para decidir rate limiting | TRANSCRICAO | [09:38] Diego; [09:39] Diego |
| FDD-OBS-17 | docs/FDD.md | Decisão | Tracing por IDs de correlação requestId, orderId e eventId sem biblioteca nova | TRANSCRICAO; CODIGO | [09:25] Diego; [09:29] Bruno; src/middlewares/request-logger.middleware.ts:6 |
| FDD-INT-01 | docs/FDD.md | Integração | changeStatus chama publishWebhookEvent com tx após history e antes do refresh | TRANSCRICAO; CODIGO | [09:40] Bruno; [09:41] Bruno; src/modules/orders/order.service.ts:159 |
| FDD-INT-02 | docs/FDD.md | Integração | Erros WEBHOOK_ estendem AppError, BadRequestError e ConflictError existentes | TRANSCRICAO; CODIGO | [09:28] Bruno; src/shared/errors/app-error.ts; src/shared/errors/http-errors.ts:33 |
| FDD-INT-03 | docs/FDD.md | Integração | Error middleware trata AppError do módulo sem mudança e worker trata erros próprios | TRANSCRICAO; CODIGO | [09:29] Bruno; src/middlewares/error.middleware.ts:15 |
| FDD-INT-04 | docs/FDD.md | Integração | Rotas usam authenticate e requireRole ADMIN no admin | TRANSCRICAO; CODIGO | [09:36] Larissa; [09:37] Sofia; src/middlewares/auth.middleware.ts:27; src/middlewares/auth.middleware.ts:49 |
| FDD-INT-05 | docs/FDD.md | Integração | Validação Zod pelo validate middleware existente | TRANSCRICAO; CODIGO | [09:23] Sofia; [09:30] Larissa; src/middlewares/validate.middleware.ts:11 |
| FDD-INT-06 | docs/FDD.md | Integração | Composição em buildControllers e montagem das rotas em /api/v1, incluindo /customers/:customerId/webhooks | CODIGO | src/app.ts:26; src/routes/index.ts:21; src/modules/customers/customer.routes.ts:12 |
| FDD-INT-07 | docs/FDD.md | Integração | src/worker.ts espelha server.ts com PrismaClient próprio por processo | TRANSCRICAO; CODIGO | [09:11] Larissa; [09:30] Bruno; src/server.ts; src/config/database.ts:4 |
| FDD-INT-08 | docs/FDD.md | Integração | Novas variáveis de ambiente no envSchema e .env.example | CODIGO | src/config/env.ts:3; .env.example |
| FDD-INT-09 | docs/FDD.md | Integração | Reuso do logger Pino com child e redaction de secret | TRANSCRICAO; CODIGO | [09:29] Bruno; src/shared/logger/index.ts:4 |
| FDD-INT-10 | docs/FDD.md | Integração | Migração Prisma com novos models e relação em Customer em UUID | TRANSCRICAO; CODIGO | [09:51] Larissa; prisma/schema.prisma:40 |
| FDD-INT-11 | docs/FDD.md | Integração | Listagens paginadas com helper paginated existente | CODIGO | src/shared/http/response.ts:22 |
| FDD-INT-12 | docs/FDD.md | Integração | Scripts worker e worker:dev no package.json compilados pelo build existente | TRANSCRICAO; CODIGO | [09:11] Larissa; package.json:10; tsconfig.build.json |
| FDD-INT-13 | docs/FDD.md | Integração | tests/setup.ts limpa tabelas de webhook antes de customers | CODIGO | tests/setup.ts:9 |
| FDD-DEP-01 | docs/FDD.md | Dependência | Sem novas dependências: fetch e crypto do Node 20, uuid, Zod e Pino existentes | TRANSCRICAO; CODIGO | [09:29] Bruno; package.json:7; src/middlewares/request-logger.middleware.ts:2 |
| FDD-DEP-02 | docs/FDD.md | Dependência | MySQL existente e mesma DATABASE_URL com migração aditiva | TRANSCRICAO; CODIGO | [09:07] Diego; [09:30] Bruno; docker-compose.yml |
| FDD-DEP-03 | docs/FDD.md | Dependência | Contrato de PATCH /orders/:id/status preservado | CODIGO | src/modules/orders/order.routes.ts:19 |
| FDD-DEP-04 | docs/FDD.md | Dependência | Ordem de deploy migração, API e worker sem perda de eventos | TRANSCRICAO | [09:06] Diego; [09:11] Diego |
| FDD-DEP-05 | docs/FDD.md | Dependência | Exatamente uma instância do worker | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| FDD-DEP-06 | docs/FDD.md | Dependência | Clientes expõem HTTPS, validam assinatura e deduplicam, documentado no portal | TRANSCRICAO | [09:20] Sofia; [09:25] Diego; [09:26] Marcos |
| FDD-DEP-07 | docs/FDD.md | Dependência | Revisão de segurança de no mínimo 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia; [09:49] Sofia |
| FDD-CA-01 | docs/FDD.md | Critério de aceitação | Mudança assinada por 2 webhooks gera 2 linhas com mesmo event_id | TRANSCRICAO | [09:06] Diego; [09:25] Diego |
| FDD-CA-02 | docs/FDD.md | Critério de aceitação | Status sem interessado não gera linha | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-03 | docs/FDD.md | Critério de aceitação | Falha na outbox faz rollback de status, histórico e estoque | TRANSCRICAO; CODIGO | [09:40] Bruno; src/modules/orders/order.service.ts:131 |
| FDD-CA-04 | docs/FDD.md | Critério de aceitação | Cliente fora do ar não afeta PATCH de status | TRANSCRICAO | [09:04] Bruno |
| FDD-CA-05 | docs/FDD.md | Critério de aceitação | Tick entrega evento e marca entregue com delivery SUCCESS | TRANSCRICAO | [09:08] Diego |
| FDD-CA-06 | docs/FDD.md | Critério de aceitação | Requisição contém os headers definidos | TRANSCRICAO | [09:44] Diego; [09:45] Diego |
| FDD-CA-07 | docs/FDD.md | Critério de aceitação | Assinatura confere com secret atual e anterior no grace period | TRANSCRICAO | [09:22] Sofia |
| FDD-CA-08 | docs/FDD.md | Critério de aceitação | Falhas agendam retries em 1m, 5m, 30m, 2h e 12h | TRANSCRICAO | [09:17] Larissa |
| FDD-CA-09 | docs/FDD.md | Critério de aceitação | Falha final move para DLQ e remove da outbox | TRANSCRICAO | [09:18] Diego |
| FDD-CA-10 | docs/FDD.md | Critério de aceitação | Payload grande, webhook inativo ou sem secret vão direto para DLQ | TRANSCRICAO | [09:24] Larissa |
| FDD-CA-11 | docs/FDD.md | Critério de aceitação | Replay ADMIN 202, repetido 409 e OPERATOR 403 | TRANSCRICAO; CODIGO | [09:36] Larissa; src/middlewares/auth.middleware.ts:49 |
| FDD-CA-12 | docs/FDD.md | Critério de aceitação | URL http recusada, secret só na criação | TRANSCRICAO | [09:23] Sofia; [09:31] Marcos |
| FDD-CA-13 | docs/FDD.md | Critério de aceitação | Rotação devolve nova secret uma vez e mantém a anterior válida por 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-14 | docs/FDD.md | Critério de aceitação | Deliveries com últimos 100 e dados de resposta | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-15 | docs/FDD.md | Critério de aceitação | Eventos do mesmo pedido chegam em ordem | TRANSCRICAO | [09:12] Larissa; [09:12] Diego |
| FDD-CA-16 | docs/FDD.md | Critério de aceitação | Linha processando órfã é recuperada na partida | TRANSCRICAO | [09:11] Diego |
| FDD-CA-17 | docs/FDD.md | Critério de aceitação | Nenhum log contém secret em claro | TRANSCRICAO | [09:22] Diego |
| FDD-CA-18 | docs/FDD.md | Critério de aceitação | Lint e testes passam sem novas dependências | TRANSCRICAO; CODIGO | [09:29] Bruno; package.json:17 |
| FDD-CA-19 | docs/FDD.md | Critério de aceitação | DELETE faz soft delete e preserva entregas e DLQ do webhook | TRANSCRICAO | [09:33] Bruno; [09:18] Diego |
| FDD-RSC-01 | docs/FDD.md | Risco | Transação de changeStatus mais longa com consulta e insert extras | TRANSCRICAO; CODIGO | [09:34] Bruno; src/modules/orders/order.service.ts:131 |
| FDD-RSC-02 | docs/FDD.md | Risco | Cliente lento atrasa outros no single-worker sequencial | TRANSCRICAO | [09:42] Diego; [09:12] Diego |
| FDD-RSC-03 | docs/FDD.md | Risco | Duas instâncias do worker quebram ordem e duplicam envios | TRANSCRICAO | [09:12] Diego |
| FDD-RSC-04 | docs/FDD.md | Risco | Vazamento da chave de cifra expõe todas as secrets | TRANSCRICAO | [09:46] Sofia |
| FDD-RSC-05 | docs/FDD.md | Risco | Secret aparecer em log | TRANSCRICAO | [09:22] Diego |
| FDD-RSC-06 | docs/FDD.md | Risco | Rajada de eventos para um cliente | TRANSCRICAO | [09:38] Diego |
| FDD-RSC-07 | docs/FDD.md | Risco | Crescimento contínuo de outbox e deliveries | TRANSCRICAO | [09:08] Diego |
| FDD-RSC-08 | docs/FDD.md | Risco | Cliente sem dedup processa duplicata | TRANSCRICAO | [09:24] Diego; [09:26] Marcos |
| FDD-RSC-09 | docs/FDD.md | Risco | Prazo de 3 sprints com revisão de segurança no fim | TRANSCRICAO | [09:45] Marcos; [09:46] Larissa; [09:47] Larissa |
| FDD-Q-01 | docs/FDD.md | Questão em aberto | 5 tentativas versus 5 intervalos somando 15 h, resolvida como 6 chamadas | TRANSCRICAO | [09:15] Diego; [09:17] Diego; [09:17] Larissa |
| FDD-Q-02 | docs/FDD.md | Questão em aberto | Ordem por pedido pode quebrar quando evento anterior está em retry | TRANSCRICAO | [09:12] Diego; [09:17] Diego |
| FDD-Q-03 | docs/FDD.md | Questão em aberto | X-Timestamp fora da assinatura que cobre só o corpo | TRANSCRICAO | [09:22] Sofia; [09:44] Diego |
| FDD-Q-04 | docs/FDD.md | Questão em aberto | SSRF com URL HTTPS apontando para host interno | TRANSCRICAO | [09:23] Sofia; [09:46] Sofia |
| FDD-Q-05 | docs/FDD.md | Questão em aberto | customerId no body ou path sem vínculo usuário-customer e permissões a endurecer | TRANSCRICAO | [09:32] Larissa; [09:37] Sofia |
| FDD-Q-06 | docs/FDD.md | Questão em aberto | Proteção da secret em repouso não definida; proposta AES-256-GCM para a revisão de segurança | TRANSCRICAO | [09:22] Diego; [09:46] Sofia |
| FDD-Q-07 | docs/FDD.md | Questão em aberto | Paralelismo por pedido no worker adiado; avaliar após medir duração das chamadas | TRANSCRICAO | [09:13] Diego; [09:42] Diego |
| FDD-Q-08 | docs/FDD.md | Questão em aberto | Comportamento de nova rotação durante o grace period de 24 h não definido | TRANSCRICAO | [09:21] Sofia |
| FDD-PLAN-01 | docs/FDD.md | Escopo | Sprint 1 modelagem de outbox e DLQ | TRANSCRICAO | [09:46] Larissa |
| FDD-PLAN-02 | docs/FDD.md | Escopo | Sprint 2 worker e retry | TRANSCRICAO | [09:46] Larissa |
| FDD-PLAN-03 | docs/FDD.md | Escopo | Sprint 3 CRUD, integração em changeStatus, HMAC e revisão de segurança | TRANSCRICAO | [09:46] Larissa; [09:46] Sofia; [09:47] Larissa |
