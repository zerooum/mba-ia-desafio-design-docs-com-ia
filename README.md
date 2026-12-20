# Da Reunião ao Documento: Design Docs Gerados por IA

## Sobre o Desafio

O desafio consiste em transformar uma transcrição de uma reunião em documentos técnicos utilizando a IA. A ideia principal é utilizar a IA para criar documentos que permitam o entendimento da necessidade, desde um nivel mais alto de negócio até o nível mais baixo, chegando em detalhes de implementação

## Ferramentas Utilizadas

- **Claude Code CLI**: utilizado na criação dos documentos.
- **Claude Code Desktop**: utilizado como ferramenta para revisar e aprofundar conceitos de design docs e transforma-los em conhecimento estruturado através de skills que auxiliaram a resolução do desafio.

## Workflow Adotado

1. Realizada uma analise simples sobre do que se tratava o projeto e sobre a transcrição, utilizando IA. 
Prompt: analise o codigo base do repositorio. Em seguida, analise @TRANSCRICAO.md. Por fim, me retorne um resumo sobre o projeto existente e qual discussão levantada na transcrição.

2. Realizada revisão de conceitos de PRD utilizando Claude Desktop. Em cima dos conceitos revisados, foi criada a skill prd-creator, decidindo mante-la como `disable-model-invocation: true`, permitindo apenas uso pelo usuario.

3. Criada a skill tracker fora do escopo e prd-creator, para ser utilizada na confecção de todos os documentos do desafio.

4. Foi realizada a verificação das skills prd-creator e tracker quanto as determinações do desafio, e realizado a refatoração de ambas.

5. Seguindo a sugestão de "ADR primeiro" foi realizada a criação dos ADR's utilizando a skill grill-me com plan mode ativado.

6. Realizada a construção do RFC com as seções obrigatórias.

7. Realizada a construção do FDD com as seções obrigatórias.

8. Refatoração da skill prd-creator e execução para criação do PRD com apoio dos documentos construidos previamente.

## Prompts Customizados

Prompt da construção dos ADR's
```
/grill-me Elaborar de 5 a 8 ADRs baseado na feature discutida em TRANSCRICAO.md e no código base do repositorio.

- Salvar os ADRs em docs/adrs
- Nome dos arquivos no formato ADR-NNN-titulo-em-kebab-case.md (ex: ADR-001-outbox-no-mysql.md)
- Seguir formato MADR
- No minimo as seguintes seções: Status, Contexto, Decisão, Alternativas Consideradas (pelo menos 1 alternativa real discutida ou plausível), Consequências (positivas e negativas, com trade-off explícito).
- Utilizar a skill de tracker para manter relação das decisões com a transcrição/código
```

Prompt de revisão final
```
# Revisão do pacote de design docs: Webhooks de Notificação de Pedidos

## Tarefa
Revise o pacote de documentação deste repositório e devolva um relatório curto em dois blocos:
1. Checklist dos critérios de aceite
2. Consistência entre documentos, transcrição e código

## Regras
- Só leitura: não crie nem edite arquivos. Entregue o relatório no corpo da resposta.
- Fontes da verdade: `TRANSCRICAO.md` para o que foi discutido e `src/` para o código.
- Em cada falha, aponte a evidência (`arquivo#seção`, `[hh:mm] Nome` ou caminho do arquivo).

Status: ✅ cumpre · ⚠️ parcial · ❌ não cumpre

## 1. Critérios de aceite

**PRD (`docs/PRD.md`)**
- Contém as seções: Resumo e contexto; Problema e motivação; Público-alvo e cenários; Objetivos e métricas; Escopo (incluso e fora de escopo); Requisitos funcionais; Requisitos não funcionais; Decisões e trade-offs; Dependências; Riscos e mitigação; Critérios de aceitação; Estratégia de testes
- ≥ 8 requisitos funcionais discutidos na reunião
- ≥ 1 objetivo com métrica e meta quantitativa
- "Fora de escopo" com ≥ 2 itens descartados ou adiados na reunião
- ≥ 2 riscos com probabilidade, impacto e mitigação

**RFC (`docs/RFC.md`)**
- Contém as seções: Metadados (autor, status, data, revisores = participantes da reunião); TL;DR; Contexto e problema; Proposta técnica; Alternativas consideradas; Questões em aberto; Impacto e riscos; Decisões relacionadas
- ≥ 2 alternativas descartadas na reunião, cada uma com o trade-off do descarte
- ≥ 2 questões em aberto (adiadas ou sem decisão na reunião)
- Links para ≥ 2 ADRs

**FDD (`docs/FDD.md`)**
- Contém as seções: Contexto; Objetivos técnicos; Escopo e exclusões; Fluxos (outbox, worker, retry, DLQ); Contratos públicos; Matriz de erros; Resiliência; Observabilidade; Dependências; Critérios de aceite técnicos; Riscos; Integração com o sistema existente
- ≥ 4 endpoints HTTP com request, response e status codes
- Códigos de erro com prefixo `WEBHOOK_`
- "Integração com o sistema existente" cita ≥ 4 caminhos de arquivo reais
- Observabilidade cita métricas, logs e tracing

