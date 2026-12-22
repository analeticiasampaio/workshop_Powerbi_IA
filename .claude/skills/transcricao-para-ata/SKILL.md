---
name: transcricao-para-ata
description: Transforma a transcrição crua de uma reunião (camada bronze, `Bronze/`) numa ata estruturada e rastreável (camada silver, `Silver/`) no padrão do Golden Labs: definições aprovadas, decisões, páginas do painel, fora do escopo, critério de aceite, próximos passos e o que ficou em aberto. Cada regra aponta para o minuto da fala de onde veio. Depois propõe, com aprovação, a atualização do AGENTS.md. Use quando o pedido envolver transcrição, ata, resumo de reunião, "o que foi decidido", levar a reunião para a knowledge base, bronze para silver, ou uma nova transcrição em `Bronze/`.
---

# Da transcrição à ata: Golden Labs

A transcrição é o **bronze**: tudo o que foi dito, na ordem em que foi dito, com conversa fora do assunto, ideias abandonadas e opiniões que perderam a discussão. A ata é o **silver**: só o que foi **decidido**, organizado para ser usado. É da ata que saem o `AGENTS.md`, o catálogo de medidas e, no fim, o DAX.

Por isso esta skill tem uma regra acima de todas: **a ata não inventa.** Toda linha da ata aponta para a fala de onde veio. O que não foi dito na reunião não entra, por mais óbvio que pareça.

Leia o `AGENTS.md` antes de começar.

## Fontes

1. A transcrição em `Bronze/` que o pedido indicar. Se houver mais de uma e o pedido não disser qual, pergunte.
2. As atas que já existem em `Silver/`: para usar o mesmo formato e para achar o que a reunião nova **muda** em relação às anteriores.
3. O `AGENTS.md`: para achar conflitos entre o que foi decidido agora e as regras em vigor.

A transcrição **não se edita.** O bronze fica como chegou: se ela tiver erro, a correção vai na ata, com uma nota.

## Passo 1: ler e separar

Leia a transcrição inteira antes de escrever qualquer coisa. Classifique cada trecho relevante:

| Tipo | Como reconhecer | Vai para |
|---|---|---|
| **Definição** | "X é…", "conta como…", "a gente considera…", e ninguém contesta | Definições aprovadas |
| **Decisão** | Alguém com autoridade escolhe entre opções ("fica assim", "a Patrícia tem razão") | Definições ou Decisões, com quem decidiu |
| **Discordância resolvida** | Duas posições, uma vence | A posição que venceu, e a outra na coluna "Por que importa" |
| **Discordância aberta** | Duas posições e ninguém fecha | **Em aberto**, nunca nas definições |
| **Fora do escopo** | "fase 2", "depois", "não agora" | Fora do escopo, com o que vai precisar para acontecer |
| **Compromisso** | Alguém promete entregar algo com prazo | Próximos passos, com dono e data |
| **Critério de aceite** | "Para eu confiar, tem que bater com…" | Critério de aceite, com o número exato da fala |
| **Ruído** | Cumprimento, piada, assunto paralelo | Não entra |

Dois cuidados nesta leitura:

- **Quem fala importa.** Uma ideia do CEO que a CFO derrubou não é definição. Uma pergunta da BI que ninguém respondeu também não.
- **A última palavra vale.** Se um termo é definido no minuto 3 e corrigido no minuto 9, vale o minuto 9. Registre a mudança se ela explicar uma armadilha.

## Passo 2: escrever a ata

Arquivo: `Silver/AAAA-MM-DD <nome da reunião> - ata.md`, com a mesma data e o mesmo nome da transcrição.

```markdown
---
created: AAAA-MM-DD
status: rascunho
tags:
  - ata
source:
  - "[[<nome do arquivo da transcrição, sem .md>]]"
---
# Ata: <assunto da reunião>

**Data:** DD/MM/AAAA, HHhMM às HHhMM · <local ou ferramenta>
**Participantes:** <Nome (cargo)> · <Nome (cargo)>
**Objetivo:** <uma frase: o problema que a reunião foi resolver>

> **O problema, em uma frase:** <o sintoma concreto que motivou a reunião, com os números citados>

---

## 1. Definições aprovadas

| Termo | Definição | Por que importa | Fonte |
|---|---|---|---|
| **<Termo>** | <a regra, curta e testável> | <a armadilha que ela evita> | 00:01:19 |

## 2. Decisões

<Decisões que não são definição de termo: páginas, públicos, filtros, prioridades. Use tabela quando houver estrutura (ex.: página × para quem × o que mostra). Cada decisão com a fonte.>

## 3. Fora do escopo

- **<Pedido>** (<quem pediu>): <para quando ficou> e <o que precisa existir para acontecer>. Fonte: 00:14:29

## 4. Critério de aceite e próximos passos

- [ ] **Aceite:** <o número exato, com a fonte>
- [ ] <compromisso> · <dono> · <data>

## 5. Em aberto

- <pergunta sem resposta ou discordância não resolvida> · <quem precisa decidir>

## 6. O que muda em relação ao que já existia

<Só se já houver atas anteriores ou um AGENTS.md: regra nova, regra alterada, regra que caiu. Na primeira reunião, escreva "Primeira ata do projeto.">
```

