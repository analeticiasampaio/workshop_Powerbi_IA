---
created: 2026-12-14
status: v1
tags:
  - workshop
  - jornada-de-dados
  - transcricao
source:
  - "[[Golden Labs - Guia do Dataset e Pegadinhas]]"
  - "[[Workshop 15-16-12 - Outline 4h]]"
---
# Golden Labs: reunião de alinhamento do painel de gestão

**Reunião:** Painel de gestão Golden Labs: definições e escopo
**Data:** segunda-feira, 14/12/2026, 10h00 às 10h16 · Microsoft Teams
**Participantes:**
- Henrique Vasconcelos: CEO e fundador (médico patologista)
- Patrícia Lemos: CFO
- Mariana Rocha: desenvolvedora de BI (1ª semana na empresa)

*Transcrição automática do Teams. A Mariana retirou as falas fora do assunto e corrigiu os nomes próprios.*

---

**Henrique Vasconcelos** · 00:00:06
Bom dia, Mariana. Seja bem-vinda. A Patrícia já entrou? Ah, tá aí. Bom dia, Patrícia.

**Patrícia Lemos** · 00:00:11
Bom dia, bom dia.

**Henrique Vasconcelos** · 00:00:14
Vou direto ao ponto, porque às onze tenho reunião com uma operadora. Mariana, o problema é o seguinte: toda segunda-feira a reunião de diretoria vira uma discussão sobre qual planilha está certa. Semana passada eu levei 60 mil atendimentos no ano, a Patrícia levou 250 mil e o comercial levou um terceiro número. A gente passou meia hora discutindo o número e cinco minutos discutindo o negócio.

**Patrícia Lemos** · 00:00:38
Em minha defesa, o meu número é de exames, não de atendimentos. Mas na planilha estava escrito "atendimentos", então eu entendo a confusão.

**Mariana Rocha** · 00:00:46
É exatamente isso que eu queria resolver hoje. Antes de construir qualquer coisa, eu queria fechar com vocês o que cada número significa. Eu anoto tudo, mando um resumo hoje à tarde e vocês aprovam. Esse resumo vira a regra do painel, e a IA que vai me ajudar a construir também vai seguir essas regras. Pode ser?

**Henrique Vasconcelos** · 00:01:02
Perfeito. Pode perguntar.

## Atendimento e exame

**Mariana Rocha** · 00:01:05
Então começo pelo mais básico. O que é um atendimento para vocês?

**Henrique Vasconcelos** · 00:01:10
O paciente chega, pega a senha, a recepção abre a ficha. Se ele faz cinco exames naquela visita, é um atendimento. Um atendimento é uma visita.

**Mariana Rocha** · 00:01:19
No arquivo que a TI me passou, cada exame é uma linha, e todas as linhas da mesma visita repetem o mesmo ID de atendimento. Então atendimento é a contagem de IDs de atendimento distintos, e não a contagem de linhas. Certo?

**Henrique Vasconcelos** · 00:01:31
Isso. Se contar linha, dá o número da Patrícia.

**Patrícia Lemos** · 00:01:34
Que é o número de exames, então. Cada linha é um exame.

**Mariana Rocha** · 00:01:37
Quase. Eu vi duas coisas nos dados. Tem linha com quantidade zero, que parece ser exame cancelado. E no catálogo tem um setor chamado "Atendimento" com a taxa de coleta domiciliar e a taxa de urgência. Elas também aparecem como linha.

**Patrícia Lemos** · 00:01:52
Quantidade zero é cancelado, sim. O paciente desiste, o convênio nega a autorização. E taxa não é exame. Então exame realizado é a soma da quantidade, sem as taxas. Cancelado já fica de fora, porque soma zero.

**Henrique Vasconcelos** · 00:02:05
Mas a taxa entra no faturamento, hein. Coleta domiciliar são sessenta reais por visita. Urgência, quarenta. É dinheiro.

**Patrícia Lemos** · 00:02:12
Entra no faturamento, só não conta como exame.

