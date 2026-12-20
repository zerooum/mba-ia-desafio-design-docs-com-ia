---
kind: prd
name: prd-webhooks-status-pedidos
title: "Notificação de mudança de status de pedidos via webhooks"
status: "Rascunho"
version: "0.1"
date: "A DEFINIR"
owner: "Marcos (Product Manager)"
reviewers:
  - "Larissa (Tech Lead)"
  - "Bruno (Engenheiro Pleno, time de Pedidos)"
  - "Diego (Engenheiro Sênior, time de Plataforma)"
  - "Sofia (Engenheira de Segurança)"
related:
  rfc: docs/RFC.md
  adrs: docs/adrs/
  fdd: docs/FDD.md
tracker: docs/TRACKER.md
sources_mtime:
  TRANSCRICAO.md: "2026-12-15T17:50:56-03:00"
  src/modules/orders/order.routes.ts: "2026-12-15T17:50:56-03:00"
  src/middlewares/auth.middleware.ts: "2026-12-15T17:50:56-03:00"
  prisma/schema.prisma: "2026-12-15T17:50:56-03:00"
  tests/orders.test.ts: "2026-12-15T17:50:56-03:00"
---

# Notificação de mudança de status de pedidos via webhooks — PRD

## 1. Resumo e contexto da feature

- **PRD-CTX-01** A plataforma permite consultar e mudar o status dos pedidos, mas não avisa ninguém quando o status muda: quem precisa saber tem de consultar a lista de pedidos de tempos em tempos.
- **PRD-CTX-02** A feature passa a notificar ativamente clientes B2B, em menos de 10 segundos, sempre que um pedido deles muda de status, em endereços que eles mesmos cadastram e configuram. Entra agora porque três clientes pediram formalmente e um deles condiciona a permanência à entrega.

## 2. Problema e motivação

- **PRD-PRB-01** Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) fizeram pedido formal para serem notificados quando o status dos seus pedidos muda. Hoje eles consultam a plataforma periodicamente, o que deixa a integração lenta e cara para eles.
- **PRD-PRB-02** Risco comercial: a Atlas sinalizou que pode migrar para um concorrente se a funcionalidade não for entregue no prazo.
- **PRD-PRB-03** Para esses clientes, "tempo real" é qualquer aviso em menos de 10 segundos, sem precisar atualizar manualmente.

## 3. Público-alvo e cenários de uso

### Público

- **PRD-PUB-01** Clientes B2B integrados à plataforma: precisam saber rápido que um pedido mudou, confiar que o aviso veio da plataforma e lidar com avisos repetidos.
- **PRD-PUB-02** Usuários da plataforma que representam o cliente: cadastram e mantêm os webhooks pela API, sem painel visual.
- **PRD-PUB-03** Administradores da plataforma: reprocessam avisos que falharam de vez, com registro de quem o fez.
- **PRD-PUB-04** Operação de pedidos: a mudança de status não pode ficar mais lenta nem falhar por causa de um cliente lento ou fora do ar.

### Cenários de uso

- **PRD-CEN-01** Um cliente cadastra um webhook que só quer saber quando o pedido vira enviado (SHIPPED) ou entregue (DELIVERED) e não recebe os demais status.
- **PRD-CEN-02** Um pedido muda para pago, em processamento e enviado em sequência rápida; o cliente recebe os três avisos na ordem em que aconteceram.
- **PRD-CEN-03** O sistema do cliente fica duas horas fora do ar por manutenção planejada; quando volta, recebe os avisos pendentes sem intervenção.
- **PRD-CEN-04** Um cliente vaza a chave do webhook em um log; ele pede uma chave nova e tem 24 horas para atualizar os sistemas dele sem perder avisos.
- **PRD-CEN-05** Um cliente com vários webhooks cadastrados identifica qual cadastro originou cada aviso.
- **PRD-CEN-06** Um cliente investiga um problema consultando os últimos avisos enviados a ele, com sucesso ou falha, conteúdo, resposta e tempo de resposta.
- **PRD-CEN-07** O cliente ficou fora do ar além da janela de retentativas; depois que ele volta, um administrador reenvia manualmente os avisos que falharam.
- **PRD-CEN-08** O cliente recebe o aviso de mudança e, se precisar dos itens do pedido, consulta o pedido na API.

