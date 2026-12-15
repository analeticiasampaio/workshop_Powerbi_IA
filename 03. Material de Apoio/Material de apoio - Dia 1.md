---
created: 2026-12-15
status: v1
tags:
  - workshop
  - jornada-de-dados
  - material-de-apoio
source:
  - "[[Material de apoio]]"
  - "[[Workshop 15-16-12 - Outline 4h]]"
  - "[[Golden Labs - Guia do Dataset e Pegadinhas]]"
---
# Power BI com Claude Code e GitHub Copilot: material de apoio do Dia 1

## Como usar este material

- Siga na ordem: cada seção depende da anterior.
- Os blocos **Faça você** são os exercícios. Faça no seu computador, no seu repositório.
- Os prompts estão em blocos de código: copie e cole sem mudar.
- Quando travar, volte ao **commit** anterior. É para isso que o Git está aqui.

### O caminho do Dia 1

| # | Etapa | Você sai com |
|---|---|---|
| 1 | Preparar o ambiente | Power BI, VS Code, Git e um agente de IA instalados |
| 2 | Conhecer o Golden Labs | O caso que vamos construir |
| 3 | Power BI como código | O projeto salvo em PBIP, aberto no VS Code |
| 4 | Git e GitHub | O projeto num repositório, com histórico |
| 5 | A reunião com a diretoria | Transcrição (bronze) e ata (silver) no repositório |
| 6 | O arquivo de contexto | `AGENTS.md` e `CLAUDE.md`: as regras que a IA lê sempre |
| 7 | As ferramentas de IA | GitHub Copilot e Claude Code no VS Code |
| 8 | Experimento | A prova de que o contexto muda a resposta |
| 9 | Skills | Modelagem de dados e tabela calendário feitas pela IA |
| 10 | Bus matrix | O catálogo de medidas aprovado, pronto para o DAX do Dia 2 |

---

## 1. Antes de começar

### O que você precisa ter

| Item | Para quê |
|---|---|
| **Power BI Desktop** atualizado | Abrir e salvar o projeto em PBIP |
| **VS Code** | Ler e editar os arquivos do projeto e conversar com a IA |
| **Git** | Versionar o projeto |
| **Conta no GitHub** | Guardar o repositório na nuvem |
| **Licença paga do Claude** (para o Claude Code) **e/ou GitHub Copilot** | O agente de IA que vai trabalhar com você |

Você não precisa das duas ferramentas de IA. Escolha uma: o material mostra onde cada uma muda.

### Configurar o Power BI Desktop

Em **Arquivo → Opções e configurações → Opções → Recursos de visualização**, ative (se ainda aparecerem como prévia na sua versão):

- Opção de salvar projeto do Power BI (.pbip)
- Armazenar modelo semântico usando o formato TMDL
- Armazenar relatórios usando o formato de metadados aprimorado (PBIR)

Reinicie o Desktop depois de ativar.

---

## 2. Conheça a Mariana e o Golden Labs

Segunda-feira, 8h30. A Mariana acabou de ser contratada como **desenvolvedora de BI do Golden Labs**. Ela ainda nem decorou o caminho até a copa, e o notebook novo ainda pede atualização.

### O Golden Labs

O Golden Labs é um laboratório de análises clínicas **fictício** do Rio de Janeiro. Ele atende desde o check-up de rotina (hemograma, glicose, colesterol) até exames mais complexos, como os de genética e biologia molecular, que são enviados a um laboratório parceiro.

- **9 unidades:** Centro, Copacabana, Botafogo, Tijuca, Barra da Tijuca, Méier, Campo Grande, Niterói (Icaraí) e a mais nova, **Recreio**, inaugurada em março de 2026.
- **Coleta domiciliar:** uma equipe que vai até a casa do paciente.
- **Cerca de 60 mil atendimentos por ano:** pacientes particulares e de 16 convênios, incluindo o SUS.
- **Mais de 100 exames no catálogo:** cada um com o seu prazo de entrega do laudo.

O laboratório cresceu rápido. Até hoje, quem precisava de um número pedia uma planilha para a TI e esperava. Cada diretor tinha a sua planilha, e as planilhas raramente concordavam entre si.

### A missão da Mariana

A diretoria quer **um único painel de gestão em Power BI**, em que todo mundo olhe o mesmo número. O painel precisa responder a perguntas como:

- Quanto faturamos e quanto vamos receber?
- Quantos pacientes atendemos, e quantos são novos?
- Que unidade está batendo a meta?
- Os laudos estão saindo no prazo?

Os detalhes vêm numa reunião com a diretoria. Por enquanto, a Mariana só sabe que o painel tem que ser **confiável**, e que vai ser construído com ajuda de IA.

### O que ela tem nas mãos

No primeiro dia de trabalho, a TI entregou à Mariana uma pasta com **arquivos CSV** extraídos do sistema do laboratório:

| Arquivo | O que tem |
|---|---|
| `f_atendimento.csv` | Cada exame feito em cada atendimento, de jan/2025 até 10/12/2026 |
| `f_meta.csv` | A meta mensal de cada unidade |
| `d_paciente.csv` | Os pacientes (sem nome nem documento) |
| `d_unidade.csv` | As unidades |
| `d_recepcionista.csv` | A equipe de recepção |
| `d_convenio.csv` | Os convênios e planos |
| `d_procedimento.csv` | O catálogo de exames |
| `feriados_rj.csv` | Os feriados do Rio de Janeiro |

Ainda não tem modelo pronto nem relatório anterior, e não tem nenhum documento dizendo o que significa "faturamento", "paciente novo" ou "no prazo" para o Golden Labs. A TI resumiu: *"os dados estão aí, o resto é com você"*.

> Todos os nomes, operadoras e números do Golden Labs são inventados. Não existe nenhum dado pessoal real.

---

## 3. Power BI como código: do PBIX ao PBIP

### Por que sair do PBIX

O `.pbix` é um arquivo **binário**: um pacote fechado. Faça o teste: copie um `.pbix`, renomeie para `.zip` e abra. São pastas e arquivos compactados que nenhuma pessoa (e nenhuma IA) consegue ler direito. Na prática, o PBIX:

