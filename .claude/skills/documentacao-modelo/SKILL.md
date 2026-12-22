---
name: documentacao-modelo
description: Gera a documentação do projeto Golden Labs em Markdown a partir do próprio projeto (TMDL, PBIR, catálogo de medidas e AGENTS.md): visão geral, diagrama do modelo, tabelas e grão, relacionamentos, dicionário de medidas, páginas do relatório e pendências. Use quando o pedido envolver documentação, documentar o modelo, dicionário de dados, dicionário de medidas, README do modelo, "explique o modelo", handover ou entrega para o cliente.
---

# Documentação do modelo: Golden Labs

A documentação **sai do projeto, não da memória.** Tudo o que está aqui vem do TMDL, do PBIR, do catálogo de medidas e do `AGENTS.md`. A skill não escreve nada que não consiga apontar de qual arquivo veio, e não se edita a documentação à mão: mudou o modelo, gera de novo.

Leia o `AGENTS.md` antes de começar.

## Antes de documentar

1. **Salve no Desktop** (Ctrl+S) ou feche o Desktop. A skill lê os arquivos.
2. **Rode a auditoria antes** (skill `auditoria-modelo`), se houver tempo. Documentar um modelo com erro é documentar o erro.
3. Leia: `AGENTS.md`, `Silver/` (ata, `bus-matrix.md`, `catalogo-de-medidas.csv`), `*.SemanticModel/definition/` e `*.Report/definition/`.

## O que gerar

Uma pasta `Docs/` na raiz do repositório:

```
Docs/
├── README.md              ← visão geral e índice
├── modelo.md              ← diagrama, tabelas, grão, relacionamentos
├── medidas.md             ← dicionário de medidas, por pasta
└── relatorio.md           ← páginas, visuais e filtros
```

Todo arquivo começa com:

```markdown
> Gerado pela skill `documentacao-modelo` em AAAA-MM-DD, a partir do commit `<hash curto>`. Não edite à mão: gere de novo.
```

### `README.md`

- **O projeto:** um parágrafo, a partir do `AGENTS.md` (o negócio, quem pediu, para que serve).
- **Os números de confiança:** o critério de aceite (Faturado 2025 = R$ 4.237.874,85) e onde ele foi conferido.
- **Período dos dados:** de/até, do `AGENTS.md`.
- **Índice** dos outros três arquivos.
- **Pendências:** medidas com `Status = Pendente` no catálogo, com a dúvida, e o que está fora do escopo (do `AGENTS.md`).

### `modelo.md`

1. **Diagrama** em Mermaid (`erDiagram`), só com tabelas e relacionamentos, a partir de `relationships.tmdl`. Relacionamento inativo com linha pontilhada e a nota "inativo".
2. **Tabelas:** uma linha por tabela visível.

   | Tabela | Tipo (fato / dimensão / medidas) | Grão: o que é uma linha | Linhas | Fonte |
   |---|---|---|---|---|

   O grão vem do `bus-matrix.md`. Número de linhas só com MCP (`COUNTROWS`); sem MCP, deixe "–".
3. **Relacionamentos:** de → para, cardinalidade, direção do filtro, ativo ou inativo, e o **porquê** quando houver regra (ex.: "unidade sempre pela do atendimento, nunca pela lotação da recepcionista").
4. **Colunas que pedem explicação:** colunas calculadas e colunas com regra de negócio (`Data Atendimento`, `Faixa Etária`, `Dia Útil`, `Índice Dia Útil`). Não liste todas as colunas: as de nome óbvio não precisam.

### `medidas.md`

Uma seção por pasta do catálogo (Volume, Faturamento, Pacientes, Metas, Laudos, Crescimento, Comparação de Período). Para cada medida:

````markdown
#### Faturamento Faturado (M03)

**O que é:** <Definição de negócio do catálogo>
**Pergunta que responde:** <Pergunta de negócio>
**Dono:** <Dono> · **Página:** <Página> · **Formato:** <formatString do TMDL>
**Não corte por:** <Dimensões inválidas, se houver>
**Exceções:** <Filtros e exceções>

```dax
<a expressão do TMDL, não o rascunho do catálogo>
```
````

- O **texto** vem do catálogo. O **DAX** vem do TMDL (é o que roda de verdade).
- Medida no modelo sem linha no catálogo, ou linha aprovada sem medida no modelo: **não esconda**. Liste numa seção final "Divergências entre catálogo e modelo".

### `relatorio.md`

Uma seção por página, na ordem do `pages.json`:

- Para quem é a página (do `AGENTS.md`, tabela "O painel").
- Os filtros (segmentações) da página.
- Os visuais: tipo, título e campos usados, em linguagem de gente ("Linha: Faturamento Faturado por mês").
- Medida da bus matrix prevista para a página e que ainda não tem visual: liste como "falta".

## O gate

1. Mostre o índice do que vai gerar e as divergências encontradas **antes** de escrever.
2. Depois de gerar, mostre o diff. Na primeira vez são arquivos novos; nas próximas, o diff mostra **o que mudou no modelo** desde a última documentação.
3. Commit: `docs: documentação do modelo e do relatório`.

## Cuidados

- **Sem dado de paciente.** Nada de linhas, exemplos ou valores por paciente. Contagens e totais só se forem agregados.
- **Não copie o `AGENTS.md` inteiro.** Resuma e aponte para ele. Duas cópias da mesma regra ficam diferentes na primeira mudança.
- **DAX do TMDL, texto do catálogo.** Se os dois contarem histórias diferentes, isso é uma divergência, não um detalhe de redação.
- **Documentação velha é pior que nenhuma.** Gere de novo a cada entrega, e o commit da documentação vai junto com o da mudança.
