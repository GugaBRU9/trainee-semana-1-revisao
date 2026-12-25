---
titulo: "Exercício final: simulação Pijunópolis"
trilha: "kanban"
nivel: "intermediário"
tempo_estimado: "Leitura de 10 min; desafio: 60 a 90 min"
pre_requisitos: "Módulos 01 a 05 desta trilha"
autor: "Diretoria de Projetos — Pi Júnior UFMG"
revisor: "Diretoria de Projetos — Pi Júnior UFMG"
atualizado_em: "25/12/2026"
---

# Exercício final: simulação Pijunópolis

Ao final, você extrai User Stories fiéis à fala de uma cliente a partir da transcrição de uma reunião, prioriza um backlog justificando a ordem, define um Sprint Goal e monta o quadro da primeira sprint com uma Definition of Done para os itens de dashboard. Vem depois de todos os módulos anteriores, em especial [Do pedido do cliente ao backlog](modulo-05-do-pedido-ao-backlog.md); depois dele vem o projeto final.

**Tempo:** cerca de 1h10 a 1h40, sem contar a nota e a entrega: 10 nesta página e 60 a 90 no desafio.

## 1. O mapa

É um ensaio geral. Como num ensaio de teatro, os conceitos já foram estudados; aqui eles aparecem juntos pela primeira vez, com uma cliente "de mentira". Você percorre o caminho inteiro, da reunião à primeira sprint:

```mermaid
flowchart TB
    T[Transcrição<br/>da reunião] --> U[User Stories<br/>Como / Quero / Para] --> B[Backlog priorizado<br/>com justificativa] --> G[Sprint Goal] --> Q[Quadro da Sprint 1<br/>colunas, WIP, cartões] --> D[Definition of Done<br/>dos itens de dashboard]
```

| Peça | Onde rever |
|---|---|
| User Story e critério de aceite, checados pelo INVEST | [módulo 05](modulo-05-do-pedido-ao-backlog.md) |
| Priorização: o que destrava a decisão de negócio mais cedo vem primeiro, com a ordem justificada em uma frase | [módulo 05](modulo-05-do-pedido-ao-backlog.md) |
| Sprint Goal: uma frase com o resultado da primeira sprint | [módulo 05](modulo-05-do-pedido-ao-backlog.md) |
| Quadro: colunas por etapa do fluxo, limite de WIP e cartões | [módulos 03](modulo-03-kanban-na-pratica.md) e [04](modulo-04-unindo-scrum-e-kanban.md) |
| Definition of Done: critérios objetivos e verificáveis, que não se confundem com critério de aceite | [módulo 04](modulo-04-unindo-scrum-e-kanban.md) |

!!! info "Na Pi Júnior"
    No projeto final, você vai conduzir uma reunião diagnóstica simulada e executar uma sprint com Kanban. Pijunópolis, um dashboard de disponibilidade de hotéis alimentado por coleta de dados, é exatamente esse tipo de projeto.