- **não tem diff:** o Git só sabe que o arquivo mudou, não o que mudou;
- **não volta atrás:** se algo quebrou, você não sabe qual mudança quebrou;
- **não deixa a IA trabalhar:** ela não consegue ler nem editar o modelo e os visuais.

O **PBIP** (Power BI Project) salva o mesmo projeto como uma **pasta de arquivos de texto**. O modelo semântico vira **TMDL** e o relatório vira **JSON**. Texto, a IA lê. Texto, o Git compara.

### Como salvar em PBIP

1. Abra o seu `.pbix` no Power BI Desktop.
2. **Arquivo → Salvar como**.
3. No tipo de arquivo, troque **Arquivos do Power BI (.pbix)** por **Arquivos de projeto do Power BI (.pbip)**.
4. Salve.

Pronto. A barra de título passa a mostrar que é um projeto, e **a interface continua exatamente a mesma**. Para quem usa o Power BI no dia a dia, nada muda.

### O que tem dentro da pasta

```
Golden_labs.pbip                    ← o atalho que abre o projeto no Desktop
Golden_labs.SemanticModel/          ← o MODELO SEMÂNTICO (TMDL)
├── definition/
│   ├── database.tmdl
│   ├── model.tmdl                  ← configurações do modelo e lista de tabelas
│   ├── relationships.tmdl          ← todos os relacionamentos
│   ├── expressions.tmdl            ← consultas e parâmetros do Power Query
│   ├── cultures/en-US.tmdl         ← idioma e formatos
│   └── tables/                     ← um arquivo por tabela
│       ├── f_atendimento.tmdl
│       └── d_unidade.tmdl …
├── diagramLayout.json              ← a posição das tabelas no diagrama
└── .pbi/                           ← arquivos locais (cache), ficam fora do Git
Golden_labs.Report/                 ← o RELATÓRIO (JSON, formato PBIR)
├── definition/
│   ├── report.json
│   └── pages/
│       ├── pages.json              ← ordem das páginas e página ativa
│       └── <id da página>/
│           ├── page.json           ← nome, tamanho e configuração da página
│           └── visuals/
│               └── <id do visual>/visual.json   ← um arquivo por visual
└── StaticResources/                ← temas e imagens
```

**TMDL para o modelo, JSON para os visuais.** 

### Lendo um arquivo de tabela (TMDL)

Abra `tables/d_convenio.tmdl` no VS Code. Cada coluna aparece assim:

```tmdl
column 'Início do Contrato'
	dataType: dateTime
	formatString: Long Date
	summarizeBy: none
	sourceColumn: Início do Contrato
```

| Propriedade | O que diz |
|---|---|
| `dataType` | O tipo da coluna: texto (`string`), inteiro (`int64`), decimal, data |
| `summarizeBy` | Se o Power BI soma a coluna sozinho num visual. Por padrão ele soma todo número, até ID. Em ID, ano e mês, o certo é `none` |
| `formatString` | O formato de exibição |
| `sourceColumn` | De qual coluna da origem ela vem |

No fim do arquivo fica a **partição**: o modo da tabela (`import`) e o código **Power Query (M)** que carrega os dados. São exatamente as etapas que você vê no editor do Power Query: origem (o CSV), cabeçalhos promovidos, tipos alterados.

Em `cultures/` fica o idioma do modelo. Com `en-US`, os números usam ponto como separador decimal. Para o padrão brasileiro, o modelo pode usar `pt-BR`.

### Lendo uma página (JSON)

Abra `pages/<id>/page.json`. Lá estão o nome da página (`displayName`), o tamanho e o modo de exibição. Cada visual que você coloca na página vira uma pasta em `visuals/`, com um `visual.json` que diz o tipo do visual, os campos usados e a formatação.

> **Faça você: editar o Power BI sem abrir o Power BI**
>
> 1. Feche o Power BI Desktop.
> 2. No VS Code, abra o `page.json` da primeira página e troque o `displayName` para `"Início"`.
> 3. Salve e abra o `.pbip` no Desktop: a página já se chama **Início**.
>
> É isso que a IA vai fazer por você: editar os arquivos de texto do modelo e do relatório.

### Cuidados

- **Feche o Desktop antes de editar os arquivos à mão.** Se ele estiver aberto, ao salvar ele sobrescreve as suas edições.
- **JSON quebrado = relatório em branco.** Uma vírgula a mais ou uma chave a menos e o Desktop não abre a página. É mais um motivo para ter o Git: você volta para a versão que funcionava.
- **A pasta `.pbi/`** tem o cache dos dados e configurações locais. Ela fica fora do Git (veja o `.gitignore` na próxima seção).

---

## 4. Git e GitHub em poucas palavras

### O que é cada um

- **Git** é o controle de versão: ele guarda o histórico de tudo que mudou nos arquivos do projeto, quem mudou e por quê. Roda no seu computador.
- **GitHub** é o lugar na nuvem onde o repositório fica guardado e é compartilhado com o time.

| Termo | O que é |
|---|---|
| **Repositório** | A pasta do projeto com todo o histórico |
| **Commit** | Uma foto do projeto num momento, com uma mensagem dizendo o que mudou |
| **Stage** | A "área de preparação": o que vai entrar no próximo commit |
| **Branch** | Uma linha de trabalho paralela. A principal se chama `main` |
| **Merge** | Juntar uma branch na outra |
| **Push / Pull** | Enviar commits para o GitHub / trazer commits do GitHub |
| **Diff** | A comparação linha a linha entre duas versões |

> **Você não trabalha mais sozinho.** A IA é o seu segundo desenvolvedor. O Git é como você revisa o que ela fez antes de aceitar.

### Criar o repositório

Você pode criar o repositório em **github.com → New repository**, ou pedir ao agente de IA, dentro da pasta do projeto:

```
Crie um repositório privado no GitHub chamado Golden-Labs para esta pasta, com um .gitignore para projetos PBIP, e faça o primeiro commit.
```

### Privado ou público?