**Mariana Rocha** · 00:02:15
Anotado. Taxa entra no faturamento e fica fora de exames realizados. E a coleta domiciliar aparece como uma unidade própria, a "Coleta Domiciliar", com toda visita levando a taxa.

## Faturamento

**Henrique Vasconcelos** · 00:02:25
Agora o que mais me importa: faturamento. Eu quero ver o faturamento por mês, por unidade, por convênio.

**Patrícia Lemos** · 00:02:31
Henrique, qual faturamento? Porque o seu e o meu nunca batem também.

**Henrique Vasconcelos** · 00:02:35
O que a gente faturou, ué.

**Patrícia Lemos** · 00:02:37
Pois é. Você olha pelo dia em que o paciente foi atendido. Eu olho pelo dia em que o dinheiro entra no caixa. O particular paga na hora. O convênio paga em 30, 45, 60, 90 dias, depende do contrato. O SUS paga em 120. Um exame de novembro do SUS só entra no meu caixa em março.

**Mariana Rocha** · 00:02:56
Então são dois números diferentes, e os dois são legítimos. A minha proposta de nome: **Faturamento Faturado** é o valor cobrado, contado pela data do atendimento. **Faturamento Recebido** é o mesmo valor, contado pela data do atendimento mais o prazo de pagamento do convênio. O prazo está no cadastro do convênio, em dias.

**Patrícia Lemos** · 00:03:15
Isso. Só um detalhe: a gente não tem a baixa real do contas a receber nesses arquivos, então o recebido é uma previsão pelo prazo do contrato. Para o painel, por enquanto, serve. Glosa e atraso de operadora ficam para outra conversa.

**Mariana Rocha** · 00:03:29
E quando alguém me pedir só "faturamento", sem dizer qual?

**Henrique Vasconcelos** · 00:03:33
Aí é o faturado. É o que eu falo no conselho.

**Patrícia Lemos** · 00:03:36
Não, Henrique. Eu prefiro que ela pergunte de volta. É melhor perder dez segundos perguntando do que eu levar um número errado para o conselho. E no painel nunca escreve "faturamento" sozinho. Sempre com o sobrenome: faturado ou recebido.

**Henrique Vasconcelos** · 00:03:48
Tá bom, tá bom. Pergunta. Mas se for eu, a resposta é faturado.

**Mariana Rocha** · 00:03:52
*(risos)* Combinado. "Faturamento" sem qualificador: perguntar qual. E todo título no painel diz qual dos dois.

**Mariana Rocha** · 00:03:58
Outra coisa sobre o valor. No catálogo de exames tem um "Preço Particular", e no arquivo de atendimentos tem o "Valor" de cada item. Qual dos dois é o faturamento?

**Patrícia Lemos** · 00:04:08
Sempre o valor do atendimento. O preço do catálogo é a tabela particular, e só o particular paga a tabela cheia. Cada convênio paga a sua tabela, e o SUS paga 30% da particular. Se você multiplicar o preço do catálogo pela quantidade, o faturamento fica uns 40% maior do que a realidade.

**Henrique Vasconcelos** · 00:04:24
E aquele preço do catálogo é o de 2026. Em janeiro a gente reajustou a tabela particular em 6%. Em 2025 cobrava menos.

**Mariana Rocha** · 00:04:31
Então faturamento vem sempre do Valor do atendimento, e o preço do catálogo serve só como referência. E o ticket médio, como vocês calculam?

**Henrique Vasconcelos** · 00:04:39
Quanto cada visita deixa no laboratório.

**Mariana Rocha** · 00:04:42
Então é Faturamento Faturado dividido por atendimentos, que são as visitas. Não por exame.

**Henrique Vasconcelos** · 00:04:47
Isso. Fica em torno de oitenta reais, se não me engano.

## Crescimento e comparações

**Henrique Vasconcelos** · 00:04:52
Outra coisa que eu quero ver é quanto a gente cresceu. Eu já falei para o conselho que crescemos quase 20% este ano.