## 4. Objetivos e métricas de sucesso

### Objetivos

- **PRD-OBJ-01** Avisar o cliente sobre mudanças de status em menos de 10 segundos, eliminando a necessidade de consultas periódicas.
- **PRD-OBJ-02** Atender os três clientes que pediram a funcionalidade e reter a Atlas, entregando no prazo combinado.
- **PRD-OBJ-03** Nenhum aviso perdido nem indevido: toda mudança efetivada gera aviso para quem se interessa, e mudança desfeita não gera aviso.
- **PRD-OBJ-04** Permitir que o cliente confirme que o aviso veio da plataforma e não foi adulterado.

### Métricas

| ID | Métrica | Objetivo | Linha de base | Meta | Prazo |
|---|---|---|---|---|---|
| **PRD-MET-01** | Tempo entre a mudança de status e o aviso ao cliente | PRD-OBJ-01 | Não se aplica (hoje não há aviso) | < 10 s | [A DEFINIR – ver PRD-Q-01] |
| **PRD-MET-02** | Clientes solicitantes recebendo avisos em produção | PRD-OBJ-02 | 0 | 3 (Atlas, MaxDistribuição, Nova Cargo) | [A DEFINIR – ver PRD-Q-01] |
| **PRD-MET-03** | Mudanças de status efetivadas sem aviso registrado para webhooks interessados | PRD-OBJ-03 | Não se aplica | 0 | [A DEFINIR – ver PRD-Q-01] |
| **PRD-MET-04** | Redução das consultas periódicas feitas pelos clientes | PRD-OBJ-01 | [A DEFINIR – ver PRD-Q-02] | [A DEFINIR – ver PRD-Q-02] | [A DEFINIR – ver PRD-Q-02] |

### Guardrails

- **PRD-GRD-01** A mudança de status de pedidos não passa a falhar nem a esperar por causa de um cliente lento ou fora do ar.
- **PRD-GRD-02** Nenhum aviso some em silêncio: o que falhar de vez fica guardado e pode ser reenviado.
- **PRD-GRD-03** Nenhum aviso é enviado para endereço sem conexão segura (HTTPS).

## 5. Escopo

### 5.1 Incluso

- **PRD-ESC-01** Aviso de saída (da plataforma para o cliente) a cada mudança de status de pedido.
- **PRD-ESC-02** Autoatendimento pela API: cadastrar, editar, remover e listar webhooks, escolhendo os status de interesse.
- **PRD-ESC-03** Histórico de entregas consultável pelo cliente.
- **PRD-ESC-04** Segurança do aviso: assinatura com chave exclusiva por webhook, troca de chave com convivência de 24 h e exigência de HTTPS.
- **PRD-ESC-05** Retentativas automáticas e reenvio manual por administrador dos avisos que falharam de vez.
- **PRD-ESC-06** Documentação de integração para os clientes no portal do desenvolvedor.

### 5.2 Fora de escopo

- **PRD-FES-01** Webhooks de entrada (cliente enviando eventos à plataforma). **Descartado**: os clientes só querem receber.
- **PRD-FES-02** Aviso por e-mail ao cliente quando o webhook dele falha repetidamente. **Adiado** para a próxima fase, depois de medir o impacto desta entrega.
- **PRD-FES-03** Painel visual para o cliente acompanhar seus webhooks. **Descartado** desta iniciativa: é projeto separado do time de frontend; nesta fase, só API.
- **PRD-FES-04** Limite de vazão de avisos por cliente. **Adiado**: observar em produção e decidir depois (PRD-Q-05).
- **PRD-FES-05** Arquivamento dos avisos já entregues. **Adiado**: fora do escopo desta feature.
- **PRD-FES-06** Várias instâncias de entrega em paralelo mantendo a ordem por pedido. **Adiado** para quando houver necessidade de escala.
- **PRD-FES-07** Garantia de entrega exatamente uma vez. **Descartado**: complexidade alta, exigiria coordenação com o cliente.
- **PRD-FES-08** Ordenação global entre pedidos diferentes. **Descartado**: os clientes não pediram.
- **PRD-FES-09** Restringir o cadastro de webhooks a perfis específicos. **Adiado**: por enquanto qualquer usuário autenticado gerencia; endurecer mais à frente.

