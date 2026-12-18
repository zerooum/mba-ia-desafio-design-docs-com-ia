---
name: tracker
description: Use quando uma skill ou agente precisa registrar, atualizar ou validar a origem (rastreabilidade) dos itens de um documento gerado (PRD, RFC, FDD, ADR) no docs/TRACKER.md.
---

# TRACKER.md — rastreabilidade de documentos

O `docs/TRACKER.md` é um arquivo único, compartilhado por todos os documentos (PRD, RFC, FDD e ADRs), que mapeia cada item registrado neles à sua origem na transcrição ou no código. Ele existe para manter a documentação fiel ao que foi discutido e ao que existe no código, e para barrar alucinações. A skill ou agente que gera o documento (o **produtor**) define os IDs dos itens; esta skill define o formato, as regras e a verificação.

## Contrato com o produtor
O produtor deve:
1. Atribuir a cada item do documento um ID **único em todo o TRACKER**, no formato descrito na seção **IDs**, e escrever esse ID no início do item dentro do documento.
2. Informar, para cada item: tipo, resumo de uma linha, fonte e localização.
3. Conferir, antes de registrar, que a localização contém de fato o que o item afirma (ver seção **Verificação**). Um item sem origem na transcrição ou no código não entra no documento.
4. Não copiar a rastreabilidade para dentro do documento: ela fica só no TRACKER.
5. Gravar no documento o caminho do TRACKER, se o formato do documento tiver onde (ex.: campo `tracker: docs/TRACKER.md` no front matter).

## Localização do arquivo
- O caminho é fixo: `docs/TRACKER.md`, na raiz do projeto, para todos os documentos, inclusive os ADRs em `docs/adrs/`.
- Se o arquivo não existir ou tiver só um placeholder, crie-o com o cabeçalho e a tabela abaixo.

## Formato

```markdown
# Tracker de Rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cliente cadastra webhook com URL e lista de status de interesse | TRANSCRICAO | [09:31] Marcos |
| PRD-FES-01 | docs/PRD.md | Fora de escopo | Notificação por e-mail após falhas adiada para próxima fase | TRANSCRICAO | [09:37] Larissa |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Disparo síncrono no service de orders | TRANSCRICAO | [09:04] Bruno |
| ADR-001 | docs/adrs/ADR-001-padrao-outbox.md | Decisão | Outbox no MySQL na mesma transação da mudança de status | TRANSCRICAO; CODIGO | [09:06] Diego; src/modules/orders/order.service.ts |
| FDD-INT-01 | docs/FDD.md | Integração | Inserção na outbox dentro da transação de changeStatus | TRANSCRICAO; CODIGO | [09:40] Bruno; src/modules/orders/order.service.ts |
```

A tabela tem exatamente estas 6 colunas, nesta ordem. Não adicione colunas.

## IDs
- Formato geral: `<DOC>-<TIPO>-<NN>`, com dois dígitos. Ex.: `PRD-FR-01`, `RFC-ALT-02`, `FDD-CONTRATO-03`.
- `<DOC>`: `PRD`, `RFC` ou `FDD`.
- `<TIPO>`: código curto e em maiúsculas definido pelo produtor (ex.: `FR`, `NFR`, `DEC`, `RST`, `TRD`, `ALT`, `Q`, `FES`, `RSC`, `DEP`, `CA`, `CONTRATO`, `ERRO`, `INT`).
- ADRs: a própria decisão usa `ADR-<NNN>` (ex.: `ADR-002`). Itens internos do ADR, se registrados, usam `ADR-<NNN>-<TIPO>-<NN>` (ex.: `ADR-002-CONS-01`).
- Um ID nunca se repete no TRACKER, mesmo entre documentos diferentes.

## Regras das colunas
- **ID:** o mesmo ID escrito no documento.
- **Documento:** caminho do documento relativo à raiz (`docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md`, `docs/adrs/ADR-002-....md`).
- **Tipo:** um destes valores: `Requisito Funcional`, `Requisito Não Funcional`, `Decisão`, `Restrição`, `Trade-off`, `Alternativa descartada`, `Fora de escopo`, `Questão em aberto`, `Objetivo`, `Métrica`, `Público`, `Cenário de uso`, `Escopo`, `Estratégia de teste`, `Dependência`, `Risco`, `Critério de aceitação`, `Contrato`, `Modelo de dados`, `Fluxo`, `Erro`, `Integração`, `Consequência`, `Contexto`. Se nenhum servir, use um nome curto e consistente e reuse-o.
- **Conteúdo (resumo):** uma linha, sem quebra, sem `|`.
- **Fonte:** apenas `TRANSCRICAO` ou `CODIGO` (maiúsculas, sem acento). Se o item tem as duas origens, use `TRANSCRICAO; CODIGO`. Não existem outros valores: item derivado de outro documento deve apontar para a origem primária (transcrição ou código), e item sem origem não entra.
- **Localização:**
  - `TRANSCRICAO`: `[hh:mm] Nome`, exatamente como na transcrição (ex.: `[09:17] Diego`).
  - `CODIGO`: caminho do arquivo relativo à raiz (ex.: `src/modules/orders/order.service.ts`). Opcionalmente com linha: `src/modules/orders/order.service.ts:126`.
  - Várias localizações: separe com `; `, na mesma ordem da coluna Fonte quando houver as duas.

## Questões em aberto e conflitos
- Questões em aberto também têm origem: a fala da transcrição em que o ponto foi levantado, adiado ou ficou ambíguo, ou o arquivo de código que revela a lacuna. Registre com Tipo `Questão em aberto`.
- Quando transcrição e código divergem, ou falas se contradizem, o produtor registra uma questão em aberto no documento e, no TRACKER, lista todas as localizações envolvidas.

## Manutenção
- Uma linha por item do documento.
- Linhas agrupadas por documento, nesta ordem: PRD, RFC, ADRs (em ordem numérica), FDD.
- Ao atualizar um documento, substitua apenas as linhas dele. Preserve as linhas dos outros documentos.

## Verificação
Execute ao final de cada atualização. Corrija tudo que falhar antes de responder.
1. **Formato:** o cabeçalho da tabela é exatamente `| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |`.
2. **Unicidade:** nenhum ID se repete no TRACKER.
3. **Cobertura:** todo ID do documento existe no TRACKER, e todo ID do TRACKER para esse documento existe no documento.
4. **Fonte:** só `TRANSCRICAO`, `CODIGO` ou `TRANSCRICAO; CODIGO`.
5. **Transcrição:** cada `[hh:mm] Nome` existe na transcrição como início de fala (ex.: `grep -n '^\[09:17\] Diego:' TRANSCRICAO.md`) e a fala sustenta o item. Se o item vier de uma fala com mesmo timestamp e falante repetidos, qualquer uma delas serve.
6. **Código:** cada caminho existe (`test -f <caminho>`) e, se houver linha, ela sustenta o item.
7. **Documento:** cada caminho da coluna Documento existe.
8. **Isolamento:** linhas de outros documentos ficaram intactas.
