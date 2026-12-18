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

## Entradas
1. **Transcrição** (obrigatória): o arquivo indicado pelo usuário. Se ele não indicar, peça.
2. **Código do projeto** (opcional): serve só para confirmar ou rastrear itens, como uma regra de negócio que já existe ou o comportamento atual. Nunca use o código para descrever a solução.
3. **Outros documentos do pacote** (opcional): RFC, ADRs e FDD já produzidos. Servem para manter o PRD coerente com eles e para listar decisões já tomadas, mas não são origem: cada item continua rastreado à transcrição ou ao código.
4. **TRACKER**: `docs/TRACKER.md`, conforme a skill `tracker`.

## Saídas
- **PRD** em `docs/PRD.md`, ou no caminho que o usuário indicar.
- **TRACKER** criado ou atualizado conforme a skill `tracker`.

## Passos
1. Localize as entradas (transcrição, código relevante, documentos já produzidos, TRACKER).
2. Leia a transcrição inteira e extraia: contexto, problema e evidência, público e cenários, objetivos e métricas, escopo, fora de escopo, requisitos funcionais e não funcionais, decisões e trade-offs, dependências, riscos, critérios de aceitação e o que for dito sobre testes e validação.
3. Para cada item, identifique a origem: fala da transcrição (`[hh:mm] Nome`) e/ou arquivo do código. Um item sem origem não entra no PRD. Uma questão em aberto só entra se a transcrição ou o código tiver levantado a dúvida, a ambiguidade ou a lacuna; essa fala ou arquivo é a origem dela.
4. Escreva o PRD na estrutura abaixo.
5. Registre a origem de cada item no TRACKER, seguindo a skill `tracker`.
6. Execute a verificação final.
7. Responda ao usuário com: caminho dos arquivos, valor de `ready` e a lista de questões em aberto, se houver.

## Regras
1. Use apenas informações presentes na transcrição ou no código. Não invente dados, números, prazos, nomes ou decisões.
2. Uma informação ausente, ambígua, contraditória ou só sugerida sem confirmação NÃO deve ser preenchida: escreva `[A DEFINIR – ver PRD-Q-NN]` no ponto do PRD e registre a questão.
3. Se a transcrição e o código divergirem, registre o caso como questão em aberto.
4. A transcrição NÃO entra no PRD: nada de trechos, citações ou referências de linha. Toda a rastreabilidade fica no TRACKER.
5. Não descreva a implementação: nada de tabelas, colunas, endpoints, nomes de classes, arquivos, headers ou fluxos internos. Isso fica no RFC, nos ADRs e no FDD.
6. Decisões e requisitos não funcionais entram em linguagem de produto: o que foi decidido e o efeito para o cliente ou para o negócio (ex.: "o cliente pode receber o mesmo evento mais de uma vez e deve tratar duplicidade"), não o mecanismo. Valores acordados na reunião (latência, tentativas, janelas, limites) podem ser citados.
7. Comece pelo problema e pela evidência, não pela solução.
8. Requisitos devem ser verificáveis. Termos vagos ("rápido", "fácil", "robusto") sem critério viram questão em aberto.
9. Deixe explícito o que está fora do escopo, separando o que foi descartado do que foi adiado.
10. Seja objetivo: frases curtas e sem repetição. Não repita no PRD o que é papel de outro documento.

## IDs dos itens
Todo item do PRD tem um ID único em todo o TRACKER, que é a chave usada nele (ver skill `tracker`).

| Seção | Prefixo | Tipo no TRACKER |
|---|---|---|
| 1. Resumo e contexto | PRD-CTX | Contexto |
| 2. Problema e motivação | PRD-PRB | Contexto |
| 3. Público-alvo e cenários de uso | PRD-PUB / PRD-CEN | Público / Cenário de uso |
| 4. Objetivos e métricas de sucesso | PRD-OBJ / PRD-MET | Objetivo / Métrica |
| 5.1 Escopo incluso | PRD-ESC | Escopo |
| 5.2 Fora de escopo | PRD-FES | Fora de escopo |
| 6. Requisitos funcionais | PRD-FR | Requisito Funcional |
| 7. Requisitos não funcionais | PRD-NFR | Requisito Não Funcional |
| 8. Decisões e trade-offs | PRD-DEC / PRD-TRD | Decisão / Trade-off |
| 9. Dependências | PRD-DEP | Dependência |
| 10. Riscos e mitigação | PRD-RSC | Risco |
| 11. Critérios de aceitação | PRD-CA | Critério de aceitação |
| 12. Estratégia de testes e validação | PRD-TST | Estratégia de teste |
| 13. Questões em aberto | PRD-Q | Questão em aberto |

