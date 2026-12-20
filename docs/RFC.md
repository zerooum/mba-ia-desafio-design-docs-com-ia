---
título: Notificação de mudança de status de pedidos via webhooks
autor: Larissa (Tech Lead)
status: Em revisão
data: 2026-12-20
revisores: Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenharia de Segurança)
tracker: docs/TRACKER.md
---

# RFC: Notificação de mudança de status de pedidos via webhooks

## Metadados

| Campo | Valor |
|---|---|
| Autor | Larissa (Tech Lead) |
| Status | Em revisão |
| Data | 2026-12-20 |
| Revisores | Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenharia de Segurança) |
| Documentos relacionados | ADR-001 a ADR-008 (ver [Decisões relacionadas](#decisões-relacionadas)); detalhe de construção no FDD |

## Resumo executivo (TL;DR)

Clientes B2B hoje descobrem mudanças nos pedidos consultando a nossa API repetidamente, o que é lento e caro para eles, e um deles condiciona a permanência a uma solução até o fim do trimestre. Propomos **notificar ativamente o cliente, em menos de 10 segundos, sempre que um pedido dele mudar de status**, por meio de webhooks que ele mesmo cadastra e configura.

A proposta se apoia em quatro escolhas:

1. **Consistência primeiro:** o evento é registrado junto com a mudança de status, no banco que já temos. Se a mudança vale, o evento existe; se ela é desfeita, o evento some.
2. **Entrega desacoplada:** um processo dedicado faz os envios, de modo que um cliente lento ou fora do ar nunca afeta a operação de pedidos.
3. **Resiliência com limite:** retentativas espaçadas cobrem até ~15 horas de indisponibilidade; depois disso o evento fica guardado para reenvio manual e auditado.
4. **Confiança verificável:** cada envio é assinado com uma chave exclusiva do endpoint, e o cliente recebe um identificador por evento para descartar duplicatas.

Tudo sem infraestrutura nova, seguindo os padrões que o time já usa, com estimativa de três sprints incluindo revisão de segurança.

## Contexto e problema

- **RFC-CTX-01** Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para serem notificados quando o status dos seus pedidos muda. Hoje eles consultam a API de pedidos periodicamente, o que deixa a integração lenta e cara.
- **RFC-CTX-02** Para esses clientes, "tempo real" significa qualquer coisa abaixo de 10 segundos, sem precisar atualizar manualmente.
- **RFC-CTX-03** O fluxo é apenas de saída: nós notificamos os clientes, eles não enviam eventos para nós.
- **RFC-CTX-04** A mudança de status de um pedido já é uma operação pesada e transacional: atualiza o pedido, registra o histórico e movimenta estoque. Qualquer coisa que acrescentarmos ali afeta todos os pedidos.
- **RFC-CTX-05** O time é pequeno; operar infraestrutura nova tem custo alto para nós.
- **RFC-CTX-06** O histórico dos clientes mostra que endpoints ficam fora do ar por horas (já houve manutenção planejada de duas horas) e que secrets vazam (um cliente já vazou a sua em log).

**Problema:** como avisar cada cliente, em menos de 10 segundos, sobre as mudanças de status que lhe interessam, sem nunca perder ou inventar uma notificação, sem que a disponibilidade dos clientes afete a nossa operação de pedidos, e de forma que o cliente possa confiar na origem do que recebe?

### Objetivos

- **RFC-OBJ-01** Entregar a notificação de mudança de status em menos de 10 segundos, eliminando a necessidade de polling.
- **RFC-OBJ-02** Toda mudança de status efetivada gera notificação; nenhuma mudança desfeita gera notificação.
- **RFC-OBJ-03** O cliente consegue validar que a notificação veio da plataforma e que o conteúdo não foi adulterado.

## Proposta técnica

### Registro do evento junto com a mudança de status

- **RFC-PROP-01** Quando um pedido muda de status, o evento de notificação é registrado **na mesma transação**, no banco de dados que já usamos (padrão *transactional outbox*). Se a gravação do evento falhar, a mudança de status também é desfeita. Isso garante o RFC-OBJ-02 sem introduzir um sistema de mensageria. ([ADR-001](adrs/ADR-001-outbox-no-mysql.md))
- **RFC-PROP-02** O conteúdo do evento é **congelado no momento da mudança**: o cliente recebe o retrato do pedido naquele instante, mesmo que o envio aconteça horas depois. O conteúdo é enxuto (identificação do pedido, status anterior e novo, cliente e dados básicos); detalhes completos continuam disponíveis na API de pedidos. ([ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md))
- **RFC-PROP-03** Cada webhook escolhe os status que quer receber. Eventos sem nenhum interessado **nem chegam a ser registrados**. ([ADR-008](adrs/ADR-008-filtro-de-eventos-na-insercao-da-outbox.md))

### Entrega desacoplada

- **RFC-PROP-04** Um **processo dedicado**, separado da API, verifica os eventos pendentes a cada ~2 segundos e faz os envios. Reinícios ou deploys da API não interrompem as entregas, e um cliente lento não atrasa a operação de pedidos. ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md))
- **RFC-PROP-05** Com um único processo de entrega, os eventos de um mesmo pedido chegam na ordem em que aconteceram. Não oferecemos ordenação global entre pedidos diferentes, que os clientes não pediram. ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md))