| | Privado | Público |
|---|---|---|
| **Quem vê** | Só você e quem você convidar | Qualquer pessoa na internet |
| **Quando usar** | **Todo projeto de cliente ou da empresa** | Portfólio, material de estudo, projeto open source |

O Golden Labs é fictício e poderia ser público. Use **privado** assim mesmo: é o hábito certo. No projeto real, o repositório tem regra de negócio, nomes de tabelas e caminhos de servidor.

### O `.gitignore` do PBIP

O `.gitignore` diz ao Git o que **não** versionar:

```gitignore
# Power BI Project (PBIP) - arquivos locais
**/.pbi/localSettings.json
**/.pbi/cache.abf
*.pbix
```

O `cache.abf` tem os **dados** importados. Dados não vão para o Git: só o modelo e o relatório.

### O ciclo do dia a dia no VS Code

1. Você (ou a IA) altera um arquivo. No painel **Source Control** do VS Code, ele aparece marcado: **M** (modificado), **U** (novo) ou **D** (apagado).
2. Clique no arquivo para ver o **diff**: em verde o que entrou, em vermelho o que saiu.
3. Clique em **+** para colocar o arquivo no **stage**.
4. Escreva a mensagem e clique em **Commit**.
5. Clique em **Sync Changes** (faz o pull e o push) para mandar para o GitHub.

Os mesmos passos no terminal:

```bash
git status                         # o que mudou?
git add README.md                  # coloca no stage
git commit -m "add readme"         # cria o commit
git push                           # envia para o GitHub
git log --oneline                  # o histórico
git restore arquivo.tmdl           # desfaz a mudança de um arquivo que ainda não foi commitado
git checkout -b modelo             # cria uma branch nova e vai para ela
```

> **Faça você: o primeiro commit do jeito certo**
>
> 1. Abra o `README.md` do repositório e escreva um parágrafo sobre o Golden Labs.
> 2. Salve. Veja o arquivo aparecer em **Source Control**.
> 3. Abra o diff, coloque no stage, faça o commit com a mensagem `add readme` e sincronize.
> 4. Abra o repositório no GitHub e veja o README e o histórico de commits.

---

## 5. A reunião com a diretoria: transcreva tudo

A primeira coisa que a Mariana fez foi uma reunião de 15 minutos com o **CEO** (Henrique Vasconcelos) e a **CFO** (Patrícia Lemos) para entender o que o painel precisa mostrar.

### Dica de ouro: transcreva todas as reuniões

Hoje é fácil e barato transcrever reunião. Faça isso **sempre**:

| Situação                              | Como transcrever                                          |
| ------------------------------------- | --------------------------------------------------------- |
| Reunião no Teams                      | Transcrição nativa do Teams                               |
| Reunião no Google Meet                | Transcrição do Meet (planos pagos do Google Workspace)    |
| Qualquer reunião online ou presencial | Aplicativos de notas de reunião, como o Wispr Flow        |
| Reunião presencial                    | Gravadores com IA, como o Plaud, que também geram resumos |

Por que vale tanto a pena? Porque a transcrição é a **matéria-prima** da knowledge base: o glossário, as regras de negócio e as skills saem dela. E porque ela é a sua prova. Quando um diretor disser, três meses depois, que "paciente ativo" é outra coisa, você mostra o que foi combinado na reunião.

### Bronze e silver: transcrição crua e ata

A ideia é a mesma das camadas de um lakehouse:

| Camada | O que é | Pasta no repositório |
|---|---|---|
| **Bronze** | A transcrição crua, palavra por palavra | `Transcripts (Raw)/` |
| **Silver** | A **ata**: o resumo trabalhado, com as decisões | `Knowledge (Silver)/` |

**A IA trabalha com a ata, nunca com a transcrição crua.** Uma transcrição de 30 minutos é muito texto e gasta muito token. Com uma reunião semanal, são quatro transcrições por mês. É a diferença entre dar um livro inteiro para alguém ler e dar uma página com o resumo.

### O que a reunião decidiu

A transcrição completa está em `Transcripts (Raw)/` e a ata em `Knowledge (Silver)/`. 

O problema, em uma frase: na mesma reunião de diretoria, "atendimentos no ano" tinha **três números diferentes**. Ninguém errou o KPI, mas cada um usou uma definição diferente.

As principais definições aprovadas:

| Termo | Definição |
|---|---|
| **Atendimento** | Uma visita (ID de atendimento distinto), não um exame |
| **Exame realizado** | Soma da quantidade, sem as taxas. Quantidade 0 = cancelado |
| **Faturamento Faturado** | Valor cobrado, pela data do atendimento (o número do CEO) |
| **Faturamento Recebido** | Valor cobrado, pela data do atendimento + prazo do convênio (o número da CFO) |
| **"Faturamento" sozinho** | **Perguntar qual.** No painel, sempre com o sobrenome |
| **Paciente novo** | Data de cadastro no período **e** pelo menos um atendimento no período |
| **Meta** | Existe só por mês × unidade |
| **Laudo no prazo** | Contado em dias úteis (seg a sex, fora dos feriados do RJ) |
| **LGPD** | Só dado agregado, mínimo de 10 pacientes por grupo |

A reunião também definiu as **5 páginas** do painel (Visão Geral, Financeiro, Unidades e Metas, Pacientes, Laudos), deixou o **bot de WhatsApp** do CEO para a fase 2 e fechou o **critério de aceite**: o Faturamento Faturado de 2025 tem que dar **R$ 4.237.874,85**, o fechamento contábil da CFO.

### Change request: quando a definição muda

Se o stakeholder muda uma definição depois de aprovada, todas as medidas que dependem dela precisam ser refeitas. Isso é um **change request**: a mudança está fora do escopo combinado. Em consultoria, change request tem prazo e preço. A transcrição e a ata são o que prova o que tinha sido combinado.

---

## 6. O arquivo de contexto: AGENTS.md e CLAUDE.md

A ata não pode ficar só numa pasta, esperando alguém lembrar de mostrá-la para a IA. As regras do negócio precisam estar **dentro da IA** em toda conversa. Para isso serve o **arquivo de contexto do projeto**.