**Patrícia Lemos** · 00:04:59
Com o Recreio dentro. O Recreio abriu em março, Mariana. Em 2025 ele não existia. Então qualquer real do Recreio parece crescimento.

**Henrique Vasconcelos** · 00:05:07
Mas é crescimento. A unidade é nossa.

**Patrícia Lemos** · 00:05:10
É crescimento da empresa, não é crescimento das unidades. Se a gente quer saber se as unidades antigas estão indo bem, tem que comparar banana com banana.

**Mariana Rocha** · 00:05:17
No varejo isso se chama crescimento "mesmas lojas". Eu proponho mostrar os dois, com o nome claro: o crescimento total da empresa e o **crescimento mesmas unidades**, que só considera unidades com os dois períodos completos. O Recreio fica fora do comparativo até ter um ano inteiro para comparar.

**Henrique Vasconcelos** · 00:05:34
Justo. E no gráfico por unidade, o Recreio aparece como? Porque contra zero dá um crescimento infinito.

**Mariana Rocha** · 00:05:40
Ele aparece com o faturamento dele, mas sem percentual de crescimento, marcado como unidade nova. Unidade sem o período anterior completo não entra no ano contra ano.

**Patrícia Lemos** · 00:05:49
E tem o reajuste. Parte desses 20% é só preço. Eu quero ver quanto é preço e quanto é volume.

**Mariana Rocha** · 00:05:56
Então eu coloco lado a lado o crescimento do faturamento e o crescimento de atendimentos e de exames, sempre nas mesmas unidades. Se o faturamento cresce 12% e o volume cresce 6%, a diferença é preço e mix.

**Patrícia Lemos** · 00:06:09
Perfeito.

**Henrique Vasconcelos** · 00:06:11
E já que estamos falando de comparação: ontem eu abri a planilha do comercial e dezembro estava 65% abaixo de novembro. Quase caí da cadeira.

**Mariana Rocha** · 00:06:19
Os dados vão até dia 10 de dezembro. A planilha comparou dez dias de dezembro com o mês de novembro inteiro.

**Henrique Vasconcelos** · 00:06:25
Ah. Então não caiu.

**Mariana Rocha** · 00:06:27
Até onde eu vi, não, cresceu em relação aos mesmos dias de novembro. A regra que eu proponho: o mês que ainda está aberto é sempre comparado até o mesmo dia do mês anterior. Dia 1 a 10 de dezembro contra dia 1 a 10 de novembro. Vale também para a comparação com o ano anterior.

**Henrique Vasconcelos** · 00:06:42
Aprovado. Isso já paga o painel.

## Unidades e metas

**Henrique Vasconcelos** · 00:06:47
Agora unidades e meta. Cada gerente de unidade tem duas metas por mês: faturamento e atendimentos. Eu quero ver quem está batendo.

**Mariana Rocha** · 00:06:56
Três perguntas. A meta de atendimentos é de visitas ou de exames?

**Patrícia Lemos** · 00:07:00
Visitas. Atendimento é visita, como a gente combinou.

**Mariana Rocha** · 00:07:03
A meta de faturamento é sobre o faturado ou o recebido?

**Patrícia Lemos** · 00:07:06
Faturado, pela data do atendimento. O gerente não controla quando o convênio paga.

**Mariana Rocha** · 00:07:11
E a meta existe só por mês e por unidade? Ou tem meta por dia, por convênio, por exame?

**Patrícia Lemos** · 00:07:17
Só mês e unidade. A gente define em dezembro para o ano seguinte, unidade por unidade, mês a mês. Não tem nada mais detalhado que isso.

**Mariana Rocha** · 00:07:25
Então a meta não pode ser cortada por dia, por convênio ou por exame. Se alguém filtrar o painel por convênio, a meta não tem como responder.

**Henrique Vasconcelos** · 00:07:33
Faz sentido. E o Recreio tem meta desde março, quando abriu. Com uma meta menor no começo, porque a unidade ainda estava ganhando movimento.

