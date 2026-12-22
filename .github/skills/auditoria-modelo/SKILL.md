---
name: auditoria-modelo
description: Audita o modelo semântico e o relatório do Golden Labs contra boas práticas (no estilo do Best Practice Analyzer do Tabular Editor) e contra as regras de negócio do AGENTS.md, lendo o TMDL e o PBIR. Gera um relatório de achados com severidade, objeto, arquivo e correção sugerida, e não corrige nada sem aprovação. Use quando o pedido envolver auditoria, revisão, boas práticas, BPA, Best Practice Analyzer, checklist de qualidade, "o modelo está pronto?", "revise o modelo" ou antes de publicar.
---

# Auditoria do modelo e do relatório: Golden Labs

A IA diz "pronto" cedo demais. Esta skill é a etapa **Verificar**: ela lê o projeto inteiro, compara com as regras abaixo e entrega uma lista de achados. **Ela não corrige nada por conta própria.** Cada correção vai para a skill dona do assunto, com a sua aprovação.

Leia o `AGENTS.md` antes de começar. As regras de negócio de lá também são regras de auditoria.

## Antes de auditar

1. **Sem MCP:** feche o Power BI Desktop ou salve antes (Ctrl+S). A auditoria lê os arquivos; o que não foi salvo não existe para ela.
2. **Com MCP (opcional):** com o Desktop aberto, use o MCP só para **ler** (`List`, `Get`) e para as consultas da seção "Conferir números". Nada de `Create`, `Update` ou `Delete`.
3. Leia, nesta ordem: `AGENTS.md`, `Silver/catalogo-de-medidas.csv`, `*.SemanticModel/definition/` (`model.tmdl`, `relationships.tmdl`, `tables/*.tmdl`) e `*.Report/definition/` (`report.json`, `pages/*/page.json`, `pages/*/visuals/*/visual.json`).

## As regras

Cada regra tem um ID, uma severidade e quem corrige.

- **Erro:** número errado, quebra de regra de negócio ou LGPD. Não publique com erro aberto.
- **Aviso:** funciona, mas vai dar problema (desempenho, manutenção, usuário confuso).
- **Info:** acabamento.

### Modelo

| ID | Regra | Severidade | Quem corrige |
|---|---|---|---|
| MOD01 | Nenhuma tabela `LocalDateTable_*` ou `DateTableTemplate_*` (auto date/time desligado) | Aviso | `modelagem-de-dados` |
| MOD02 | `Calendário` marcada como tabela de datas (`dataCategory: Time` e coluna `Data` com `isKey`) | Erro | `tabela-calendario` |
| MOD03 | Nenhum relacionamento bidirecional (`crossFilteringBehavior: bothDirections`) | Erro | `modelagem-de-dados` |
| MOD04 | Nenhum relacionamento muitos-para-muitos | Aviso | `modelagem-de-dados` |
| MOD05 | Nenhum relacionamento entre `d_recepcionista` e `d_unidade` (volantes inflam o Centro) | Erro | `modelagem-de-dados` |
| MOD06 | Nenhuma tabela órfã (sem relacionamento), exceto `_Medidas` e grupos de cálculo | Aviso | `modelagem-de-dados` |
| MOD07 | A `Calendário` se liga pelas colunas **só de data** (`Data Atendimento`, `Data Liberação`), nunca por `Data/Hora` | Erro | `modelagem-de-dados` |
| MOD08 | `f_atendimento[Data Liberação]` → `Calendário[Data]` existe e está **inativo** | Erro | `tabela-calendario` |

### Colunas

| ID | Regra | Severidade | Quem corrige |
|---|---|---|---|
| COL01 | Colunas `ID ...` ocultas (`isHidden`) | Aviso | `modelagem-de-dados` |
| COL02 | `summarizeBy: none` em IDs, anos, números de mês e qualquer coluna numérica que não se soma | Aviso | `modelagem-de-dados` |
| COL03 | `Valor` como decimal fixo (`dataType: decimal`), nunca `double` | Aviso | `modelagem-de-dados` |
| COL04 | Colunas de ordenação (`Mês Número`, `Ano Mês Número`) ocultas, e `Mês`/`Ano Mês` com `sortByColumn` | Info | `tabela-calendario` |
| COL05 | Hierarquia `Cidade > Bairro` em `d_paciente` ("Centro" existe em três cidades) | Aviso | `modelagem-de-dados` |
| COL06 | Nenhuma coluna calculada fora do catálogo (`Tipo = Coluna calculada`) | Aviso | `bus-matrix` |

### Medidas e DAX

