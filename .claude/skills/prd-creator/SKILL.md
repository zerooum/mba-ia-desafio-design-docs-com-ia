---
name: prd-creator
description: Gera um PRD rastreável a partir da transcrição de uma conversa.
disable-model-invocation: true
---

# PRD a partir de transcrição

Você atua como um Product Manager experiente. A tarefa é transformar a transcrição de uma conversa em um PRD rastreável. A rastreabilidade de cada item é registrada conforme a skill `tracker`.

## Princípios do PRD
- **Papel:** definir problema, público, escopo e métricas de sucesso.
- **Altura:** produto / negócio.
- **Pergunta que responde:** POR QUE e O QUÊ. Nunca COMO.
- **Documento vivo:** o PRD circula para revisão antes de tudo estar decidido. Pendências não impedem a revisão; elas ficam visíveis, com responsável e momento de decisão.

## Entradas
1. **Transcrição** (obrigatória): o arquivo indicado pelo usuário. Se ele não indicar, peça.
2. **Código do projeto** (opcional): serve só para confirmar ou rastrear itens, como uma regra de negócio que já existe ou o comportamento atual. Nunca use o código para descrever a solução.
3. **Outros documentos do pacote** (opcional): RFC, ADRs e FDD já produzidos. Servem para manter o PRD coerente com eles, listar decisões já tomadas e evitar questões que eles já responderam, mas não são origem: cada item continua rastreado à transcrição ou ao código.
4. **TRACKER**: `docs/TRACKER.md`, conforme a skill `tracker`.

## Saídas
- **PRD** em `docs/PRD.md`, ou no caminho que o usuário indicar.
- **TRACKER** criado ou atualizado conforme a skill `tracker`.

## Passos
1. Localize as entradas (transcrição, código relevante, documentos já produzidos, TRACKER).
2. Leia a transcrição inteira e extraia: contexto, problema e evidência, público e cenários, objetivos e métricas, escopo, fora de escopo, requisitos funcionais e não funcionais, decisões e trade-offs, dependências, riscos, critérios de aceitação e o que for dito sobre testes e validação.
3. Para cada item, identifique a origem: fala da transcrição (`[hh:mm] Nome`) e/ou arquivo do código. Um item sem origem não entra no PRD. Uma questão futura só entra se a transcrição ou o código tiver levantado a dúvida, a ambiguidade ou a lacuna; essa fala ou arquivo é a origem dela.
4. Antes de registrar uma questão, confira se RFC, ADRs ou FDD já a trataram. Se um deles a resolveu de forma coerente com a transcrição, use a resposta no PRD (com origem na transcrição) em vez de abrir a questão. Se ele só propôs algo pendente de validação, cite a proposta na questão.
5. Escreva o PRD na estrutura abaixo.
6. Registre a origem de cada item no TRACKER, seguindo a skill `tracker`.
7. Execute a verificação final.
8. Responda ao usuário com: caminho dos arquivos, `status` do PRD e a lista de questões futuras com status `Aberta`, se houver.

## Regras
1. Use apenas informações presentes na transcrição ou no código. Não invente dados, números, prazos, nomes ou decisões.
2. Uma informação ausente, ambígua, contraditória ou só sugerida sem confirmação NÃO deve ser preenchida: escreva `[A DEFINIR – ver PRD-Q-NN]` no ponto do PRD e registre a questão na seção 13.
3. Se a transcrição e o código divergirem, registre o caso como questão futura.
4. A transcrição NÃO entra no PRD: nada de trechos, citações ou referências de linha. Toda a rastreabilidade fica no TRACKER.
5. Não descreva a implementação: nada de tabelas, colunas, endpoints, nomes de classes, arquivos, headers ou fluxos internos. Isso fica no RFC, nos ADRs e no FDD.
6. Decisões e requisitos não funcionais entram em linguagem de produto: o que foi decidido e o efeito para o cliente ou para o negócio (ex.: "o cliente pode receber o mesmo evento mais de uma vez e deve tratar duplicidade"), não o mecanismo. Valores acordados na reunião (latência, tentativas, janelas, limites) podem ser citados.
7. Comece pelo problema e pela evidência, não pela solução.
8. Requisitos devem ser verificáveis. Termos vagos ("rápido", "fácil", "robusto") sem critério viram questão futura.
9. Deixe explícito o que está fora do escopo, separando o que foi descartado do que foi adiado.
10. Seja objetivo: frases curtas e sem repetição. Não repita no PRD o que é papel de outro documento.
11. Questões puramente técnicas (como implementar algo já decidido) ficam no RFC ou no FDD. No PRD entram só questões com efeito no cliente, no negócio, no escopo, no prazo ou nas métricas, descritas por esse efeito.