## 6. Requisitos funcionais

| ID | User story | Prioridade |
|---|---|---|
| **PRD-FR-01** | Como usuário que representa o cliente, quero cadastrar um webhook informando o endereço de destino e os status de interesse, e receber na criação a chave gerada pela plataforma, para começar a receber avisos. | P0 |
| **PRD-FR-02** | Como usuário que representa o cliente, quero editar um webhook (endereço, status de interesse, ativo/inativo) para ajustar a integração. | P0 |
| **PRD-FR-03** | Como usuário que representa o cliente, quero remover um webhook para parar de receber avisos nele. | P0 |
| **PRD-FR-04** | Como usuário que representa o cliente, quero listar os webhooks de um cliente para saber o que está configurado. | P0 |
| **PRD-FR-05** | Como cliente, quero receber apenas os status que escolhi para cada webhook, para não processar avisos irrelevantes. | P0 |
| **PRD-FR-06** | Como cliente, quero receber a cada mudança de status um aviso com identificador do evento, tipo, data e hora, pedido (id e número), status anterior e novo, cliente e valor total, sem os itens, para atualizar meu sistema sem consultar a plataforma. | P0 |
| **PRD-FR-07** | Como cliente, quero verificar a assinatura de cada aviso com a chave do meu webhook, para garantir que veio da plataforma e não foi adulterado. | P0 |
| **PRD-FR-08** | Como cliente, quero pedir uma nova chave pela API e ter a antiga válida por mais 24 horas, para trocar a chave sem perder avisos. | P0 |
| **PRD-FR-09** | Como cliente, quero um identificador único por evento, igual em todo reenvio, para descartar avisos duplicados. | P0 |
| **PRD-FR-10** | Como cliente com vários webhooks, quero saber qual cadastro originou cada aviso, para direcionar o tratamento. | P1 |
| **PRD-FR-11** | Como cliente, quero saber o momento do envio de cada aviso, para poder detectar reenvios maliciosos se eu quiser. | P1 |
| **PRD-FR-12** | Como cliente, quero consultar os últimos 100 avisos enviados a um webhook, com sucesso ou falha, conteúdo, resposta e tempo de resposta, para investigar problemas sozinho. | P0 |
| **PRD-FR-13** | Como administrador, quero reenviar manualmente um aviso que esgotou as retentativas, para recuperar a entrega depois que o cliente voltou. | P0 |

## 7. Requisitos não funcionais

- **PRD-NFR-01 Latência:** o aviso sai em menos de 10 segundos após a mudança de status; a espera pela verificação de pendências é de até 2 segundos no pior caso, mais o tempo de resposta do cliente.
- **PRD-NFR-02 Consistência:** toda mudança de status efetivada gera o aviso para os webhooks interessados; se o aviso não puder ser registrado, a mudança de status é desfeita; mudança desfeita não gera aviso.
- **PRD-NFR-03 Isolamento:** a lentidão ou indisponibilidade de um cliente não afeta a mudança de status de nenhum pedido.
- **PRD-NFR-04 Garantia de entrega:** pelo menos uma vez. O cliente pode receber o mesmo aviso mais de uma vez e deve tratar duplicidade pelo identificador do evento.
- **PRD-NFR-05 Retentativas:** aviso que falha é reenviado em até 5 retentativas, além do envio inicial (6 envios no total), com intervalos de 1 min, 5 min, 30 min, 2 h e 12 h (quase 15 horas entre a primeira falha e o último envio); depois disso é considerado falha permanente e fica guardado, com o motivo, para reenvio manual.
- **PRD-NFR-06 Tempo de resposta do cliente:** o cliente tem até 10 segundos para responder; acima disso, conta como falha e entra nas retentativas.
- **PRD-NFR-07 Ordem:** os avisos de um mesmo pedido chegam na ordem em que as mudanças aconteceram [A DEFINIR – ver PRD-Q-04]; não há ordem garantida entre pedidos diferentes.
- **PRD-NFR-08 Conexão segura:** só são aceitos endereços HTTPS; um endereço HTTP é recusado no cadastro com erro de validação.
- **PRD-NFR-09 Chave exclusiva:** cada webhook tem chave própria; o vazamento de uma não expõe os demais clientes.
- **PRD-NFR-10 Tamanho do aviso:** limite de 64 KB; um aviso acima disso não é enviado nem truncado e é tratado como erro.
- **PRD-NFR-11 Auditoria:** todo reenvio manual registra o administrador que o fez.
- **PRD-NFR-12 Disponibilidade:** reinícios da API não interrompem o envio de avisos.
- **PRD-NFR-13 Fidelidade do conteúdo:** o aviso reflete o pedido no momento da mudança, mesmo que seja entregue horas depois.
- **PRD-NFR-14 Permissões:** gerenciar webhooks exige usuário autenticado (qualquer perfil); reenviar avisos que falharam exige perfil de administrador.