Formato: prefixo + hífen + dois dígitos (`PRD-FR-01`, `PRD-OBJ-02`, `PRD-Q-01`). Escreva o ID no início de cada item do PRD.

## Estrutura do PRD

O arquivo DEVE começar na primeira linha com o front matter YAML:

```yaml
---
kind: prd
name: prd-<slug-curto-da-iniciativa>
ready: false            # true somente se open_questions = 0
open_questions: 0       # quantidade de itens na seção 13
version: "0.1"
date: "AAAA-MM-DD"      # data da conversa; se não informada, "A DEFINIR"
owner: "<PM/PO responsável ou A DEFINIR>"
participants:
  - "<nome ou área>"
tracker: docs/TRACKER.md
sources_mtime:
  <caminho da transcrição>: "<data de modificação, ISO 8601>"
  <arquivo de código citado>: "<data de modificação, ISO 8601>"
---

# <Título da iniciativa> — PRD
```

Regras do front matter:
- `ready` é a flag principal: `true` somente se não houver questões em aberto.
- `name` em kebab-case, sem acentos.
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
- Pelo menos uma métrica com meta quantitativa e prazo (`PRD-MET-NN`), sempre com origem na transcrição ou no código. Se a reunião não deu número, a meta vira `[A DEFINIR – ver PRD-Q-NN]`.
- Guardrails: o que não pode piorar.

### 5. Escopo
#### 5.1 Incluso
O que a iniciativa entrega.
#### 5.2 Fora de escopo
O que, explicitamente, não será feito agora. Pelo menos 2 itens descartados ou adiados na reunião. Para cada um, indique se foi **descartado** ou **adiado** (e para quando, se dito).

### 6. Requisitos funcionais
Liste todos os requisitos funcionais discutidos; espera-se pelo menos 8. Para cada um:
- ID (`PRD-FR-01`...)
- User story: "Como [usuário], quero [ação] para [benefício]"
- Prioridade: P0 (obrigatório), P1 (importante), P2 (desejável)

### 7. Requisitos não funcionais
Desempenho/latência, confiabilidade e garantia de entrega, segurança, limites, auditoria, compatibilidade. Cada um com critério mensurável quando a reunião deu um valor.

### 8. Decisões e trade-offs principais
Decisões já tomadas que afetam produto, cliente ou negócio, cada uma com o trade-off aceito (o que se ganha e o que se abre mão). Uma ou duas frases por decisão; o detalhe técnico fica nos ADRs. Se os ADRs já existirem, referencie-os pelo ID (`ADR-NNN`).

### 9. Dependências
Áreas, sistemas, times ou terceiros dos quais a iniciativa depende (ex.: revisão de segurança, documentação para clientes, comunicação com clientes).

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

### 13. Questões em aberto
Inclua esta seção apenas se houver pendências. Para cada uma:
- ID (`PRD-Q-01`, `PRD-Q-02`...)
- Pergunta clara e objetiva
- Seção e itens afetados
- Por que bloqueia
- Quem provavelmente responde, se for possível identificar

## Verificação final
- O PRD começa exatamente com `---` e o front matter é YAML válido.
- As seções 1 a 12 existem, nesta ordem e com estes títulos.
- `open_questions` é igual ao número de itens da seção 13, e `ready: true` somente se for 0.
- Cada `[A DEFINIR – ver PRD-Q-NN]` tem uma questão correspondente, e vice-versa.
- Há pelo menos 8 requisitos funcionais (`PRD-FR`).
- Há pelo menos 1 métrica com meta quantitativa (`PRD-MET`).
- "Fora de escopo" tem pelo menos 2 itens, cada um marcado como descartado ou adiado.
- "Riscos" tem pelo menos 2 riscos, todos com probabilidade, impacto e mitigação.
- Todo requisito P0 é coberto por algum critério de aceitação.
- A verificação da skill `tracker` passa para este PRD.
- O PRD não contém trechos nem referências da transcrição.
- Nenhum trecho descreve COMO implementar.