**Henrique Vasconcelos** · 00:07:41
E falando em meta: na sexta o gerente do Méier me ligou desesperado porque estava com 30% da meta de dezembro.

**Mariana Rocha** · 00:07:48
É o mesmo problema da comparação. A meta de dezembro é do mês cheio, e o mês só tem dez dias de dados. Para o mês aberto, eu proponho comparar com a meta proporcional aos dias úteis que já passaram. Os meses fechados comparam com a meta cheia.

**Patrícia Lemos** · 00:08:02
Dias úteis, não dias corridos. Dezembro tem Natal e Ano-Novo, o movimento cai muito no fim do mês.

**Mariana Rocha** · 00:08:08
Dias úteis. Volto nisso quando a gente falar de laudo, porque é a mesma definição.

**Mariana Rocha** · 00:08:13
Mais uma coisa sobre unidade. Nos dados, o atendimento tem a unidade onde ele aconteceu, e a recepcionista também tem uma unidade, que é a lotação dela. Qual vale?

**Henrique Vasconcelos** · 00:08:23
Onde aconteceu. Sempre. A gente tem as recepcionistas volantes, que são lotadas no Centro mas cobrem férias e folga em qualquer unidade.

**Patrícia Lemos** · 00:08:31
Se usar a lotação, o Centro fica enorme e as outras unidades encolhem. Aconteceu numa planilha antiga do RH, inclusive.

**Mariana Rocha** · 00:08:37
Então unidade é sempre a do atendimento. A lotação da recepcionista só serve para olhar a equipe.

## Pacientes

**Henrique Vasconcelos** · 00:08:44
Pacientes. Quantos pacientes a gente tem?

**Mariana Rocha** · 00:08:47
Essa pergunta tem pelo menos três respostas certas, então eu preciso saber qual vocês querem. Pacientes **cadastrados**, que é a base inteira. Pacientes **atendidos** no período, que são os que vieram pelo menos uma vez. E pacientes **novos**.

**Henrique Vasconcelos** · 00:09:01
Os três. Mas o que o marketing me cobra é paciente novo.

**Mariana Rocha** · 00:09:05
E o que é um paciente novo para vocês?

**Henrique Vasconcelos** · 00:09:08
O que veio pela primeira vez.

**Mariana Rocha** · 00:09:10
Aí tem uma armadilha. Os atendimentos que eu recebi começam em janeiro de 2025. Se eu usar "primeiro atendimento nos dados", todo paciente antigo que voltou em janeiro de 2025 vira paciente novo. Janeiro de 2025 ia aparecer com um pico de pacientes novos que não aconteceu.

**Patrícia Lemos** · 00:09:25
O cadastro tem a data de cadastro. Veio do sistema antigo na migração, tem paciente cadastrado em 2010.

**Mariana Rocha** · 00:09:31
Então a proposta: paciente novo é quem tem a **data de cadastro dentro do período** e **pelo menos um atendimento no mesmo período**. Quem se cadastrou e nunca veio não conta como novo.

**Henrique Vasconcelos** · 00:09:41
Aprovado. Cadastro sem atendimento não é paciente, é intenção.

**Henrique Vasconcelos** · 00:09:46
Eu também quero o perfil por idade. Os convênios sênior são estratégicos para a gente, quero acompanhar o 60+.

**Mariana Rocha** · 00:09:52
Que faixas vocês usam?

**Henrique Vasconcelos** · 00:09:54
0 a 17, 18 a 39, 40 a 59 e 60+.

**Mariana Rocha** · 00:09:58
E a idade é a idade **na data do atendimento**, não a idade de hoje. Quem fez exame em 2025 com 59 anos entra no 40 a 59 naquele atendimento, mesmo que hoje tenha 60.

**Henrique Vasconcelos** · 00:10:08
Faz sentido. Senão o 60+ do ano passado fica inflado.

**Henrique Vasconcelos** · 00:10:12
E de onde os pacientes vêm. Bairro.