## IDs dos itens
Todo item do PRD tem um ID único em todo o TRACKER, que é a chave usada nele (ver skill `tracker`).

| Seção | Prefixo | Tipo no TRACKER |
|---|---|---|
| 1. Resumo e contexto | PRD-CTX | Contexto |
| 2. Problema e motivação | PRD-PRB | Contexto |
| 3. Público-alvo e cenários de uso | PRD-PUB / PRD-CEN | Público / Cenário de uso |
| 4. Objetivos e métricas de sucesso | PRD-OBJ / PRD-MET / PRD-GRD | Objetivo / Métrica / Métrica |
| 5.1 Escopo incluso | PRD-ESC | Escopo |
| 5.2 Fora de escopo | PRD-FES | Fora de escopo |
| 6. Requisitos funcionais | PRD-FR | Requisito Funcional |
| 7. Requisitos não funcionais | PRD-NFR | Requisito Não Funcional |
| 8. Decisões e trade-offs | PRD-DEC | Decisão |
| 9. Dependências | PRD-DEP | Dependência |
| 10. Riscos e mitigação | PRD-RSC | Risco |
| 11. Critérios de aceitação | PRD-CA | Critério de aceitação |
| 12. Estratégia de testes e validação | PRD-TST | Estratégia de teste |
| 13. Questões futuras | PRD-Q | Questão em aberto |

Formato: prefixo + hífen + dois dígitos (`PRD-FR-01`, `PRD-OBJ-02`, `PRD-Q-01`). Escreva o ID no início de cada item do PRD. IDs não são reaproveitados: uma questão respondida mantém o seu.

## Estrutura do PRD

O arquivo DEVE começar na primeira linha com o front matter YAML:

```yaml
---
kind: prd
name: prd-<slug-curto-da-iniciativa>
title: "<Título da iniciativa>"
status: "Rascunho"      # Rascunho | Em revisão | Aprovado
version: "0.1"
date: "AAAA-MM-DD"      # data da conversa; se não informada, "A DEFINIR"
owner: "<PM/PO responsável ou A DEFINIR>"
reviewers:
  - "<nome e papel>"
related:                # documentos do pacote que já existem
  rfc: docs/RFC.md
  adrs: docs/adrs/
  fdd: docs/FDD.md
tracker: docs/TRACKER.md
sources_mtime:
  <caminho da transcrição>: "<data de modificação, ISO 8601>"
  <arquivo de código citado>: "<data de modificação, ISO 8601>"
---

# <Título da iniciativa> — PRD
```

Regras do front matter:
- `status` começa em `Rascunho`. Passa a `Em revisão` quando o PRD é entregue para revisão. Só uma pessoa muda para `Aprovado`, nunca o produtor.
- `name` em kebab-case, sem acentos.
- `reviewers`: participantes da conversa, com papel.
- `related`: só documentos que existem; omita o campo se não houver nenhum.
- Valores desconhecidos recebem `"A DEFINIR"`.
- `sources_mtime` lista todos os arquivos usados como origem, para detectar quando o PRD ficou desatualizado.
- Não coloque nada antes do `---` inicial.

Seções, nesta ordem. Todas são obrigatórias, exceto a 13.

### 1. Resumo e contexto da feature
Resumo de 3 a 5 linhas: o que é a feature, para quem e por que agora. Situação atual do produto que motiva a iniciativa.

### 2. Problema e motivação
Qual a dor, quem é afetado e a evidência (pedido de clientes, impacto, custo, risco comercial, prazo).

### 3. Público-alvo e cenários de uso
- Personas ou áreas impactadas e o que cada uma precisa.
- Cenários de uso concretos, um por item (`PRD-CEN-NN`).

### 4. Objetivos e métricas de sucesso
- Objetivos de negócio (`PRD-OBJ-NN`).
- Métricas em tabela, ligadas ao objetivo que medem:

  | ID | Métrica | Objetivo | Linha de base | Meta | Prazo |
  |---|---|---|---|---|---|

  Pelo menos uma métrica com meta quantitativa, sempre com origem na transcrição ou no código. Linha de base, meta ou prazo não informados viram `[A DEFINIR – ver PRD-Q-NN]`; linha de base inexistente (comportamento novo) pode ser `Não se aplica`.
- Guardrails (`PRD-GRD-NN`): o que não pode piorar com a entrega, cada um verificável.

### 5. Escopo
#### 5.1 Incluso
O que a iniciativa entrega.
#### 5.2 Fora de escopo
O que, explicitamente, não será feito agora. Pelo menos 2 itens descartados ou adiados na reunião. Para cada um, indique se foi **descartado** ou **adiado** (e para quando, se dito).