Regras de escrita:

- **A coluna "Fonte" é obrigatória.** O minuto da fala que fecha a definição (`00:01:19`). Se a regra junta duas falas, coloque as duas. Sem fonte, a linha não entra.
- **Use as palavras do negócio, não as da tabela.** "Uma visita = ID de atendimento distinto", e não `DISTINCTCOUNT`. A tradução para colunas é trabalho do `AGENTS.md` e do catálogo.
- **Toda palavra de negócio ganha sobrenome.** Se a reunião separou "faturamento" em Faturado e Recebido, a ata nunca usa "faturamento" sozinho, exceto na linha que diz que ele não existe.
- **Definição testável.** "Paciente novo = cadastro no período **e** pelo menos um atendimento no período" dá para conferir nos dados. "Paciente novo = quem chegou agora" não dá: volte à transcrição ou mande para Em aberto.
- **Números exatos.** Copie valores, datas e prazos como foram ditos (R$ 4.237.874,85, 120 dias, 12/01). Não arredonde.
- **Nada de dado de paciente.** Se alguém citou um paciente, um caso ou um nome que não é da diretoria, isso não vai para a ata. LGPD vale para a knowledge base também.
- **Curta.** A ata da reunião de 14/12 tem 16 minutos de conversa em uma página. Se a sua ficou maior que a transcrição, ela virou outra transcrição.

## Passo 3: o gate

1. **Mostre a ata e a lista de dúvidas antes de salvar:** os itens de "Em aberto" e qualquer trecho em que você não teve certeza se era decisão ou opinião.
2. **Você confere contra a transcrição.** Escolha três linhas da tabela de definições e abra o minuto indicado na coluna Fonte. Se uma não bater, a ata inteira volta.
3. A ata nasce com `status: rascunho`. Ela só vira `status: aprovada` quando quem decidiu aprovar (no Golden Labs, o "aguardo o resumo" da CFO). A skill **nunca** muda o status para aprovada sozinha: peça a confirmação.
4. Commit: `conhecimento: ata da reunião de AAAA-MM-DD`.

## Passo 4: levar para o AGENTS.md (com aprovação)

A ata é o registro da reunião. O `AGENTS.md` é a regra que a IA segue em toda conversa. Depois que a ata estiver aprovada:

1. Compare a ata com o `AGENTS.md` e liste:
   - **Regra nova:** está na ata e não no `AGENTS.md`.
   - **Regra alterada:** está nos dois, com conteúdo diferente.
   - **Conflito:** a ata contradiz uma regra em vigor. **Pare e pergunte**: não decida qual vale.
2. Mostre a proposta como diff do `AGENTS.md`. Na coluna "Nos dados", traduza a regra para tabelas e colunas **reais** do modelo (leia o TMDL). Se a coluna não existir, escreva isso, e não um nome inventado.
3. Só altere com aprovação. Commit separado: `agents: regras da reunião de AAAA-MM-DD`.
4. Se a reunião mudou alguma medida, avise que o catálogo precisa ser atualizado pela skill `bus-matrix`, e as medidas depois pela `medidas-dax`. Esta skill não mexe em catálogo nem em modelo.

## Cuidados

- **Não complete lacunas com bom senso.** "Ticket médio é faturado ÷ atendimentos" parece óbvio, mas só entra se alguém disse. A lacuna vai para Em aberto: é ali que a próxima reunião começa.
- **Não resuma a discussão, registre o resultado.** "Discutiram o que é faturamento" não ajuda ninguém. "Faturamento sozinho não existe; o painel sempre diz Faturado ou Recebido (decisão da CFO, 00:03:36)" ajuda.
- **Fora do escopo também é decisão.** Um pedido que ficou para a fase 2 entra na ata, com o que ele vai precisar. Não registrar faz o pedido voltar como surpresa.
- **Uma transcrição, uma ata.** Duas reuniões sobre o mesmo assunto geram duas atas. A segunda mostra, na seção 6, o que mudou.
- **Transcrição automática erra nomes e números.** Se um valor parecer estranho (um prazo de 1.200 dias, um nome de unidade que não existe no `AGENTS.md`), não corrija em silêncio: registre em Em aberto como "conferir: a transcrição diz X".