### O que é

É um arquivo Markdown na raiz do repositório que a IA lê **sozinha, no início de toda conversa**, antes de qualquer pedido seu. Você não precisa anexar nem mencionar: se o arquivo está na pasta, a IA sabe o que está escrito nele.

É a diferença entre a Mariana explicar o Golden Labs para um colega novo **toda manhã** e deixar um documento de boas-vindas que ele lê no primeiro dia.

### Qual arquivo cada ferramenta lê

| Ferramenta | Arquivo que lê automaticamente |
|---|---|
| **GitHub Copilot** (VS Code) | `AGENTS.md` (e também `.github/copilot-instructions.md`) |
| **Claude Code** | `CLAUDE.md` |
| Codex, Cursor e outras | `AGENTS.md`, o padrão aberto |

As versões recentes do Claude Code também leem o `AGENTS.md`, mas só quando **não** existe um `CLAUDE.md` na pasta. O jeito que funciona em todas as versões é o `CLAUDE.md` **importar** o `AGENTS.md`. Então as regras ficam num lugar só, e o `CLAUDE.md` tem uma única linha:

```markdown
@AGENTS.md
```

Assim o Copilot e o Claude Code leem as mesmas regras, e você mantém **um** arquivo. Dois arquivos com o mesmo conteúdo um dia discordam, e aí você está de volta às planilhas do Golden Labs.

### O que vai dentro do AGENTS.md do Golden Labs

O arquivo é escrito a partir da **ata** (silver), nunca da transcrição crua:

1. **O negócio em um parágrafo:** o que é o Golden Labs, quem pediu o painel e qual documento vale quando houver conflito.
2. **Regras de ouro**, as que valem para qualquer tarefa:
   - A regra de negócio manda, não o nome da coluna.
   - Termo sem definição ou sem qualificador: **pergunte**. "Faturamento" sozinho não existe neste projeto.
   - **LGPD:** só dado agregado, mínimo de 10 pacientes por grupo, inclusive nas consultas que a IA faz no modelo.
   - Nada é "pronto" sem um humano conferir.
3. **As definições aprovadas**, cada uma com a coluna dos dados que ela usa. Exemplo: Atendimento = `DISTINCTCOUNT(f_atendimento[ID Atendimento])`, nunca `COUNTROWS`.
4. **As páginas do painel**, para quem é cada uma, e o que está **fora do escopo**.
5. **O critério de aceite:** R$ 4.237.874,85. Se não bater, o modelo está errado.
6. **Onde está cada coisa:** um mapa das pastas do repositório.

**O que não vai:** a transcrição inteira, explicações longas, passo a passo de tarefa (isso é skill) e qualquer dado de paciente.

### O caminho da informação

```
Reunião → Transcripts (Raw) → Knowledge (Silver) → AGENTS.md (contexto, sempre lido)
          bronze               silver: a ata      → .claude/skills/ (como fazer)
```

### Boa prática: uma branch para o conhecimento

Quanto mais a documentação cresce, maior a chance de contradição. Com quatro reuniões por mês, o CEO vai, em algum momento, dizer uma coisa diferente do que disse antes.

Por isso, trabalhe a knowledge base numa **branch própria** (por exemplo, `conhecimento`) e só faça o merge na `main` depois de conferir. Antes do merge, peça para a IA comparar as duas versões:

```
Compare o AGENTS.md e as atas desta branch com a main. Liste toda definição que mudou ou que contradiz uma decisão anterior, com a data de cada reunião.
```

A IA é muito boa nisso: *"Três meses atrás o CEO disse que o faturamento padrão era o Faturado. Na reunião de hoje, disse que é o Recebido."* Você resolve o conflito com a diretoria **antes** de ele chegar à `main`. Se a mudança for confirmada, ela vira um change request.

### Cuidados

- **Faça commit do arquivo de contexto**, como de qualquer outro arquivo. A regra de negócio também tem versão.
- **Abra a pasta certa:** a IA lê o arquivo de contexto da pasta que está aberta no VS Code.
- **Conversa nova depois de mudar o arquivo:** algumas ferramentas só leem o contexto no começo da conversa.
- **Curto e direto:** o arquivo entra em toda conversa e gasta token sempre. Se passar de duas ou três páginas, mova o detalhe para `Knowledge (Silver)/` e deixe só o apontamento.

---

## 7. As ferramentas: GitHub Copilot e Claude Code

Existem muitas ferramentas de IA para trabalhar com código (Gemini, ChatGPT, Cursor e outras). Neste workshop usamos duas: o **GitHub Copilot** e o **Claude Code**. Tudo o que você aprender aqui (arquivo de contexto, skills, MCP) vale para as duas.

### GitHub Copilot

O assistente de IA do GitHub. No VS Code, ele aparece como um painel de chat (extensão **GitHub Copilot Chat**). Para que ele edite arquivos e rode comandos por conta própria, use o modo **Agent** do chat.

- Lê o `AGENTS.md` da pasta aberta.
- Também tem uma versão de terminal, o **Copilot CLI** (comando `copilot`).
- Vantagem: muitas empresas já pagam a licença, junto com o GitHub.

### Claude Code

O agente de programação da Anthropic. Ele lê os arquivos do projeto, edita, roda comandos e pede a sua permissão antes de ações importantes.

- Lê o `CLAUDE.md` da pasta aberta (que, no nosso projeto, importa o `AGENTS.md`).
- Funciona no terminal (comando `claude`) e no VS Code, pela extensão **Claude Code for VS Code**.
- Precisa de um plano pago do Claude.

### No VS Code ou no terminal?

| | Extensão no VS Code | Terminal (CLI) |
|---|---|---|
| **Como abre** | Painel de chat ao lado dos arquivos | `claude` ou `copilot` dentro da pasta do projeto |
| **Para quem** | Quem quer ver os arquivos e o diff enquanto conversa | Quem já está à vontade com a "tela preta" |

