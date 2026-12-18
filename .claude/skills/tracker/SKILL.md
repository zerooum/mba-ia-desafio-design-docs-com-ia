---
name: tracker
description: Use quando uma skill ou agente precisa registrar, atualizar ou validar a origem (rastreabilidade) dos itens de um documento gerado (PRD, design doc, spec etc.) no TRACKER.md.
---

# TRACKER.md — rastreabilidade de documentos

O `TRACKER.md` é um arquivo único, compartilhado entre documentos, que registra de onde veio cada item de cada documento gerado. Esta skill define onde ele fica, seu formato e suas regras. A skill ou agente que gera o documento (o **produtor**) define os IDs dos itens; esta skill define como registrá-los.

## Contrato com o produtor
O produtor deve:
1. Atribuir um ID único a cada item do documento (prefixo + dois dígitos, ex.: `RF01`). IDs só precisam ser únicos dentro do documento: a chave de uma linha é `Documento + ID`.
2. Informar, para cada item: seção, resumo curto, origem, referência, evidência e status.
3. Não copiar a rastreabilidade para dentro do documento: ela fica só no TRACKER.md.
4. Gravar no documento o caminho do TRACKER usado, se o formato do documento tiver onde (ex.: campo `tracker` no front matter).

## Localização
1. Procure `TRACKER.md` na pasta do documento e na raiz do projeto.
2. Se existir, use e atualize esse arquivo.
3. Se não existir, pergunte ao usuário se ele já tem um e onde está. Se não tiver, ou se não houver ninguém para responder, crie `TRACKER.md` na mesma pasta do documento.

## Formato

```markdown
# TRACKER

| ID | Documento | Seção | Item | Origem | Referência | Evidência | Status |
|---|---|---|---|---|---|---|---|
| RF01 | docs/prd/prd-exemplo.md | 6. Requisitos | Gerar relatório diário | transcrição | reuniao.md:L42 (00:12:31) | "precisa sair todo dia às 8h" | confirmado |
| RST01 | docs/prd/prd-exemplo.md | 7. Restrições | Reter dados por 5 anos | código | src/main/java/.../RetencaoPolicy.java:18 | `RETENCAO_ANOS = 5` | confirmado |
| DES03 | docs/design/design-exemplo.md | 4. Componentes | Job agendado de relatório | documento | docs/prd/prd-exemplo.md#RF01 | "Gerar relatório diário" | confirmado |
| Q1 | docs/prd/prd-exemplo.md | 9. Questões | Meta de redução de tempo | nenhuma | — | — | em aberto |
```

## Regras
- Uma linha por item do documento, com o mesmo ID usado no documento.
- **Documento:** caminho do documento, relativo à raiz do projeto.
- **Origem:** `transcrição`, `código`, `documento` (outro documento rastreado), combinações com `+` (ex.: `transcrição+código`) ou `nenhuma` (só para questões em aberto).
- **Referência:**
  - transcrição: `<arquivo>:L<linha>`, com timestamp se houver;
  - código: `<caminho>:<linha>`;
  - documento: `<caminho>#<ID>`.
  - Várias referências: separe com `;`.
- **Evidência:** trecho curto (até ~20 palavras) que comprova o item.
- **Status:** `confirmado`, `em aberto` ou `conflito` (fontes divergem; o produtor também deve registrar uma questão em aberto no documento).
- Preserve as linhas de outros documentos. Ao atualizar, substitua apenas as linhas do documento atual.
- Mantenha as linhas agrupadas por documento.

## Verificação
- Todo ID do documento existe no TRACKER.md, e todo ID do TRACKER para esse documento existe no documento.
- Todo item `confirmado` tem referência e evidência.
- Toda linha `conflito` corresponde a uma questão em aberto no documento.
- Toda referência `documento` aponta para um ID que existe no TRACKER.
- Linhas de outros documentos ficaram intactas.