**Mariana Rocha** · 00:10:15
Só um cuidado: tem bairro "Centro" no Rio, em Niterói e em Nova Iguaçu. Se eu mostrar só o bairro, os três viram um. Então é sempre cidade e depois bairro.

**Patrícia Lemos** · 00:10:24
E uma regra que para mim não é negociável: nada de paciente individual nesse painel. Nem nome, nem lista, nem "top 20 pacientes". O nosso encarregado de dados vai me cobrar, e com razão. É LGPD.

**Mariana Rocha** · 00:10:35
Concordo. Só dado agregado, com um mínimo de 10 pacientes por grupo. E isso vale também para as consultas que eu fizer com a IA: ela nunca vai listar paciente por linha, só totais.

**Patrícia Lemos** · 00:10:46
Ótimo. Põe isso por escrito.

## Laudos

**Henrique Vasconcelos** · 00:10:49
Laudo no prazo. Esse é o meu indicador de qualidade. As operadoras reclamam de atraso, e eu não tenho um número para responder.

**Mariana Rocha** · 00:10:57
No catálogo, cada exame tem um prazo em dias úteis. E no atendimento tem a data e hora da liberação do laudo. O prazo conta a partir de quando?

**Henrique Vasconcelos** · 00:11:06
Da data do atendimento até a data da liberação. Se o prazo é 3 dias úteis e saiu em 3, está no prazo.

**Mariana Rocha** · 00:11:13
E dia útil é segunda a sexta? Vocês abrem sábado, eu vi.

**Henrique Vasconcelos** · 00:11:17
Sábado abre até o meio-dia, só para coleta, mas não conta como dia útil para laudo. Domingo fecha. E feriado a gente fecha todos: nacional, estadual, municipal do Rio, e ponto facultativo também. Carnaval e Corpus Christi, fechado.

**Mariana Rocha** · 00:11:31
A TI me mandou uma lista de feriados do Rio de 2024 a 2027. Uso essa.

**Mariana Rocha** · 00:11:35
E os laudos que ainda não saíram? Tem item com a data de liberação em branco.

**Henrique Vasconcelos** · 00:11:40
Pendente não é atrasado. Ainda.

**Mariana Rocha** · 00:11:43
Então o percentual no prazo considera só os laudos liberados, e os pendentes ficam fora da conta. Mas eu mostro um número separado de laudos pendentes, para ninguém esquecer deles.

**Henrique Vasconcelos** · 00:11:52
Isso. E taxa e exame cancelado não têm laudo, então nem entram.

**Henrique Vasconcelos** · 00:11:56
Outra coisa: separa os exames que a gente faz aqui dos que vão para o laboratório de apoio. Os de apoio, genética, biologia molecular, atrasam mais, e o problema é do parceiro, não da minha equipe.

**Mariana Rocha** · 00:12:08
No catálogo tem a coluna Realização, com Interno e Apoio. Uso essa.

## Convênios

**Patrícia Lemos** · 00:12:13
Sobre convênios, um detalhe. A Sol Nascente encerrou o contrato em junho de 2025. No cadastro ela está como inativa, mas teve faturamento até junho.

**Mariana Rocha** · 00:12:22
Então o status serve para a lista de contratos vigentes, e não para filtrar o histórico. Se eu filtrar só convênio ativo, o faturamento de 2025 muda.

**Patrícia Lemos** · 00:12:30
Exatamente. O histórico tem que bater com a contabilidade.

## As páginas do painel

**Mariana Rocha** · 00:12:35
Deixa eu propor como eu organizaria o painel, e vocês me corrigem. Cinco páginas.

**Mariana Rocha** · 00:12:40
A primeira é a **Visão Geral**, que é a sua, Henrique. Faturamento Faturado, Atendimentos, Ticket Médio, Pacientes Atendidos, Pacientes Novos e o percentual da meta, todos com comparação contra o mês anterior e contra o ano anterior, e uma linha de tendência mês a mês.

**Henrique Vasconcelos** · 00:12:58
É a página que eu abro na segunda de manhã. Perfeito.