Para instalar, procure **GitHub Copilot Chat** e **Claude Code for VS Code** na aba **Extensions** do VS Code. O passo a passo completo, inclusive da versão de terminal, está no [[Guia de instalação]].

### Dois jeitos de a IA mexer no Power BI

| | Sem MCP | Com MCP |
|---|---|---|
| **O que a IA faz** | Edita os arquivos TMDL e JSON do PBIP | Conversa com o modelo **aberto** no Power BI Desktop |
| **Power BI Desktop** | **Fechado** enquanto ela edita | **Aberto**, com o MCP conectado |
| **Consegue calcular um número?** | Não: ela só lê e escreve texto | Sim: roda consultas DAX no modelo |

O **MCP** (Model Context Protocol) é o "cabo USB" entre a IA e o Power BI Desktop. A Microsoft publica um **MCP de modelagem do Power BI**: com ele, a IA cria tabelas, relacionamentos e medidas direto no modelo aberto e confere os números. A instalação do MCP é a tarefa de casa entre o Dia 1 e o Dia 2 (veja o [[Guia de instalação]], passo 6).

**Nos dois jeitos, o `AGENTS.md` é o que faz a IA acertar o negócio.**

---

## 8. Experimento: a mesma pergunta, com e sem contexto

Agora você vai ver com os próprios olhos o que muda quando a IA tem o `AGENTS.md`. São **as mesmas duas perguntas**, sem mudar uma vírgula, primeiro sem o arquivo de contexto e depois com ele.

### As duas perguntas

As perguntas são curtas e não definem nada, do jeito que um diretor perguntaria. É exatamente isso que faz a IA chutar.

```
Qual foi o faturamento do Golden Labs em 2026? Crie a medida DAX e me diga o valor.
```

```
Quantos pacientes novos tivemos por mês em 2025? Crie a medida DAX e me mostre janeiro.
```

### Como preparar o teste

1. **Monte uma pasta de teste** só com o PBIP e os CSVs. **Sem** `AGENTS.md`, sem `CLAUDE.md`, sem transcrições e sem ata. Se a IA encontrar a ata na pasta, ela lê, e o teste "sem contexto" deixa de valer.
2. **Abra o PBIP no Power BI Desktop** e conecte o **MCP de modelagem**, para a IA calcular no modelo de verdade em vez de tentar ler um CSV de 39 MB.
3. **Abra a pasta de teste no VS Code** (File → Open Folder).

### Rodada 1: sem contexto

1. Abra uma **conversa nova**: no Copilot, o botão **+** do chat; no Claude Code, `/clear`.
2. Cole a pergunta 1. Anote a resposta e tire print.
3. Conversa nova, pergunta 2, anote e tire print.
4. **Repita cada pergunta 2 ou 3 vezes**, sempre numa conversa nova. Se a resposta mudar de uma vez para outra, você acabou de ver a IA chutando.

### Rodada 2: com contexto

1. Copie o `AGENTS.md` e o `CLAUDE.md` para a raiz da pasta de teste.
2. Abra uma **conversa nova** (o arquivo de contexto é lido no início da conversa).
3. Faça as mesmas duas perguntas.

### O que observar

| | Sem contexto (o que costuma acontecer) | Com contexto (o que deveria acontecer) |
|---|---|---|
| **Faturamento** | Escolhe um faturamento sem avisar qual. Às vezes multiplica o **Preço Particular** do catálogo pela quantidade | Pergunta: **"Faturado ou Recebido?"** antes de criar a medida |
| **Pacientes novos** | Usa o **primeiro atendimento** no dataset. Janeiro de 2025 aparece com um pico enorme, porque todo paciente antigo que voltou em janeiro vira "novo" | Usa a **data de cadastro** no mês **e** pelo menos um atendimento no mês |
| **Consistência** | Uma resposta diferente a cada execução | A mesma resposta toda vez |

> [!success]- Gabarito (abra depois de testar)
> **Faturamento de 2026** (até 10/12/2026)
> - Faturado, pela data do atendimento: **R$ 4.779.301,63**
> - Recebido, pela data do atendimento + prazo do convênio: **R$ 4.859.334,77**
> - ❌ Preço de tabela × quantidade: R$ 6.884.963,10 (44% acima da realidade)
>
> **Pacientes novos em janeiro de 2025**
> - Cadastro no mês + atendimento no mês: **1.219**
> - ❌ Primeiro atendimento no dataset: 3.948 (um pico falso de 3x)

### Copilot x Claude Code: o que comparar

- **Ela perguntou ou chutou?** Esse é o ponto principal do experimento.
- **Ela leu o arquivo de contexto?** No Copilot, o `AGENTS.md` aparece nas referências usadas na resposta. No Claude Code, pergunte: *"Quais regras deste projeto você está seguindo?"*
- **A medida DAX segue a regra?** `DISTINCTCOUNT` em vez de `COUNTROWS`, `f_atendimento[Valor]` em vez do preço de tabela.
- **O número bate com o gabarito?** Uma medida bonita com o número errado é pior do que nenhuma medida.

### A conclusão

A IA não ficou mais inteligente entre a rodada 1 e a rodada 2. **O modelo é o mesmo, a ferramenta é a mesma e a pergunta é a mesma.** A única diferença é que, na rodada 2, a IA sabe o que a Mariana aprendeu na reunião.

> A IA acerta o DAX, mas erra o negócio. O arquivo de contexto é como você ensina o negócio para ela.

**Se ela acertar sozinha na rodada 1**, isso não prova que o contexto é desnecessário. A IA não é determinística: hoje acertou, amanhã talvez não. O arquivo de contexto existe para ela acertar **sempre**.

---

## 9. Skills: ensinar a IA a fazer do seu jeito

O `AGENTS.md` ensina à IA **o que** é o negócio. A **skill** ensina **como** fazer uma tarefa. A Mariana já escreveu as regras do Golden Labs, mas ainda não disse à IA como ela gosta de modelar nem qual é a calendário da casa. Sem isso, cada pedido de "cria a tabela calendário" sai diferente.

### O que é uma skill