### 6. Requisitos funcionais
Liste todos os requisitos funcionais discutidos; espera-se pelo menos 8. Em tabela, com:
- ID (`PRD-FR-01`...)
- User story: "Como [usuário], quero [ação] para [benefício]"
- Prioridade: P0 (obrigatório para o lançamento), P1 (importante), P2 (desejável). A prioridade reflete o que foi dito: decidido no resumo ou como obrigatório → P0.

### 7. Requisitos não funcionais
Desempenho/latência, confiabilidade e garantia de entrega, segurança, limites, auditoria, compatibilidade. Cada um com critério mensurável quando a reunião deu um valor.

### 8. Decisões e trade-offs principais
Decisões já tomadas que afetam produto, cliente ou negócio, cada uma com o trade-off aceito (o que se ganha e o que se abre mão). Uma ou duas frases por decisão; o detalhe técnico fica nos ADRs. Se os ADRs já existirem, referencie-os pelo ID com link (`[ADR-NNN](adrs/ADR-NNN-....md)`).

### 9. Dependências
Áreas, sistemas, times ou terceiros dos quais a iniciativa depende (ex.: revisão de segurança, documentação para clientes, comunicação com clientes), com o responsável quando dito.

### 10. Riscos e mitigação
Pelo menos 2 riscos. Para cada um, em tabela:

| ID | Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|---|

- Probabilidade e impacto: `Baixa`, `Média` ou `Alta`, justificados pelo que foi dito na reunião ou pelo código.
- Mitigação: a discutida na reunião. Se não houve, `[A DEFINIR – ver PRD-Q-NN]`.

### 11. Critérios de aceitação
Condições verificáveis para considerar a feature entregue, no formato Dado / Quando / Então. Cada critério indica os requisitos que cobre (ex.: `cobre PRD-FR-01, PRD-NFR-02`). Todo requisito P0 é coberto por pelo menos um critério.

### 12. Estratégia de testes e validação
Como o negócio vai validar que a feature atende: tipos de teste esperados (ponta a ponta, falha e reentrega, segurança), revisões obrigatórias antes do deploy e validação com clientes, sempre com base no que foi dito na reunião ou no que o projeto já usa.

### 13. Questões futuras
Inclua esta seção apenas se houver pendências. Ela registra o que ainda precisa ser decidido pelo negócio e mantém o histórico das respostas. Em tabela:

| ID | Questão | Itens afetados | Responsável | Decidir até | Status |
|---|---|---|---|---|---|

- **Questão:** pergunta clara e objetiva, descrita pelo efeito no cliente ou no negócio. Se outro documento do pacote já propôs uma resposta pendente de validação, cite-a em uma frase.
- **Itens afetados:** IDs do PRD que dependem da resposta.
- **Responsável:** quem decide, entre os participantes, pelo papel que tem na conversa. Se não for possível identificar, `A DEFINIR`.
- **Decidir até:** derivado dos itens afetados, sem inventar datas:
  - `Antes do desenvolvimento`: afeta requisito P0 ou critério de aceitação.
  - `Antes do lançamento`: afeta métrica, prazo, risco, dependência ou comunicação com clientes.
  - `Pós-lançamento`: trata de item adiado ou a observar em produção.
- **Status:** `Aberta` ou `Respondida`. Ao responder, não apague a linha: mude o status, substitua o `[A DEFINIR – ver PRD-Q-NN]` no texto pelo valor decidido e acrescente a resposta em uma linha abaixo da tabela (`PRD-Q-NN: <resposta>`), com origem no TRACKER.

## Verificação final
- O PRD começa exatamente com `---` e o front matter é YAML válido, sem os campos `ready` e `open_questions`.
- As seções 1 a 12 existem, nesta ordem e com estes títulos.
- Cada `[A DEFINIR – ver PRD-Q-NN]` aponta para uma questão `Aberta`, e toda questão `Aberta` é referenciada por pelo menos um `[A DEFINIR]` ou lista itens afetados que existem.
- Há pelo menos 8 requisitos funcionais (`PRD-FR`).
- Há pelo menos 1 métrica com meta quantitativa (`PRD-MET`).
- "Fora de escopo" tem pelo menos 2 itens, cada um marcado como descartado ou adiado.
- "Riscos" tem pelo menos 2 riscos, todos com probabilidade, impacto e mitigação.
- Todo requisito P0 é coberto por algum critério de aceitação.
- Nenhuma questão futura é puramente técnica nem já respondida por RFC, ADRs ou FDD de forma coerente com a transcrição.
- A verificação da skill `tracker` passa para este PRD.
- O PRD não contém trechos nem referências da transcrição.
- Nenhum trecho descreve COMO implementar.
