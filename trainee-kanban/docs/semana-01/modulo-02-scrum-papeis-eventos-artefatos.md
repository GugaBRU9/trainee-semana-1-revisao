---
titulo: "Scrum: papéis, eventos e artefatos"
trilha: "kanban"
nivel: "iniciante"
tempo_estimado: "Leitura de 10 min; desafio: 30 a 45 min"
pre_requisitos: "[Módulo 01: Fundamentos do Ágil](modulo-01-fundamentos-do-agil.md)"
autor: "Diretoria de Projetos — Pi Júnior UFMG"
revisor: "Diretoria de Projetos — Pi Júnior UFMG"
atualizado_em: "25/12/2026"
---

# Scrum: papéis, eventos e artefatos

Ao final, você distingue as três responsabilidades do Scrum, sabe quando acontece cada evento e diferencia os três artefatos. Vem depois de [Fundamentos do Ágil](modulo-01-fundamentos-do-agil.md) e prepara [Kanban na prática](modulo-03-kanban-na-pratica.md).

**Tempo:** cerca de 1h35 a 1h50, sem contar a nota e a entrega: 15 nesta página, 50 nas leituras indicadas e 30 a 45 no desafio.

## 1. O mapa

Scrum organiza o trabalho em ciclos curtos, as **sprints**. Pense numa cozinha: alguém decide o cardápio e a ordem dos pratos, alguém mantém a cozinha funcionando e os cozinheiros fazem os pratos.

| Responsabilidade | O que faz | Na cozinha |
|---|---|---|
| Product Owner (PO) | Decide *o quê* e em que ordem; cuida do Product Backlog | Quem monta o cardápio |
| Scrum Master (SM) | Cuida do *processo* e remove impedimentos; não é chefe | Quem mantém a cozinha funcionando |
| Developers | *Entregam* o incremento a cada sprint | Os cozinheiros |

A sprint dura **um mês ou menos** e contém os outros quatro eventos:

```mermaid
flowchart TB
    subgraph S[Sprint: um mês ou menos]
        direction TB
        P[Sprint Planning<br/>o que vamos fazer?] --> D[Daily Scrum<br/>15 min, todo dia]
        D --> R[Sprint Review<br/>o que entregamos?]
        R --> T[Retrospective<br/>como melhoramos?]
        T -. próxima sprint .-> P
    end
```

| Evento | Quando acontece | Para que serve |
|---|---|---|
| Sprint | O ciclo inteiro | Conter todos os outros eventos |
| Sprint Planning | Início da sprint | Definir o que será feito e o Sprint Goal |
| Daily Scrum | Todo dia, por 15 min | Alinhar o progresso e os bloqueios |
| Sprint Review | Fim da sprint | Mostrar o que foi entregue e coletar feedback |
| Sprint Retrospective | Depois da Review | Refletir sobre como melhorar o processo do time |

Cada artefato tem um compromisso que diz quando ele está bom:

| Artefato | O que é | Compromisso |
|---|---|---|
| Product Backlog | Tudo o que pode ser feito no produto, em ordem | Meta do Produto |
| Sprint Backlog | O que o time escolheu para esta sprint, e o plano | Meta da Sprint (Sprint Goal) |
| Incremento | O resultado utilizável entregue | Definição de Pronto |

!!! info "Na Pi Júnior"
    Em times pequenos, uma pessoa costuma acumular papéis: o gerente de projetos muitas vezes é PO e SM ao mesmo tempo. Não é o ideal segundo o guia, mas é comum. Esse é o cenário do exercício final e do projeto final.

**Leia:** as seções sobre o Time Scrum e os eventos no [Guia do Scrum 2020 (pt-BR)](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-Portuguese-BR.pdf), em cerca de 30 min. Para se testar, faça o [Scrum Open Assessment](https://www.scrum.org/open-assessments/scrum-open), em inglês e em cerca de 20 min, sem consultar nada.

### Autoteste

1. Quem decide *o quê* fazer, quem cuida do *processo* e quem entrega o incremento?

    ??? success "Confira"
        O PO decide o quê, o SM cuida do processo e os Developers entregam.

2. Complete: a reunião diária e rápida de alinhamento do time se chama ___.

    ??? success "Confira"
        Daily Scrum.

3. As prioridades mudam no meio de toda sprint e o time estoura o prazo. Que evento e que papel deveriam evitar isso?

    ??? success "Confira"
        Um Sprint Planning com o PO trazendo as prioridades já definidas, e o SM lembrando que mudar a sprint no meio é exceção.

4. Sem olhar o diagrama, desenhe numa folha uma sprint de duas semanas e marque os cinco eventos.

    ??? success "Confira"
        O Planning abre a sprint, há uma Daily por dia, e a Review e a Retrospective a fecham, nessa ordem. Um exemplo:

        | | Seg | Ter | Qua | Qui | Sex |
        |---|---|---|---|---|---|
        | Semana 1 | **Planning** | Daily | Daily | Daily | Daily |
        | Semana 2 | Daily | Daily | Daily | Daily | **Review** e **Retrospective** |

        A **sprint** é o quadro inteiro.

## 2. Desafio: o mapa da sprint

Um time de três pessoas da Pi Júnior vai construir um chatbot de atendimento em uma sprint de **uma semana**. Ninguém sabe ainda quem faz o quê nem quando o time fala com o cliente.

Entregue um mapa da sprint em Markdown, com tabela ou diagrama, que mostre:

- quem assume cada responsabilidade e, se alguém acumular papéis, qual é o risco;
- o dia e a duração de cada um dos cinco eventos, com a fonte da duração;
- o Sprint Goal em uma frase que descreva um resultado, não tarefas;
- em 3 a 5 linhas, o que o time faz se o cliente mudar a prioridade no meio da sprint: quem decide, quando e o que acontece com a sprint.

**Tempo sugerido:** 30 a 45 min. Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Trate cada evento como a resposta a uma pergunta: o que vamos fazer? Como estamos indo? O que entregamos? Como melhoramos?

??? tip "Pista 2: as durações"
    O Guia do Scrum dá a duração máxima de cada evento para uma sprint de um mês. Procure como elas encolhem numa sprint mais curta.

??? tip "Pista 3: um ponto de atenção"
    Quem acumula PO e SM pode entrar em conflito consigo mesmo: um lado cobra prazo, o outro protege o time.

**Para quem terminar cedo:** refaça o mapa para uma sprint de duas semanas e diga o que muda.

## 3. Pergunta de pesquisa

Por que o Scrum evita mudar o escopo no meio da sprint, e o que o time pode fazer quando surge uma urgência mesmo assim? Responda em 3 a 6 linhas na nota, com as fontes e, se puder, como você testou a resposta na prática. Para buscar: *Sprint Goal*, *cancelamento de sprint*, *refinamento do backlog*.

## 4. Entrega

O mapa vai em `entregaveis/` e a nota em `docs/nota-m02.md`, dentro de `entregas/<seu-nome>/kanban/modulo-02/`. Branch, título do PR, modelo da nota e critérios de avaliação estão em [como entregar](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/). Um exemplo do que contar na nota: "confundi a Review com a Retrospective; voltei à tabela: uma olha o produto, a outra olha o time".

- [ ] As três responsabilidades têm um responsável.
- [ ] Os cinco eventos têm dia, duração e fonte.
- [ ] O Sprint Goal é uma frase que descreve um resultado.
- [ ] A mudança de prioridade segue uma regra clara.
- [ ] O trabalho está em uma branch, com commits na convenção do time.

Links verificados em: 13/11/2026