Uma skill é uma **pasta com um arquivo `SKILL.md`**: um manual de instruções para uma tarefa específica. A IA não lê a skill o tempo todo. Ela lê a **descrição** de cada skill e só abre o manual quando o seu pedido combina com ela.

| | Arquivo de contexto (`AGENTS.md`) | Skill |
|---|---|---|
| **Quando a IA lê** | Sempre, em toda conversa | Só quando o pedido combina com a descrição |
| **Responde** | *O que* é o negócio | *Como* fazer uma tarefa |
| **Exemplo** | "Dia útil = seg a sex, fora dos feriados do RJ" | O script da calendário que calcula o dia útil |
| **Tamanho** | Curto: gasta token em toda conversa | Pode ser longo: só é carregado quando usado |

**Regra prática:** se a IA **nunca** pode esquecer, vai no arquivo de contexto. Se é um procedimento para uma tarefa específica, vira skill.

### Anatomia de uma skill

```
.claude/
└── skills/
    ├── modelagem-de-dados/
    │   └── SKILL.md
    ├── tabela-calendario/
    │   └── SKILL.md
    └── bus-matrix/
        └── SKILL.md
```

Todo `SKILL.md` começa com um cabeçalho:

```markdown
---
name: tabela-calendario
description: Cria a tabela Calendário padrão do Golden Labs em Power Query (M),
  com feriados do Rio de Janeiro, dia útil e índice de dias úteis. Use sempre que
  o pedido envolver tabela calendário, tabela de datas, dia útil ou feriados.
---
```

- **`name`:** o nome da pasta, em minúsculas e com hífen.
- **`description`:** a parte mais importante. É **só ela** que a IA lê para decidir se vai usar a skill. Escreva o que a skill faz **e** as palavras que a pessoa vai usar no pedido ("tabela de datas", "dia útil").

Depois do cabeçalho vem o manual: os passos, as regras, os exemplos de código e o que entregar no final.

### Onde a skill fica

| Ferramenta | Pasta das skills do projeto |
|---|---|
| **Claude Code** | `.claude/skills/` |
| **GitHub Copilot** (VS Code e CLI) | `.github/skills/` |

Cada ferramenta procura só na sua pasta. Se o time usa as duas, a skill precisa estar nas duas pastas, com o mesmo conteúdo.

A pasta fica **dentro do repositório**, então a skill vai para o Git junto com o projeto. Quem clonar o repositório recebe as mesmas skills, e a IA do time inteiro trabalha do mesmo jeito.

### Skill 1: `modelagem-de-dados`

Deixa o modelo num **star schema** limpo, em 5 passos:

1. **Classificar as tabelas e declarar o grão:** o que é fato, o que é dimensão e o que representa uma linha de cada tabela. Exemplo: em `f_atendimento`, uma linha é **um exame** dentro de um atendimento, e não um atendimento.
2. **Power Query e tipos:** leitura correta do CSV, decimal com vírgula, `Valor` como Decimal Fixo, coluna só de data na fato (`Data Atendimento`), `Data de Cadastro` de `20161115` para data.
3. **Desligar o auto date/time:** remover as tabelas `LocalDateTable_*` que o Desktop cria escondidas para cada coluna de data.
4. **Relacionamentos:** muitos para um, filtro em sentido único, da dimensão para a fato. Inclui o que é **proibido**: ligar a recepcionista à unidade (as recepcionistas volantes inflam o Centro) ou ligar a coluna Data/Hora à calendário (nada casa e o visual fica em branco).
5. **Propriedades das colunas:** IDs ocultos e sem soma, hierarquia Cidade → Bairro ("Centro" existe em três cidades).

### Skill 2: `tabela-calendario`

Cria sempre a mesma calendário, com as regras do Golden Labs:

- Script em **Power Query**, com nomes em português e meses que ordenam certo (jan, fev, mar…, não em ordem alfabética).
- Os feriados do Rio entram como **consulta não carregada**: alimentam a calendário sem virar tabela no modelo.
- Coluna **`Dia Útil`**: segunda a sexta, fora dos feriados. Sábado não conta.
- Coluna **`Índice Dia Útil`**: dias úteis entre duas datas = índice da data final − índice da data inicial. É a base do **laudo no prazo** e da **meta proporcional** do mês aberto.
- Já vem **marcada como tabela de datas**, com os relacionamentos: data do atendimento (ativo), data da liberação (inativo) e meta por mês.

### O gate: a skill não edita sem você

As skills trabalham em duas etapas:

1. **Antes de editar**, a IA entrega um plano: o que está fora do padrão, em qual arquivo e como ela vai corrigir. E **espera a sua aprovação**.
2. **Depois de editar**, ela lista os arquivos alterados e pede para você conferir o **diff no Git**, abrir o PBIP no Desktop e conferir **um número**.

A IA é o seu segundo desenvolvedor. Quem aprova é você.

> **Faça você: modelagem e calendário**
>
> 1. Crie uma branch: `git checkout -b modelo`.
> 2. **Sem MCP:** feche o Power BI Desktop e peça:
>    ```
>    Arrume o modelo semântico do Golden Labs seguindo a skill de modelagem de dados.
>    ```
> 3. Leia o plano. Aprove só o que fizer sentido.
> 4. Confira o diff no VS Code e reabra o PBIP no Desktop.
> 5. Peça a calendário:
>    ```
>    Crie a tabela calendário.
>    ```
>    Repare que você não precisou dizer "com feriados do Rio" nem "com dia útil": a skill já sabe.
> 6. Commit: `modelo: star schema e tabela calendário`.
> 7. **Com MCP (opcional):** numa branch nova a partir da `main`, abra o Desktop, conecte o MCP e repita os pedidos. Compare o caminho e o resultado.

### O que conferir

- [ ] Soma de `Valor` em 2025 = **R$ 4.237.874,85** (o critério de aceite da CFO)
- [ ] Nenhuma tabela `LocalDateTable_*` no modelo
- [ ] A Calendário tem o ícone de tabela de datas
- [ ] Carnaval (16 e 17/02/2026) e Corpus Christi (04/06/2026) com `Dia Útil = Não`
- [ ] Os meses aparecem em ordem num gráfico
- [ ] Nenhum relacionamento bidirecional e nenhum entre `d_recepcionista` e `d_unidade`