**Mariana Rocha** · 00:13:02
A segunda é o **Financeiro**, a sua, Patrícia. Faturado contra Recebido por mês, faturamento por convênio com o prazo de pagamento, a participação do SUS e o quanto vem de taxas.

**Patrícia Lemos** · 00:13:13
E o recebido dos próximos meses. Quero ver quanto entra em janeiro e fevereiro do que já foi atendido.

**Mariana Rocha** · 00:13:19
Dá, porque o recebido é pela data do atendimento mais o prazo. Anotado.

**Mariana Rocha** · 00:13:23
A terceira é **Unidades e Metas**: faturamento e atendimentos contra a meta por unidade, crescimento mesmas unidades, com o Recreio marcado como unidade nova.

**Mariana Rocha** · 00:13:33
A quarta é **Pacientes**: cadastrados, atendidos e novos por mês, faixa etária e mapa por cidade e bairro. Tudo agregado.

**Mariana Rocha** · 00:13:42
E a quinta é **Laudos**: percentual no prazo por setor, interno contra apoio, e laudos pendentes.

**Henrique Vasconcelos** · 00:13:49
E os filtros?

**Mariana Rocha** · 00:13:51
Período, unidade e convênio em todas as páginas. Só lembrando que a meta não responde ao filtro de convênio.

**Henrique Vasconcelos** · 00:13:57
Quem vai ver? Diretoria e os nove gerentes de unidade. Por enquanto todo mundo vê todas as unidades, não tem problema.

**Patrícia Lemos** · 00:14:04
Mas o Financeiro, só diretoria.

**Mariana Rocha** · 00:14:06
Anotado. Na primeira versão eu publico para a diretoria, e a gente define o acesso dos gerentes na segunda entrega.

## Pedido fora do escopo

**Henrique Vasconcelos** · 00:14:13
Agora o meu sonho, Mariana. Eu acordo às seis da manhã. Eu não vou abrir computador às seis da manhã. Eu queria mandar uma mensagem no WhatsApp, "quanto a gente faturou ontem?", e receber o número.

**Patrícia Lemos** · 00:14:24
E o robô ia responder qual faturamento, Henrique? *(risos)*

**Henrique Vasconcelos** · 00:14:27
O faturado!

**Mariana Rocha** · 00:14:29
*(risos)* Isso fica fora desta primeira entrega. Eu anoto como fase 2. Mas o que a gente está fazendo hoje é exatamente o que torna isso possível depois: se as definições estiverem escritas no modelo, um assistente no WhatsApp vai usar as mesmas regras do painel. Sem as definições, ele ia chutar.

**Henrique Vasconcelos** · 00:14:47
Tá. Fase 2. Mas não esquece.

## Prazo e próximos passos

**Henrique Vasconcelos** · 00:14:51
Prazo. A reunião do conselho é dia 12 de janeiro. Eu quero chegar lá com esse painel.

**Mariana Rocha** · 00:14:57
Eu mando o resumo das definições hoje à tarde. Na quarta à noite eu tenho uma primeira versão do modelo e das páginas para vocês olharem. Antes do Natal a gente ajusta, e em janeiro valida com o fechamento de dezembro.

**Patrícia Lemos** · 00:15:10
Para eu confiar no número, ele tem que bater com o meu fechamento. O Faturamento Faturado de 2025 fechou em R$ 4.237.874,85. Se o painel mostrar esse número, eu confio no resto.

**Mariana Rocha** · 00:15:21
Esse é o meu primeiro teste. Faturado de 2025 igual ao fechamento contábil. E o percentual de laudos no prazo eu confiro à mão em uma amostra antes de mostrar.

**Henrique Vasconcelos** · 00:15:31
Ótimo. Mariana, obrigado. Foi a primeira reunião de dados em dois anos em que ninguém brigou.

**Patrícia Lemos** · 00:15:37
Ainda. *(risos)* Obrigada, Mariana. Aguardo o resumo.

**Mariana Rocha** · 00:15:40
Obrigada aos dois. Até quarta.

*Reunião encerrada às 10h16.*