**Para começar,** crie um projeto vazio no GitHub Projects para o quadro da Sprint 1, como no [passo a passo do módulo 03](modulo-03-kanban-na-pratica.md#2-monte-o-seu-quadro-no-github-projects). Ele deve abrir na visão Board e aceitar um cartão novo.

**Releia só o que precisar,** porque tudo aqui já apareceu nos módulos 03 a 05: os trechos sobre Product Backlog, Sprint Goal e Definição de Pronto no [Guia do Scrum 2020](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-Portuguese-BR.pdf) (15 min); o formato e os exemplos de [User Stories, da Atlassian](https://www.atlassian.com/agile/project-management/user-stories) (15 min, em inglês); como criar e organizar cartões no [Quickstart for Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/quickstart-for-projects) (20 min, em inglês); e, para entregar, a seção 4.2 (o ciclo do Pull Request) de [GitHub: Colaboração e Code Review, na Pi lib](https://pijunior-ufmg.github.io/pi-lib/tools/github/#42-o-fluxo-colaborativo-em-seis-passos).

## 2. Desafio: a agência da Helena

Você é a pessoa mais nova do time. O gerente de projetos, Marcos, teve a primeira reunião com uma nova cliente, Helena, dona de uma agência de turismo receptivo em **Pijunópolis**, uma cidade litorânea fictícia. Na reunião, Marcos atuou como Scrum Master e Product Owner. **A transcrição é a sua única fonte de informação.**

??? note "Transcrição da reunião (clique para abrir)"

    **Participantes:** Marcos (Gerente de Projetos, atuando como Scrum Master e Product Owner) e Helena (cliente, proprietária de uma agência de turismo receptivo em Pijunópolis)

    **Marcos:** Bom dia, Helena! Obrigado por reservar um tempo. Antes de começarmos a desenhar a solução, eu queria entender melhor o problema que você está tentando resolver. Pode me contar o que motivou esse pedido?

    **Helena:** Bom dia, Marcos! Aqui em Pijunópolis a gente tem mais de 40 hotéis e pousadas, e hoje eu preciso ligar ou mandar mensagem pra cada um pra saber quantos quartos estão disponíveis em determinada época do ano. É um trabalho manual enorme, e muitas vezes a informação já está desatualizada quando eu preciso decidir alguma coisa.

    **Marcos:** Entendi. E o que você faz com essa informação depois que consegue? Qual é a decisão que ela ajuda a tomar?

    **Helena:** Eu uso pra decidir pra quais hotéis eu direciono os grupos de turistas que trago pra cidade, principalmente na alta temporada. Se eu soubesse rápido quais hotéis têm vaga e a que preço, conseguiria negociar melhor e fechar pacotes mais rápido.

    **Marcos:** Perfeito, isso já ajuda bastante. Então o objetivo final não é só “ter os dados dos hotéis” — é conseguir tomar uma decisão de alocação e negociação mais rápido. Você imagina algum painel, alguma tela, onde bateria o olho e já veria isso?

    **Helena:** Isso, exatamente! Um dashboard. Eu queria ver, por exemplo, quantos hotéis têm disponibilidade numa faixa de datas, quais as faixas de preço e, se possível, ver isso organizado por região da cidade — porque a região perto da praia é bem diferente da região mais afastada.

    **Marcos:** Show. E hoje, de onde vem essa informação? Os hotéis têm algum sistema, uma planilha, ou é tudo por telefone mesmo?

    **Helena:** Depende muito. Os hotéis maiores têm sistema próprio, mas a maioria das pousadas menores só responde por WhatsApp ou telefone. Não tem padrão nenhum.

    **Marcos:** Isso é importante — significa que, no começo, provavelmente vamos precisar de uma forma manual ou semi-manual de coletar essa informação. Não dá pra prometer uma integração automática com todos os hotéis logo de cara.

    **Helena:** Faz sentido. Eu só preciso que comece a funcionar o quanto antes, mesmo que não seja perfeito. A temporada de verão começa em dois meses e meio.

    **Marcos:** Combinado. Nosso primeiro objetivo vai ser ter uma versão simples funcionando, e ir evoluindo. Só pra alinhar expectativa: vamos trabalhar em ciclos curtos, chamados sprints, de duas semanas. A cada duas semanas eu te mostro o que foi feito, você me dá feedback, e a gente ajusta o rumo.

    **Helena:** Gostei disso, prefiro ir vendo aos poucos mesmo.

    **Marcos:** Ótimo. Só mais algumas perguntas pra montar o plano de trabalho. Quantas pessoas do seu time vão usar esse dashboard?

    **Helena:** Só eu e minha sócia, por enquanto.

    **Marcos:** E teria algum limite de orçamento além do prazo da alta temporada que eu deveria saber?

    **Helena:** O orçamento é enxuto, então prefiro algo simples que funcione a algo bonito e caro. E o prazo mesmo é a alta temporada — dois meses e meio.

    **Marcos:** Entendido. Última pergunta: como você imagina que os dados de disponibilidade vão chegar até nós no dia a dia? Alguém vai digitar isso em algum lugar?

    **Helena:** Eu tinha pensado que talvez minha assistente pudesse ligar toda semana pros hotéis e preencher uma planilha ou formulário simples, e depois isso alimentasse o painel.

    **Marcos:** Perfeito, isso resolve o problema de coleta pro início do projeto. Vou organizar tudo isso em itens de trabalho. E já te aviso: nas próximas semanas você vai me ver perguntando bastante, porque quanto mais eu entender do seu negócio, melhor vai ficar o painel. Combinado?

    **Helena:** Combinado, pode contar comigo!

A partir da transcrição, entregue:

- User Stories no formato Como / Quero / Para, cada uma ligada a algo que a cliente disse;
- o backlog priorizado, com uma frase justificando a ordem;
- o Sprint Goal da primeira sprint, em uma frase com resultado verificável;
- a estrutura do quadro da Sprint 1, com pelo menos 4 colunas por etapa do fluxo, limite de WIP e pelo menos 4 cartões de exemplo distribuídos entre elas;
- uma Definition of Done para os itens de dashboard, com pelo menos 4 critérios que outra pessoa consiga verificar.

Não existe uma única resposta certa, mas o que você escreve deve refletir o que a cliente disse, e não o que você presumiu.

**Tempo sugerido:** 60 a 90 min. Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Releia a transcrição procurando as decisões que Helena precisa tomar e o que hoje a atrapalha.

??? tip "Pista 2: um conceito útil"
    Use o INVEST para checar as histórias e lembre que DoD e critério de aceite são coisas diferentes. Para ordenar, pergunte o que destrava o resto.

??? tip "Pista 3: um ponto de atenção"
    Use apenas o que a cliente disse. Releia a parte sobre como os dados chegarão no dia a dia, o orçamento e o prazo antes de ordenar o backlog.

**Para quem terminar cedo:** liste três perguntas que você faria a Helena na próxima reunião e que mudariam o backlog.

!!! warning "Gabarito"
    Depois de abrir o Pull Request com a sua entrega, peça ao mentor ou revisor o gabarito de referência para comparar com a sua solução.

## 3. Pergunta de pesquisa

Como priorizar um backlog quando o prazo é fixo e o orçamento é enxuto, e que critérios além do valor ajudam a decidir a ordem? Nos projetos reais da Pi Júnior, prazo e orçamento costumam ser fixos, e escolher bem o que entra primeiro decide se o cliente recebe algo útil a tempo. Responda em 3 a 6 linhas na nota, com as fontes e, se puder, como testou na prática. Para buscar: *MoSCoW*, *MVP*, *valor versus esforço*.

## 4. Entrega

As stories, o backlog, o Sprint Goal, o quadro e a DoD vão em `entregaveis/`, e a nota em `docs/nota-m06.md`, dentro de `entregas/<seu-nome>/kanban/modulo-06/`. Branch, título do PR, modelo da nota e critérios de avaliação estão em [como entregar](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/). Um exemplo do que contar na nota: "incluí no backlog algo que a cliente não pediu; procurei a fala na transcrição e não achei".

- [ ] Cada User Story pode ser ligada a um trecho da transcrição.
- [ ] A ordem do backlog está justificada e respeita o pedido explícito da cliente (simples e rápido).
- [ ] O Sprint Goal é uma frase com um resultado verificável.
- [ ] O quadro tem pelo menos 4 colunas e pelo menos 4 cartões.
- [ ] A DoD tem pelo menos 4 critérios que outra pessoa consegue verificar.
- [ ] O trabalho está em uma branch, com commits na convenção do time.

Links verificados em: 13/11/2026