Desligue também a opção no Desktop, para ele não criar as tabelas escondidas de novo: **Arquivo → Opções e configurações → Opções → Arquivo atual → Carregamento de dados → Data/hora automática**.

### Cuidados

- **Uma skill, uma tarefa.** Uma skill que faz modelagem, DAX e relatório ao mesmo tempo vira um manual que a IA lê pela metade.
- **A descrição é o gatilho.** Se a IA não usou a skill, quase sempre o problema está na `description`: faltou a palavra que você usou no pedido.
- **A skill não substitui o `AGENTS.md`.** A regra de negócio fica no contexto. A skill aponta para ela ("leia o `AGENTS.md` antes de começar") em vez de copiar.
- **Skill também tem versão.** Mudou o jeito de fazer? Mude a skill e faça commit.

---

## 10. Bus matrix e catálogo de medidas: definir antes de construir

O modelo está pronto e a calendário também. O próximo passo natural seria pedir as medidas DAX. **Ainda não.** Antes, a Mariana volta para a knowledge base e responde, medida por medida: o que ela significa, de onde vem o número, por onde pode ser cortada e qual pergunta da diretoria ela responde.

Sem isso, a IA cria 30 medidas que rodam, e ninguém sabe dizer se estão certas.

### O que é o bus matrix

O bus matrix é uma ferramenta do Ralph Kimball, o pai da modelagem dimensional. É uma tabela simples:

- **Linhas:** os **processos de negócio**, os eventos que a empresa mede (atender, receber, liberar laudo, bater meta).
- **Colunas:** as **dimensões** do modelo (calendário, unidade, paciente, convênio…).
- **X** no cruzamento: aquele processo pode ser analisado por aquela dimensão. **—**: não pode, e uma nota explica por quê.

No Golden Labs:

| Processo | Grão | Calendário | Unidade | Paciente | Convênio | Procedimento | Recepcionista |
|---|---|---|---|---|---|---|---|
| Atendimento | Item | X | X | X | X | X | X |
| Recebimento | Item | X | X | X | X | X | X |
| Laudo | Item com laudo | X | X | X | X | X | X |
| Meta | Mês × unidade | X (mês/ano) | X | — | — | — | — |
| Cadastro de paciente | Paciente | X | — | X | — | — | — |

O bus matrix responde, numa olhada, perguntas que só apareceriam no relatório pronto:

- **"Por que o % da meta fica em branco quando eu filtro um convênio?"** Porque a meta não existe por convênio.
- **"Como eu comparo o realizado com a meta?"** Pelas **dimensões conformadas**, as que os dois processos compartilham: Calendário e Unidade.
- **"Por que o total de pacientes cadastrados não muda quando eu filtro a unidade?"** Porque o cadastro não tem unidade. A unidade vem do atendimento.

### O catálogo de medidas: a base de métricas

O bus matrix é o mapa. O **catálogo de medidas** detalha cada medida, uma linha por medida, como uma planilha de Excel. As colunas respondem a cinco perguntas:

| Pergunta | Colunas |
|---|---|
| **O que é?** | ID, Medida, Tipo (base, derivada, inteligência de tempo, coluna calculada), Pasta, Definição de negócio |
| **Como calcula?** | Cálculo em palavras, DAX (rascunho), Tabela fato, Colunas usadas, Medidas usadas, Filtros e exceções, Formato |
| **Por onde corta?** | Grão, Dimensões válidas, Dimensões inválidas, Aditividade, Relacionamento de data |
| **Para que serve?** | Pergunta de negócio, Página do painel, Dono da definição, Fonte |
| **Está certa?** | Valor de referência, Status, Observações |

Exemplo de uma linha:

| Campo | Faturamento Recebido |
|---|---|
| **Definição de negócio** | O dinheiro que entra no caixa, na data prevista pelo prazo do convênio |
| **Cálculo** | Soma de Valor, posicionada na data do atendimento + prazo de pagamento do convênio |
| **Colunas usadas** | `f_atendimento[Valor]`, `f_atendimento[Data Atendimento]`, `d_convenio[Prazo de Pagamento (dias)]` |
| **Dimensões válidas** | Calendário, Unidade, Convênio, Procedimento |
| **Filtros e exceções** | Previsão pelo contrato, não baixa real. SUS = 120 dias |
| **Pergunta de negócio** | Quanto vai entrar no caixa nos próximos meses? |
| **Página** | Financeiro |
| **Dono** | CFO |
| **Status** | Aprovada |

Duas colunas merecem atenção:

- **Dono:** quem decide a definição. Se a medida mudar, é com essa pessoa que você fala, não com quem pediu o gráfico.
- **Status:** `Pendente → Aprovada → Criada → Validada`. A IA só escreve DAX de medida **aprovada**. Uma medida só fica **validada** quando o número bate com uma referência.

### Por que CSV e não Excel

O catálogo é um `.csv`, e não um `.xlsx`, pelo mesmo motivo que o PBIP substitui o PBIX: **o `.xlsx` é binário e o Git não mostra o que mudou.** Com o CSV, quando a CFO mudar uma definição, o diff mostra exatamente a linha e a palavra alterada.

E ele abre no Excel do mesmo jeito: com separador `;` e codificação UTF-8 com BOM, é só dar dois cliques. Precisa mandar um `.xlsx` para a diretoria? A IA gera a partir do CSV.

### A skill `bus-matrix`

A skill gera os dois arquivos na camada silver:

```
Knowledge (Silver)/
├── 2026-12-14 Reunião diretoria - ata.md
├── bus-matrix.md              ← processos × dimensões, com notas
└── catalogo-de-medidas.csv    ← a base de métricas
```

O que ela faz:

