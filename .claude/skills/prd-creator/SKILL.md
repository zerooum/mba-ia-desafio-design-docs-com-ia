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
3. **TRACKER**: localize ou crie conforme a skill `tracker`.

## Saídas
- **PRD** em `docs/prd/<name>.md`, ou no caminho que o usuário indicar.
- **TRACKER** criado ou atualizado conforme a skill `tracker`.

## Passos
1. Localize as entradas (transcrição, código relevante, TRACKER).
2. Leia a transcrição inteira e extraia: problema e evidência, público, objetivos e métricas, escopo, fora do escopo, requisitos, restrições de negócio, dependências e riscos.
3. Para cada item, identifique a origem (trecho da transcrição e/ou arquivo e linha do código). Um item sem origem não entra no PRD como fato: ele vira questão em aberto.
4. Escreva o PRD na estrutura abaixo.
5. Registre a origem de cada item no TRACKER, seguindo a skill `tracker`.
6. Execute a verificação final.
7. Responda ao usuário com: caminho dos arquivos, valor de `ready` e a lista de questões em aberto, se houver.

## Regras
1. Use apenas informações presentes na transcrição ou no código. Não invente dados, números, prazos, nomes ou decisões.
2. Uma informação ausente, ambígua, contraditória ou só sugerida sem confirmação NÃO deve ser preenchida: escreva `[A DEFINIR – ver Qn]` no ponto do PRD e registre a questão.
3. Se a transcrição e o código divergirem, registre o caso como questão em aberto.
4. A transcrição NÃO entra no PRD: nada de trechos, citações ou referências de linha. Toda a rastreabilidade fica no TRACKER.
5. Não descreva a solução técnica (arquitetura, tecnologias, tabelas, APIs, telas). Registre apenas o que for restrição de negócio.
6. Comece pelo problema e pela evidência, não pela solução.
7. Requisitos devem ser verificáveis. Termos vagos ("rápido", "fácil", "robusto") sem critério viram questão em aberto.
8. Deixe explícito o que está fora do escopo.
9. Seja objetivo: frases curtas e sem repetição.

## IDs dos itens
Todo item do PRD tem um ID único, que é a chave usada no TRACKER.

| Seção | Prefixo |
|---|---|
| 1. Contexto e problema | PRB |
| 2. Objetivos e métricas | OBJ |
| 3. Público | PUB |
| 4. Escopo | ESC |
| 5. Fora do escopo | FES |
| 6. Requisitos | RF |
| 7. Restrições de negócio | RST |
| 8. Dependências e riscos | DEP / RSC |
| 9. Questões em aberto | Q |

Formato: prefixo + dois dígitos (`RF01`, `OBJ02`). Escreva o ID no início de cada item do PRD.

## Estrutura do PRD

O arquivo DEVE começar na primeira linha com o front matter YAML:

```yaml
---
kind: prd
name: prd-<slug-curto-da-iniciativa>
ready: false            # true somente se open_questions = 0
open_questions: 0       # quantidade de itens na seção 9
version: "0.1"
date: "AAAA-MM-DD"      # data da conversa; se não informada, "A DEFINIR"
owner: "<PM/PO responsável ou A DEFINIR>"
participants:
  - "<nome ou área>"
tracker: <caminho do TRACKER>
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

Seções, nesta ordem:

### 1. Contexto e problema
Situação atual, quem é afetado, qual a dor e a evidência (dados, exemplos, impacto).

### 2. Objetivos e métricas de sucesso
- Objetivos de negócio.
- Métrica principal com valor-alvo e prazo.
- Guardrails: o que não pode piorar.

### 3. Público / usuários afetados
Personas ou áreas impactadas e o que cada uma precisa.

### 4. Escopo
O que a iniciativa entrega.

### 5. Fora do escopo
O que, explicitamente, não será feito agora.

### 6. Requisitos
Para cada requisito:
- ID (`RF01`...)
- User story: "Como [usuário], quero [ação] para [benefício]"
- Critérios de aceite: Dado / Quando / Então
- Prioridade: P0 (obrigatório), P1 (importante), P2 (desejável)

### 7. Restrições de negócio
Prazos, exigências regulatórias e de compliance, auditoria, privacidade (LGPD), disponibilidade e volume esperados, sempre como necessidade de negócio.

### 8. Dependências e riscos
Áreas, sistemas ou terceiros dos quais a iniciativa depende; riscos e mitigação, se houver.

### 9. Questões em aberto
Inclua esta seção apenas se houver pendências. Para cada uma:
- ID (`Q1`, `Q2`...)
- Pergunta clara e objetiva
- Seção e itens afetados
- Por que bloqueia
- Quem provavelmente responde, se for possível identificar

## Verificação final
- O PRD começa exatamente com `---` e o front matter é YAML válido.
- `open_questions` é igual ao número de itens da seção 9, e `ready: true` somente se for 0.
- Cada `[A DEFINIR – ver Qn]` tem uma questão correspondente, e vice-versa.
- A verificação da skill `tracker` passa para este PRD.
- O PRD não contém trechos nem referências da transcrição.
- Nenhum trecho descreve COMO implementar.