## 8. Decisões e trade-offs principais

- **PRD-DEC-01** O aviso é registrado junto com a mudança de status, no banco que já existe. Ganha-se a garantia de que nenhuma mudança fica sem aviso; aceita-se uma latência mínima e uma pequena carga extra na mudança de status. ([ADR-001](adrs/ADR-001-outbox-no-mysql.md))
- **PRD-DEC-02** Os envios são feitos por um processo dedicado, separado da API, que verifica pendências a cada 2 segundos. Ganha-se isolamento e continuidade em reinícios; aceita-se até 2 s de espera e um processo a mais para operar. ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md))
- **PRD-DEC-03** Retentativas com intervalos crescentes por cerca de 15 horas, depois reenvio só manual por administrador. Cobre manutenções longas do cliente sem deixar avisos pendurados para sempre; quem ficar fora mais tempo depende de ação manual. ([ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md))
- **PRD-DEC-04** Assinatura com chave exclusiva por webhook, gerada pela plataforma e trocável com 24 h de convivência. Isola vazamentos por cliente; exige que o cliente valide a assinatura. ([ADR-004](adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md))
- **PRD-DEC-05** Entrega "pelo menos uma vez" com identificador por evento, como no mercado. Simplifica a entrega; transfere ao cliente a responsabilidade de descartar duplicatas. ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md))
- **PRD-DEC-06** A feature reaproveita os padrões e a infraestrutura atuais, sem infraestrutura nova. Reduz custo e risco para um time pequeno; limita a escala a uma única instância de entrega. ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes.md))
- **PRD-DEC-07** O conteúdo do aviso é congelado no momento da mudança. O cliente recebe o estado correto daquela mudança; o aviso não traz atualizações posteriores do pedido. ([ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md))
- **PRD-DEC-08** Mudanças que nenhum webhook do cliente quer receber não geram aviso. Evita trabalho e armazenamento inúteis; o cliente recebe só o que escolheu. ([ADR-008](adrs/ADR-008-filtro-de-eventos-na-insercao-da-outbox.md))
- **PRD-DEC-09** Ordem garantida só por pedido, com uma única instância de entrega. Atende o que os clientes pediram; escalar a entrega no futuro exigirá rever essa garantia. ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md))

## 9. Dependências

- **PRD-DEP-01** Revisão de segurança pela Sofia, com no mínimo 2 dias úteis antes do deploy, focada na assinatura e na geração das chaves.
- **PRD-DEP-02** Documentação para clientes no portal do desenvolvedor, com destaque para duplicidade de avisos e integração via API. Responsável: Marcos.
- **PRD-DEP-03** Comunicação com os clientes e confirmação do prazo com a Atlas. Responsável: Marcos.
- **PRD-DEP-04** Adaptação dos clientes: expor endereço HTTPS, validar a assinatura e descartar duplicatas do lado deles.
- **PRD-DEP-05** Sessão de revisão do desenho da feature com Bruno e Diego antes do início do desenvolvimento. Responsável: Larissa.

## 10. Riscos e mitigação