1. **Lê as fontes, nesta ordem:** o `AGENTS.md`, as atas e o modelo semântico (para usar os nomes **reais** das tabelas e colunas).
2. **Identifica os processos de negócio** e o grão de cada um.
3. **Monta o bus matrix**, com uma nota para cada **—** e cada exceção.
4. **Lista as medidas** percorrendo as definições aprovadas, as páginas do painel e as comparações pedidas (vs mês anterior, vs ano anterior, mesmas unidades, % da meta).
5. **Preenche o catálogo**, uma linha por medida.
6. **Confere a rastreabilidade nos dois sentidos:** toda página tem as medidas de que precisa? Toda medida aparece em alguma página?

E a regra mais importante: **a skill nunca inventa definição.** O que não está no `AGENTS.md` nem na ata entra como `Pendente` e vai para a lista "Preciso da sua confirmação".

> **Faça você: bus matrix e catálogo**
>
> 1. Faça commit da calendário antes, para ter um ponto de volta.
> 2. Peça:
>    ```
>    Monte o bus matrix e o catálogo de medidas do Golden Labs.
>    ```
> 3. Leia o resumo no chat: o bus matrix e a tabela **ID | Medida | Definição | Página | Status**.
> 4. Leia a lista **"Preciso da sua confirmação"** com calma. É aqui que está o valor da etapa.
> 5. Abra o `catalogo-de-medidas.csv` no Excel e confira três medidas de ponta a ponta.
> 6. Aprove (a IA muda o status para `Aprovada`) e faça o commit: `conhecimento: bus matrix e catálogo de medidas v1`.

### O que o bus matrix descobre antes do DAX

Quando a Mariana rodou a skill, a IA encontrou problemas que só apareceriam no relatório pronto, na frente da CFO:

- **A calendário é curta demais para o Recebido.** Ela vai até 31/12/2026, mas um atendimento do SUS de 10/12/2026 só é pago em abril de 2027. Sem estender a calendário, os recebíveis de 2027 somem da página Financeiro.
- **O Recebido do começo de 2025 está incompleto.** Os dados começam em janeiro de 2025, então os atendimentos de 2024 que seriam pagos de janeiro a abril de 2025 não estão lá.
- **Pacientes Cadastrados não responde ao filtro de unidade.** O cadastro não tem unidade. O filtro de unidade não vai mexer nesse cartão, e alguém vai achar que é bug.

Nenhum desses é erro de DAX. São consequências do negócio e do modelo, e cada um vira uma decisão para a diretoria **antes** de virar uma reclamação.

### Cuidados

- **Não pule esta etapa porque "as medidas são óbvias".** "Faturamento" e "pacientes" também pareciam óbvias antes da reunião.
- **O DAX do catálogo é rascunho.** A versão final é construída no Dia 2 e conferida contra o valor de referência.
- **Sem dados de paciente no catálogo.** Só a regra. O catálogo vai para o Git e pode ser compartilhado.
- **Um catálogo por modelo, não por relatório.** Dois relatórios no mesmo modelo usam as mesmas medidas, com as mesmas definições.

---

## Fechamento do Dia 1

### O seu repositório agora

```
Golden-Labs/
├── AGENTS.md                      ← o contexto: o negócio e as regras
├── CLAUDE.md                      ← @AGENTS.md
├── README.md
├── .gitignore
├── Golden_labs.pbip
├── Golden_labs.SemanticModel/     ← o modelo em TMDL: star schema + Calendário
├── Golden_labs.Report/            ← o relatório em JSON (PBIR)
├── Transcripts (Raw)/             ← bronze: a transcrição da reunião
├── Knowledge (Silver)/            ← silver: ata, bus matrix e catálogo de medidas
└── .claude/skills/                ← modelagem-de-dados, tabela-calendario, bus-matrix
```

### O que você aprendeu

1. **Power BI virou código.** O PBIP transforma o projeto em texto: TMDL para o modelo, JSON para os visuais.
2. **O Git é a sua rede de segurança.** Todo passo vira um commit, e toda mudança da IA passa pelo diff antes de entrar.
3. **Transcreva tudo, trabalhe com a ata.** A transcrição é a prova (bronze). A ata é o que a IA usa (silver).
4. **O contexto ensina o negócio.** O `AGENTS.md` é lido em toda conversa e faz a IA perguntar em vez de chutar.
5. **As skills ensinam o jeito de fazer.** A mesma tarefa sai do mesmo jeito, toda vez, para o time inteiro.
6. **Definir antes de construir.** O bus matrix e o catálogo de medidas pegam os problemas antes do DAX.

### Para amanhã

- [ ] **Instale o MCP de modelagem do Power BI** pelo [[Guia de instalação]] (passo 6) e teste a conexão com o modelo aberto no Desktop. Assim a aula 2 não começa com instalação.
- [ ] Faça o commit e o push de tudo o que você fez hoje.

No Dia 2, a IA conecta no modelo pelo MCP e constrói as medidas DAX e as páginas do relatório **em cima do que você escreveu hoje**, com um gate humano em cada etapa.

### Glossário rápido

| Termo | Significado |
|---|---|
| **PBIP** | Power BI Project: o projeto salvo como pasta de arquivos de texto |
| **TMDL** | A linguagem de texto do modelo semântico (tabelas, colunas, medidas, relacionamentos) |
| **PBIR** | O formato JSON do relatório (páginas e visuais) |
| **Commit / Branch / Merge** | Foto do projeto / linha paralela de trabalho / juntar uma linha na outra |
| **Diff** | Comparação linha a linha entre duas versões |
| **Bronze / Silver** | Dado cru (transcrição) / dado trabalhado (ata) |
| **AGENTS.md / CLAUDE.md** | O arquivo de contexto que a IA lê em toda conversa |
| **Skill** | Um manual de "como fazer" que a IA abre quando a tarefa pede |
| **MCP** | O conector entre a IA e o modelo aberto no Power BI Desktop |
| **Gate** | O ponto em que um humano confere antes de a etapa seguir |
| **Grão** | O que uma linha de uma tabela fato representa |
| **Star schema** | Modelo com as fatos no centro e as dimensões em volta |
| **Bus matrix** | A tabela de processos de negócio × dimensões |
| **Change request** | Mudança fora do escopo combinado, com novo prazo e custo |
