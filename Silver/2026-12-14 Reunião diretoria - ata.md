---
created: 2026-12-14
status: v1
tags:
  - workshop
  - jornada-de-dados
  - ata
source:
  - "[[2026-12-14 Reunião diretoria - painel de gestão]]"
  - "[[Golden Labs - Guia do Dataset e Pegadinhas]]"
---
# Ata: reunião de alinhamento do painel de gestão

**Data:** 14/12/2026, 10h00 às 10h16 · Teams
**Participantes:** Henrique Vasconcelos (CEO) · Patrícia Lemos (CFO) · Mariana Rocha (BI)
**Objetivo:** acabar com "cada diretor tem a sua planilha" e definir o que cada número significa **antes** de construir o painel.

> **O problema, em uma frase:** na mesma reunião de diretoria, "atendimentos no ano" tinha três números: 60 mil (CEO), 250 mil (CFO) e o do comercial. Ninguém errou a conta. Cada um usou uma definição diferente.

---

## 1. Definições aprovadas

| Termo                     | Definição                                                                                                                                   | Por que importa                                          |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| **Atendimento**           | Uma visita = ID de atendimento **distinto**                                                                                                 | Contar linhas dá exames, não visitas (60 mil x 250 mil)  |
| **Exame realizado**       | Soma da quantidade, **sem as taxas**. Quantidade 0 = cancelado                                                                              | Taxa de coleta e de urgência não são exame               |
| **Faturamento Faturado**  | Valor cobrado, pela **data do atendimento**                                                                                                 | É o número do CEO                                        |
| **Faturamento Recebido**  | Valor cobrado, pela data do atendimento **+ prazo do convênio**                                                                             | É o número da CFO. SUS paga em 120 dias                  |
| **"Faturamento" sozinho** | **Perguntar qual.** No painel, sempre especificado                                                                                          | O CEO queria "faturado por padrão". A CFO venceu         |
| **Valor**                 | Sempre o valor do atendimento, nunca o preço de tabela × quantidade                                                                         | Tabela particular infla o faturamento em ~40%            |
| **Ticket médio**          | Faturado ÷ atendimentos (visitas)                                                                                                           | ~R$ 80 por visita                                        |
| **Crescimento**           | **Mesmas unidades** (Recreio fora até ter 1 ano). Faturamento ao lado de volume                                                             | Separa unidade nova e reajuste de 6% do crescimento real |
| **Mês aberto**            | Comparado **até o mesmo dia** do mês anterior                                                                                               | Dezembro "caiu 65%" era 10 dias contra um mês cheio      |
| **Meta**                  | Mês × unidade. Atendimentos = visitas; faturamento = faturado. Mês aberto: meta proporcional aos **dias úteis** decorridos                  | Não corta por dia, convênio ou exame                     |
| **Unidade**               | Onde o atendimento aconteceu, não a lotação da recepcionista                                                                                | Os volantes inflariam o Centro                           |
| **Pacientes**             | Três números: cadastrados, atendidos, novos                                                                                                 | "Quantos pacientes?" tem 3 respostas certas              |
| **Paciente novo**         | Data de cadastro no período **e** pelo menos um atendimento no período                                                                      | "Primeiro atendimento" cria um pico falso em jan/2025    |
| **Faixa etária**          | Idade **na data do atendimento**: 0-17, 18-39, 40-59, 60+                                                                                   | Idade de hoje infla o 60+ do passado                     |
| **Localização**           | Sempre Cidade → Bairro                                                                                                                      | "Centro" existe em 3 cidades                             |
| **Laudo no prazo**        | Dias úteis (seg a sex, sem feriados RJ) do atendimento à liberação ≤ prazo do exame. Pendentes fora, mas mostrados à parte. Interno x Apoio | Dias corridos derrubam o indicador                       |
| **Convênio inativo**      | Status serve para a lista de contratos vigentes, não para filtrar histórico                                                                 | Sol Nascente sumiria de 2025                             |
| **LGPD**                  | Só dado agregado, mínimo 10 pacientes por grupo, **inclusive nas consultas da IA**                                                          | Inegociável para a CFO                                   |

## 2. Páginas do painel

| Página               | Para quem             | O que mostra                                                                                        |
| -------------------- | --------------------- | --------------------------------------------------------------------------------------------------- |
| **Visão Geral**      | CEO                   | Faturado, Atendimentos, Ticket Médio, Pacientes Atendidos e Novos, % da meta; vs mês e ano anterior |
| **Financeiro**       | CFO (só diretoria)    | Faturado x Recebido, por convênio e prazo, SUS, taxas, recebíveis dos próximos meses                |
| **Unidades e Metas** | Diretoria e gerentes  | Realizado x meta por unidade, crescimento mesmas unidades, Recreio como unidade nova                |
| **Pacientes**        | Diretoria e marketing | Cadastrados, atendidos, novos, faixa etária, Cidade → Bairro                                        |
| **Laudos**           | Diretoria e operação  | % no prazo por setor, Interno x Apoio, pendentes                                                    |

**Filtros:** período, unidade e convênio (a meta não responde ao convênio).

## 3. Fora do escopo

- **Bot de WhatsApp** ("quanto faturamos ontem?"): fase 2. Só funciona se as definições acima estiverem escritas no modelo.
- Acesso por unidade para os gerentes: segunda entrega.

## 4. Critério de aceite e próximos passos

- [ ] **Aceite:** Faturamento Faturado de 2025 = **R$ 4.237.874,85** (fechamento contábil)
- [ ] Conferir % de laudos no prazo à mão numa amostra
- [ ] Mariana envia este resumo hoje à tarde para aprovação
- [ ] Primeira versão do modelo e das páginas: quarta, 16/12
- [ ] Ajustes antes do Natal; validação com o fechamento de dezembro; conselho em 12/01

---

## O que mostrar aos alunos

1. **A IA não erra o DAX, erra o negócio.** As três versões de "atendimentos" estavam certas na conta e erradas no significado. É a abertura do Dia 1 ("mesma pergunta, 5 respostas") acontecendo na vida real.
2. **Toda palavra de negócio tem sobrenome.** "Faturamento" virou dois números, "pacientes" virou três. A regra que fica: quando o termo vier sem qualificador, a IA **pergunta** em vez de chutar.
3. **A Mariana não sabia as respostas, ela sabia as perguntas.** Ela abriu os CSVs antes da reunião e chegou com as armadilhas que viu nos dados: quantidade 0, taxas, data de cadastro, unidade da recepcionista. Explorar os dados primeiro é o que torna a reunião produtiva.
4. **O grão da meta define o modelo.** "A meta é só mês × unidade" vira uma decisão de modelagem no Dia 2: a `f_meta` liga à calendário no nível de mês e não responde a convênio.
5. **LGPD é requisito, não detalhe.** A regra vale para o painel **e** para o que a IA consulta pelo MCP.
6. **Fora do escopo também é decisão.** O bot de WhatsApp não foi negado: foi para a fase 2, e a ata explica o que ele precisa para funcionar.
7. **Um número de aceite vale mais que dez páginas de requisito.** Se o faturado de 2025 bater com o fechamento da CFO, ela confia no resto.
8. **Do texto para a IA.** Transcrição → ata → `conhecimento/` → regras que a IA segue no modelo e no DAX. A ata é a ponte entre a reunião e a knowledge base.