### Resiliência a falhas do cliente

- **RFC-PROP-06** Envios que falham são retentados com intervalos crescentes, em até **5 tentativas ao longo de ~15 horas**. Esgotadas as tentativas, o evento sai da fila ativa e fica guardado, com o motivo da falha, para investigação e **reenvio manual por um administrador**, com registro de quem o fez. ([ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md))
- **RFC-PROP-07** A garantia de entrega é **pelo menos uma vez** (*at-least-once*): o cliente pode receber um mesmo evento mais de uma vez e usa um identificador único por evento para descartar duplicatas. Esse comportamento será documentado com destaque no portal do desenvolvedor. ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md))

### Segurança

- **RFC-PROP-08** Cada envio é **assinado** com uma chave secreta **exclusiva de cada endpoint**, gerada pela plataforma e entregue ao cliente no cadastro. O cliente pode trocar a chave pela API, e a antiga continua válida por 24 horas para uma migração sem perda de eventos. ([ADR-004](adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md))
- **RFC-PROP-09** Só aceitamos endpoints com conexão segura (HTTPS).

### Autoatendimento do cliente

- **RFC-PROP-10** O cliente gerencia os próprios webhooks pela nossa API (cadastrar, editar, remover e listar) e consulta o histórico das entregas feitas, com sucesso ou falha.

### Encaixe no sistema atual

- **RFC-PROP-11** A funcionalidade é construída como **mais um módulo**, seguindo os padrões de organização, erros, logs e autorização que o projeto já usa, sem bibliotecas nem infraestrutura novas. ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes.md))

### Fora de escopo

- **RFC-FES-01** Painel visual para o cliente acompanhar seus webhooks: é projeto separado do time de frontend. Nesta fase, apenas API.

## Alternativas consideradas

Todas discutidas e descartadas na reunião técnica.

| ID | Alternativa | Por que foi descartada (trade-off) |
|---|---|---|
| **RFC-ALT-01** | Enviar a notificação na hora, dentro da própria mudança de status | Menor latência possível, mas um cliente lento travaria a mudança de status de outros pedidos, e um cliente fora do ar nos forçaria a desfazer a mudança de status, o que é inaceitável. |
| **RFC-ALT-02** | Adotar um sistema de filas dedicado (ex.: Redis Streams) | Mais reatividade e escala, mas exige infraestrutura nova para um time pequeno ("overengineering"); o banco atual atende o requisito de menos de 10 s. |
| **RFC-ALT-03** | Acordar o processo de entrega por gatilho do banco, em vez de verificar periodicamente | Seria mais reativo, mas o banco não sabe notificar processos externos; exigiria improvisos, e a verificação a cada 2 s já cumpre o requisito. |
| **RFC-ALT-04** | Rodar as entregas dentro do processo da API | Um processo a menos, mas cada reinício ou deploy da API interromperia as entregas. |
| **RFC-ALT-05** | Política de retentativa diferente: só 3 tentativas, ou retentar indefinidamente | 3 tentativas desistem em ~30 min e não cobrem manutenções de horas; retentar para sempre deixa eventos pendurados indefinidamente quando o cliente some. |
| **RFC-ALT-06** | Uma única chave de assinatura para toda a plataforma | Trivial de implementar, mas um vazamento comprometeria todos os clientes, e trocar a chave afetaria todos ao mesmo tempo. |
| **RFC-ALT-07** | Garantir entrega exatamente uma vez (*exactly-once*) | Dispensaria a deduplicação no cliente, mas exige coordenação entre os dois lados e muito mais complexidade; o modelo *at-least-once* é o padrão de mercado. |
| **RFC-ALT-08** | Guardar só a referência ao pedido e montar o conteúdo na hora do envio | Ocupa menos espaço, mas o cliente poderia receber um estado posterior à mudança que está sendo notificada. |
| **RFC-ALT-09** | Registrar todos os eventos e filtrar por interesse só na hora do envio | Poupa uma consulta na mudança de status, mas enche a fila de eventos que ninguém vai receber e desperdiça trabalho de entrega. |