| ID | Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|---|
| **PRD-RSC-01** | Não entregar no prazo e perder a Atlas para um concorrente. | Média: estimativa de 3 sprints com revisão de segurança no fim e prazo com duas referências diferentes. | Alta: ameaça explícita de migração. | Escopo enxuto (sem painel e sem e-mail), reuso do que já existe e prazo confirmado com a Atlas [A DEFINIR – ver PRD-Q-01]. |
| **PRD-RSC-02** | Cliente que não trata duplicidade processa o mesmo aviso duas vezes. | Média: a entrega admite repetição por definição. | Média: efeito no sistema do cliente. | Identificador único por evento e documentação em destaque no portal. |
| **PRD-RSC-03** | Cliente vaza a chave do webhook. | Média: já aconteceu com um cliente. | Alta: avisos falsos poderiam ser aceitos. | Chave exclusiva por webhook e troca com 24 h de convivência. |
| **PRD-RSC-04** | Cliente fora do ar por mais de ~15 h deixa de receber avisos automaticamente. | Baixa: indisponibilidade dessa duração já indica problema sério do cliente. | Média: avisos param até ação manual. | Avisos guardados e reenvio manual por administrador, com auditoria. |
| **PRD-RSC-05** | Rajada de avisos para um cliente com muitos pedidos mudando ao mesmo tempo. | Média: levantado como cenário real (50 pedidos em um minuto). | Média: pode sobrecarregar o cliente. | Observar em produção e implementar limite se virar problema (PRD-Q-05). |
| **PRD-RSC-06** | Escalar a entrega quebra a ordem dos avisos por pedido. | Baixa: não há plano de escalar agora. | Média: cliente receberia avisos fora de ordem. | Limitação conhecida e documentada; uma única instância de entrega nesta fase. |

## 11. Critérios de aceitação

- **PRD-CA-01** Dado um usuário autenticado, quando ele cadastra um webhook com endereço HTTPS e status de interesse, então o webhook é criado e a chave gerada é devolvida nessa resposta. Cobre PRD-FR-01, PRD-NFR-14.
- **PRD-CA-02** Dado um cadastro com endereço HTTP, quando é enviado, então é recusado com erro de validação. Cobre PRD-NFR-08.
- **PRD-CA-03** Dado um webhook existente, quando o usuário o edita, lista os webhooks do cliente ou o remove, então a alteração aparece na listagem e um webhook removido deixa de receber avisos. Cobre PRD-FR-02, PRD-FR-03, PRD-FR-04.
- **PRD-CA-04** Dado um webhook que escolheu apenas SHIPPED e DELIVERED, quando um pedido do cliente vira PAID, então nenhum aviso é enviado; quando vira SHIPPED, então o aviso chega em menos de 10 segundos com todos os campos combinados e sem os itens. Cobre PRD-FR-05, PRD-FR-06, PRD-NFR-01.
- **PRD-CA-05** Dado um aviso recebido, quando o cliente calcula a assinatura com a chave do seu webhook, então ela confere; com a chave de outro webhook, não confere. Cobre PRD-FR-07, PRD-NFR-09.
- **PRD-CA-06** Dado um pedido de nova chave, quando avisos são enviados nas 24 horas seguintes, então eles podem ser validados com a chave antiga e com a nova; depois das 24 horas, só com a nova. Cobre PRD-FR-08.
- **PRD-CA-07** Dado um aviso reenviado (por retentativa ou manualmente), quando o cliente o recebe, então o identificador do evento é o mesmo do envio original. Cobre PRD-FR-09, PRD-NFR-04.
- **PRD-CA-08** Dado um cliente fora do ar ou que demora mais de 10 segundos para responder, quando um pedido dele muda de status, então a mudança é concluída normalmente e o aviso é retentado nos intervalos 1 min, 5 min, 30 min, 2 h e 12 h. Cobre PRD-NFR-03, PRD-NFR-05, PRD-NFR-06, PRD-GRD-01.
- **PRD-CA-09** Dado um aviso que esgotou as retentativas, quando um administrador pede o reenvio, então o aviso volta a ser enviado e o administrador fica registrado; quando um usuário sem perfil de administrador tenta, então é negado. Cobre PRD-FR-13, PRD-NFR-11, PRD-NFR-14, PRD-GRD-02.
- **PRD-CA-10** Dado que o registro do aviso falhe durante uma mudança de status, quando a mudança é solicitada, então ela é desfeita por inteiro e nenhum aviso é enviado. Cobre PRD-NFR-02.
- **PRD-CA-11** Dado um webhook com avisos já enviados, quando o cliente consulta o histórico, então vê os últimos 100, com sucesso ou falha, conteúdo, resposta e tempo de resposta. Cobre PRD-FR-12.
- **PRD-CA-12** Dado um pedido que muda três vezes em sequência rápida, quando os avisos são entregues sem falha, então chegam na ordem das mudanças. Cobre PRD-NFR-07.
- **PRD-CA-13** Dado um aviso recebido, quando o cliente o inspeciona, então identifica o webhook que o originou e o momento do envio. Cobre PRD-FR-10, PRD-FR-11.
- **PRD-CA-14** Dado um aviso acima de 64 KB, quando chega a vez de enviá-lo, então ele não é enviado nem truncado e fica registrado como falha. Cobre PRD-NFR-10.
- **PRD-CA-15** Dado um aviso pendente de reenvio, quando o pedido é alterado antes da entrega, então o aviso entregue mostra o estado do momento da mudança notificada. Cobre PRD-NFR-13.
- **PRD-CA-16** Dado que a API seja reiniciada, quando há avisos pendentes, então eles continuam sendo enviados. Cobre PRD-NFR-12.