| ID | Regra | Severidade | Quem corrige |
|---|---|---|---|
| DAX01 | Toda medida na `_Medidas`; nenhuma medida em fato ou dimensão | Aviso | `medidas-dax` |
| DAX02 | Toda medida tem descrição (`///`), `displayFolder` e `formatString` | Aviso | `medidas-dax` |
| DAX03 | Toda medida tem a anotação com o ID do catálogo, e o ID existe no catálogo | Aviso | `medidas-dax` |
| DAX04 | Nenhuma medida criada com `Status = Pendente` no catálogo, e nenhuma medida fora do catálogo | Erro | `bus-matrix` → `medidas-dax` |
| DAX05 | Nome, pasta e formato iguais aos do catálogo | Aviso | `medidas-dax` |
| DAX06 | Divisão com `DIVIDE`, nunca com `/` entre medidas | Aviso | catálogo → `medidas-dax` |
| DAX07 | Sem `IFERROR` / `ISERROR` | Aviso | catálogo → `medidas-dax` |
| DAX08 | Sem `FILTER` sobre tabela inteira dentro de `CALCULATE` quando um filtro de coluna resolve | Aviso | catálogo → `medidas-dax` |
| DAX09 | Atendimentos com `DISTINCTCOUNT` de `ID Atendimento`, nunca `COUNTROWS` | Erro | catálogo → `medidas-dax` |
| DAX10 | Nenhuma medida usa `d_procedimento[Preço Particular (R$)]` para faturamento | Erro | catálogo → `medidas-dax` |
| DAX11 | Nenhuma medida filtra o histórico por `d_convenio[Status]` (Sol Nascente) | Erro | catálogo → `medidas-dax` |
| DAX12 | Nenhuma medida chamada só "Faturamento", sem Faturado ou Recebido | Erro | `bus-matrix` |

"catálogo → `medidas-dax`" quer dizer: corrija primeiro o DAX no catálogo (skill `bus-matrix`) e só depois no modelo.

### Relatório (PBIR)

| ID | Regra | Severidade | Quem corrige |
|---|---|---|---|
| REL01 | Todo campo usado num `visual.json` existe no modelo (tabela, coluna ou medida com o nome exato) | Erro | relatório |
| REL02 | **LGPD:** nenhum visual com `ID Paciente`, `Data de Nascimento` ou outro campo de paciente em linhas, eixo ou tabela | Erro | relatório |
| REL03 | Nenhum título com "Faturamento" sem Faturado ou Recebido | Erro | relatório |
| REL04 | Nenhuma formatação local de cor ou fonte no `visual.json` (a formatação vem do tema) | Aviso | `tema-relatorio` |
| REL05 | Filtros de período, unidade e convênio em todas as páginas | Aviso | relatório |
| REL06 | Visual com campo de `f_meta` não fica na mesma página que um filtro de convênio sem aviso (a meta não responde a convênio) | Info | relatório |
| REL07 | Tema personalizado registrado em `report.json` (`customTheme`) | Info | `tema-relatorio` |

## Conferir números (só com MCP)

Rode, nesta ordem, só consultas **agregadas** (regra 3 do `AGENTS.md`):

| Conferência | Esperado |
|---|---|
| Faturamento Faturado, Ano = 2025 | **R$ 4.237.874,85** |
| Ticket Médio, 2025 (se existir) | Na casa de R$ 80 |
| % Laudos no Prazo (se existir) | Entre 0% e 100% |
| Toda medida da `_Medidas` sem filtro | Nenhum erro de avaliação |

Sem MCP, pule esta seção e diga que ela ficou para a conferência no Desktop.

## O que entregar

1. **Resumo no chat:** quantos erros, avisos e infos, e a frase "pode publicar" **só** se não houver nenhum erro.
2. **O relatório** em `Silver/auditoria/AAAA-MM-DD auditoria.md`, com uma linha por achado:

   | ID | Severidade | Objeto | Arquivo | O que está errado | Correção sugerida | Quem corrige |
   |---|---|---|---|---|---|---|

   Mais uma seção **"Passou"**, com as regras que não tiveram achado. Uma auditoria sem a lista do que passou não prova que a regra foi checada.
3. **Pergunte quais achados corrigir.** Corrija só os aprovados, cada um pela skill dona do assunto, numa branch. Depois rode a auditoria de novo.

## Cuidados

- **Não corrija durante a auditoria.** Auditar e corrigir ao mesmo tempo esconde o que estava errado.
- **Não invente regra.** Achou algo estranho que não está na lista? Coloque como **Info** com a nota "fora das regras" e sugira incluir na skill.
- **Sem dado de paciente no relatório de auditoria.** Só nomes de objetos e totais.
- **Falso positivo é achado também.** Se uma regra não se aplica (ex.: uma tabela órfã de propósito), registre a exceção no relatório, com o porquê.