**ADRs (`docs/adrs/`)**
- De 5 a 8 arquivos com nome `ADR-NNN-titulo-em-kebab-case.md`
- Cada um tem Status, Contexto, Decisão, Alternativas Consideradas, Consequências
- Cobrem ≥ 5 destas decisões: Outbox no MySQL; Retry com backoff e DLQ; HMAC-SHA256 com secret por endpoint; At-least-once com `X-Event-Id`; Worker separado em polling; Reuso dos padrões do projeto
- ≥ 1 ADR referencia arquivos, módulos ou classes do código

**Tracker (`docs/TRACKER.md`)**
- Tabela com as colunas `ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização`
- ≥ 80% dos itens dos documentos têm linha no tracker
- ≥ 70% das linhas com Fonte = `TRANSCRICAO` e timestamp `[hh:mm] Nome`
- ≥ 5 linhas com Fonte = `CODIGO` e caminho real

**README (`README.md`)**
- Contém as seções: Sobre o desafio; Ferramentas de IA; Workflow; Prompts customizados; Iterações e ajustes; Como navegar a entrega
- ≥ 1 ferramenta de IA listada
- ≥ 2 prompts em blocos de código
- ≥ 2 iterações ou ajustes concretos

## 2. Consistência
Verifique se:
- algum requisito, decisão ou restrição contradiz o que foi dito na transcrição;
- algum item descartado ou adiado na reunião aparece como requisito;
- algum documento cita arquivo, classe ou método que não existe no código;
- a mesma informação (ex.: nº de retries, backoff, timeout, headers) aparece com valores diferentes em documentos diferentes;
- os timestamps do tracker existem na transcrição.

## Formato da resposta

# Relatório de Revisão

**Resultado:** X de N critérios ✅ · Y ⚠️ · Z ❌

## Critérios de aceite
| Documento | Critério | Status | Observação |
|---|---|---|---|

## Consistência
| Documento#seção | Problema | Fonte |
|---|---|---|

Se não houver problemas, escreva "Nenhuma inconsistência encontrada."

## Ajustes sugeridos
- [ ] ação curta (apenas para itens ⚠️ ou ❌)
```

## Iterações e ajustes

- Foi necessário ajuste no RFC, onde a IA criou a seção metadados e o frontmatter com o mesmo conteúdo. Mantive apenas o frontmatter. O mesmo ajuste foi realizado nas ADR's que continham "status" como uma seção e no frontmatter.
- Revisão final com IA (prompt de revisão acima), que apontou inconsistências entre documentos, transcrição e código. Correções aplicadas:
  - **Número de tentativas:** RFC e ADR-003 diziam "5 tentativas", o FDD implementava 6 chamadas e o PRD deixava em aberto. Padronizado como **1 envio inicial + 5 retentativas**, única leitura em que os intervalos 1m/5m/30m/2h/12h se aplicam e somam ~15 h ([09:17]). PRD-Q-03 e FDD-Q-01 marcadas como resolvidas.
  - **Paralelismo no worker:** o FDD agrupava eventos por `order_id` em paralelo, o que antecipava o particionamento adiado na reunião ([09:13]). O worker voltou a processar o batch em sequência; o paralelismo virou a questão FDD-Q-07.
  - **Identificação do customer:** o RFC tratava como aberta e o FDD usava query string, fora das opções citadas ("body ou path", [09:32]). Definido: body no cadastro e path na listagem (`GET /api/v1/customers/:customerId/webhooks`). RFC-Q-06 removida e decisão registrada em RFC-PROP-10.
  - **DELETE de webhook:** a remoção física com cascade apagava a DLQ, que a reunião definiu como evidência ([09:18]). Trocado por soft delete (FDD-DADOS-08, FDD-CA-19).
  - **Prazo:** o RFC citava "fim do trimestre" e "fim de novembro" como fatos separados; agora os dois aparecem como data a confirmar, como no PRD-Q-01.
  - **Itens sem origem na transcrição:** a cifra AES-256-GCM e a recusa de nova rotação durante o grace period estavam rastreadas em falas que não as continham. Viraram as questões FDD-Q-06 e FDD-Q-08, e o erro `WEBHOOK_SECRET_ROTATION_IN_PROGRESS` saiu da matriz.
  - **Ajustes menores:** referência de linha corrigida no tracker (ADR-001-Q-01).

## Como navegar a entrega

Ordem de leitura sugerida, do negócio à implementação:

| Ordem | Documento | Pergunta que responde |
|---|---|---|
| 1 | [PRD](docs/PRD.md) | Por que e o quê: problema, público, escopo, métricas e critérios de aceitação |
| 2 | [RFC](docs/RFC.md) | Como pretendemos resolver: proposta, alternativas descartadas e questões em aberto |
| 3 | [ADRs](docs/adrs/) | Por que cada decisão foi tomada assim (ADR-001 a ADR-008) |
| 4 | [FDD](docs/FDD.md) | Como construir: modelo de dados, fluxos, contratos, erros, observabilidade e integração com o código |
| 5 | [Tracker](docs/TRACKER.md) | De onde veio cada item: cada ID dos documentos aponta para `[hh:mm] Nome` da [transcrição](TRANSCRICAO.md) ou para um arquivo do código |

Cada item dos documentos começa com um ID (ex.: `PRD-FR-01`, `FDD-CONTRATO-02`). Para conferir a origem de um item, busque o ID no `docs/TRACKER.md`.