## 12. Estratégia de testes e validação

- **PRD-TST-01** Testes automatizados ponta a ponta, no mesmo padrão já usado no projeto para pedidos: mudança de status gerando o aviso, filtro por status e conteúdo do aviso.
- **PRD-TST-02** Testes de falha e reentrega: cliente fora do ar e lento, sequência de retentativas, falha permanente e reenvio manual.
- **PRD-TST-03** Revisão de segurança obrigatória antes do deploy, com no mínimo 2 dias úteis, cobrindo assinatura e geração das chaves.
- **PRD-TST-04** Revisão do desenho da feature por Bruno e Diego antes de começar o desenvolvimento.

## 13. Questões futuras

| ID | Questão | Itens afetados | Responsável | Decidir até | Status |
|---|---|---|---|---|---|
| **PRD-Q-01** | Qual é a data-alvo de lançamento? A Atlas falou em "fim do trimestre" e depois em "fim de novembro", e a estimativa é de 3 sprints; o prazo ainda será confirmado com a Atlas. | PRD-MET-01, PRD-MET-02, PRD-MET-03, PRD-RSC-01, PRD-DEP-03 | Marcos (PM) | Antes do lançamento | Aberta |
| **PRD-Q-02** | Como medir o impacto da entrega (ex.: queda das consultas periódicas dos clientes), com que linha de base e meta? A medição também decide quando avaliar o aviso por e-mail. | PRD-MET-04, PRD-FES-02 | Marcos (PM) | Antes do lançamento | Aberta |
| **PRD-Q-03** | "5 tentativas" com intervalos que somam quase 15 h: são 5 envios no total ou 1 envio inicial mais 5 retentativas? **Resolvida:** 1 envio inicial + 5 retentativas, a única leitura em que os 5 intervalos se aplicam e a janela chega a quase 15 h. | PRD-NFR-05, PRD-CA-08 | Diego (Eng. Sênior) e Larissa (Tech Lead) | Antes do desenvolvimento | Resolvida |
| **PRD-Q-04** | Se um aviso de um pedido está aguardando retentativa, o aviso seguinte do mesmo pedido pode chegar antes dele? Segurar o seguinte pode atrasá-lo por até ~15 h. O FDD propõe não segurar e orientar o cliente a reconciliar pelos status anterior e novo e pelo horário, pendente de validação com produto. | PRD-NFR-07, PRD-CA-12, PRD-DEC-09 | Marcos (PM) | Antes do desenvolvimento | Aberta |
| **PRD-Q-05** | A partir de que volume de avisos por cliente será preciso limitar a vazão? Ficou para observar em produção. | PRD-FES-04, PRD-RSC-05 | Larissa (Tech Lead) | Pós-lançamento | Aberta |