## Questões em aberto

- **RFC-Q-01** **Limitação de vazão por cliente.** Um cliente com muitos pedidos mudando de status ao mesmo tempo receberá uma rajada de chamadas. Ficou fora do escopo por ora: observar em produção e decidir depois.
- **RFC-Q-02** **Aviso ao cliente quando o webhook dele está falhando** (ex.: e-mail após falhas seguidas). Adiado para uma próxima fase, depois de medir o impacto da primeira entrega.
- **RFC-Q-03** **Escalar para mais de um processo de entrega.** Hoje a ordem por pedido depende de haver um único processo; como manter a ordem ao escalar (particionar por pedido ou travar por pedido) ficou para o futuro.
- **RFC-Q-04** **Retenção dos eventos já entregues.** Foi citado arquivamento após "uns 30 dias", mas o tema ficou fora do escopo desta feature e não há política definida.
- **RFC-Q-05** **Permissões do cadastro de webhooks.** Nesta fase, qualquer usuário autenticado pode gerenciar webhooks; endurecer essa regra ficou para mais adiante.
- **RFC-Q-06** **Como o cliente dono do webhook é identificado na API.** Ficou decidido que ele não vem do token de autenticação (que representa o operador), mas não se fechou a forma de informá-lo na requisição.

## Impacto e riscos

### Impacto

- **RFC-IMP-01** A mudança de status de pedidos passa a fazer um pouco mais de trabalho (consultar quem quer o evento e registrá-lo), dentro da mesma transação.
- **RFC-IMP-02** Surge um novo processo para implantar, operar e monitorar, ao lado da API.
- **RFC-IMP-03** Os clientes precisam validar a assinatura e descartar duplicatas do lado deles; isso será documentado no portal do desenvolvedor.
- **RFC-IMP-04** Estimativa de três sprints, incluindo ao final uma revisão de segurança de pelo menos dois dias úteis antes do deploy.

### Riscos

| ID | Risco | Mitigação / resposta |
|---|---|---|
| **RFC-RSC-01** | Prazo: a Atlas quer a funcionalidade até o fim de novembro e indicou que pode migrar para um concorrente. | Escopo enxuto (sem painel, sem e-mail), reuso dos padrões existentes e prazo confirmado com o cliente. |
| **RFC-RSC-02** | Clientes que não deduplicam podem processar o mesmo evento duas vezes. | Identificador único por evento e documentação em destaque no portal. |
| **RFC-RSC-03** | Vazamento da chave de assinatura por parte de um cliente. | Chave exclusiva por endpoint (impacto isolado) e troca de chave com convivência de 24 h. |
| **RFC-RSC-04** | Guardar as chaves dos clientes em nossa base aumenta a superfície de ataque. | Revisão de segurança dedicada da geração e do armazenamento das chaves antes do deploy. |
| **RFC-RSC-05** | Cliente fora do ar por mais de ~15 h deixa de receber eventos automaticamente. | Eventos guardados para reenvio manual por administrador, com auditoria. |
| **RFC-RSC-06** | Um único processo de entrega impõe um teto de vazão, e escalar quebra a ordem por pedido. | Aceito como limitação conhecida; evolução registrada em RFC-Q-03. |
| **RFC-RSC-07** | A tabela de eventos cresce continuamente sem política de retenção. | Indexação para leitura eficiente; retenção tratada em RFC-Q-04. |

## Decisões relacionadas

| ADR | Decisão |
|---|---|
| [ADR-001](adrs/ADR-001-outbox-no-mysql.md) | Padrão outbox no banco existente, atômico com a mudança de status |
| [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) | Processo de entrega separado, verificando pendências a cada 2 s |
| [ADR-003](adrs/ADR-003-retry-backoff-exponencial-e-dlq.md) | Retentativas com backoff exponencial (5 tentativas) e área de eventos falhos com reenvio manual |
| [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-por-endpoint.md) | Assinatura HMAC-SHA256 com chave por endpoint e rotação com convivência de 24 h |
| [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega *at-least-once* com identificador de evento para deduplicação |
| [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes.md) | Reuso máximo dos padrões existentes do projeto |
| [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md) | Conteúdo do evento congelado no momento do registro |
| [ADR-008](adrs/ADR-008-filtro-de-eventos-na-insercao-da-outbox.md) | Filtro de status de interesse aplicado no registro do evento |
