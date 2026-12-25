---
titulo: "Unindo Scrum e Kanban"
trilha: "kanban"
nivel: "iniciante"
tempo_estimado: "Leitura de 10 a 15 min; desafio: 40 a 60 min"
pre_requisitos: "[Módulo 02](modulo-02-scrum-papeis-eventos-artefatos.md) e [Módulo 03](modulo-03-kanban-na-pratica.md)"
autor: "Diretoria de Projetos — Pi Júnior UFMG"
revisor: "Diretoria de Projetos — Pi Júnior UFMG"
atualizado_em: "25/12/2026"
---

# Unindo Scrum e Kanban

Ao final, você descreve como um quadro Kanban funciona dentro de uma sprint, aplica as boas práticas de quem usa os dois juntos e diferencia Definition of Done de critério de aceite, escrevendo uma DoD verificável. Vem depois de [Scrum](modulo-02-scrum-papeis-eventos-artefatos.md) e [Kanban na prática](modulo-03-kanban-na-pratica.md); o próximo é [Do pedido do cliente ao backlog](modulo-05-do-pedido-ao-backlog.md).

**Tempo:** cerca de 1h20 a 1h40, sem contar a nota e a entrega: 15 nesta página, 25 nas leituras indicadas e 40 a 60 no desafio.

## 1. O mapa

Usar Scrum e Kanban juntos (o **Scrumban**) é ter **um quadro Kanban por sprint**: as colunas são as etapas do fluxo e os cartões são os itens do **Sprint Backlog**, aquilo que o time escolheu para a sprint. Um item só chega em Concluído quando cumpre a **Definition of Done (DoD)**, o combinado do time sobre o que é "pronto", e não só "codado". Na cozinha, é a diferença entre "o prato foi cozido" e "o prato foi temperado, provado e está na bancada": sem esse combinado, cada pessoa tem uma ideia diferente de terminado.

```mermaid
flowchart TB
    subgraph S[Uma sprint]
        direction TB
        B[Backlog da Sprint] --> F[Fazendo<br/>WIP: 2] --> V[Em Validação] --> D{Cumpre a DoD?}
        D -- sim --> C[Concluído]
        D -- não --> F
    end
```

Um quadro no meio de uma sprint, no GitHub Projects:

| Backlog da Sprint | Fazendo (WIP: 2) | Em Validação | Concluído |
|---|---|---|---|
| Configurar ambiente | Criar formulário de coleta | Modelar estrutura de dados | Levantar requisitos com cliente |
| Documentar API | Ajustar layout do dashboard | | |

**Boas práticas:** atualizar o quadro na Daily; respeitar o limite de WIP; escrever cartões claros, com critério de aceite; mover em vez de acumular.

| | Definition of Done | Critério de aceite |
|---|---|---|
| Vale para | **Todos** os itens do time | **Uma única** User Story |
| Exemplo | "Revisado por outra pessoa, testes passando, na branch principal" | "O sistema envia um e-mail em até 1 hora" |

A DoD é combinada pelo time e pelo Scrum Master no início do projeto, e pode evoluir.

Três exemplos de DoD, em contextos diferentes:

| Contexto | Exemplo de DoD |
|---|---|
| Desenvolvimento de software | Código revisado por outra pessoa do time, testes automatizados passando, sem bugs críticos conhecidos, disponível na branch principal |
| Design de uma tela | Protótipo aprovado pelo PO, testado em pelo menos dois tamanhos de tela, seguindo o guia visual da marca |
| Tratamento de dados | Dados conferidos com a fonte original, sem duplicidade, atualizados na última semana, carregando no dashboard sem erro |

!!! info "Na Pi Júnior"
    No projeto final, o seu time conduz uma sprint com Kanban. A avaliação técnica olha se o código é legível e reprodutível (README, `pyproject.toml`/`uv.lock`, Docker), e a revisão dos Pull Requests só faz sentido se o time combinou antes o que é "pronto".

**No GitHub Projects**, reaproveite o quadro do [módulo 03](modulo-03-kanban-na-pratica.md#2-monte-o-seu-quadro-no-github-projects); se ainda não o criou, volte lá. O critério de aceite fica na descrição do cartão, e a DoD pode ficar no README do projeto:

![Painel de um cartão aberto, com a descrição em edição mostrando um critério de aceite em lista de tarefas e o campo Status](../assets/kanban/kanban-13-criterio-de-aceite.png)

![Configurações do projeto com a caixa README marcada](../assets/kanban/kanban-14-readme-do-projeto.png)

**Leia:** no [Guia do Scrum 2020](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-Portuguese-BR.pdf), o trecho sobre os compromissos dos artefatos, em especial a Definição de Pronto (15 min); [What is a Definition of Done?, da Scrum.org](https://www.scrum.org/resources/what-definition-done), para comparar com os exemplos acima (10 min, em inglês). **Só se precisar rever** como mover e descrever cartões, volte aos prints do módulo 03 ou ao [Quickstart for Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/quickstart-for-projects) (20 min, em inglês).

### Autoteste

1. Escreva uma Definition of Done para a tarefa "Criar formulário de cadastro de cliente".

    ??? success "Confira"
        Resposta livre. Compare com os exemplos de DoD; o importante é ter critérios objetivos e verificáveis.

2. A coluna "Fazendo" tem WIP 2 e já tem 2 cartões. Chega uma tarefa urgente. O que fazer?

    ??? success "Confira"
        Terminar ou pausar formalmente algo em andamento antes de puxar a nova tarefa, ou negociar a prioridade com o time; nunca simplesmente ignorar o limite.

3. Verdadeiro ou falso: a Definition of Done pode variar de pessoa para pessoa no mesmo time.

    ??? success "Confira"
        Falso. A DoD é combinada pelo time inteiro e vale igual para todos.

## 2. Desafio: a Sprint 1 de um chatbot

No projeto final, seu time vai conduzir uma sprint com Kanban para entregar uma solução. Antes de começar, o time precisa de um quadro e de um combinado sobre o que é "pronto". O time deste desafio é fictício, de 3 pessoas, e a sprint dura uma semana.

Monte, no GitHub Projects, o quadro da Sprint 1 de um chatbot de perguntas frequentes para um cliente fictício, e simule a chegada de uma tarefa urgente com a coluna "Fazendo" cheia. Entregue:

- o quadro, com pelo menos 4 colunas que representem etapas do fluxo e WIP declarado onde fizer sentido;
- pelo menos 6 cartões com título claro e verificável, sendo pelo menos 2 com critério de aceite específico;
- a Definition of Done do time, com pelo menos 4 critérios que outra pessoa consiga verificar sem perguntar ao autor, registrada no README ou na nota;
- um registro curto de antes e depois mostrando como o quadro absorveu a tarefa urgente: o que saiu, parou ou foi negociado para respeitar o WIP.

**Tempo sugerido:** 40 a 60 min. Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    O que precisa ser verdade para eu mostrar este item ao cliente sem constrangimento?

??? tip "Pista 2: um conceito útil"
    DoD e critério de aceite respondem a perguntas diferentes: um vale para todos os itens, o outro só para um.

??? tip "Pista 3: um ponto de atenção"
    "Código de qualidade" não é um critério verificável: outra pessoa precisa conseguir dizer sim ou não. E a urgência negocia com o WIP; não o ignora.

**Para quem terminar cedo:** acrescente uma coluna Bloqueado e escreva a regra do time para cartões bloqueados por mais de um dia.

## 3. Pergunta de pesquisa

Como um time decide o que entra na sua Definition of Done, e o que muda quando ela é rígida ou frouxa demais? No projeto final, o time precisa combinar o "pronto" antes do primeiro Pull Request: uma DoD mal calibrada trava a sprint ou gera retrabalho na revisão. Responda em 3 a 6 linhas na nota, com as fontes e, se puder, como testou na prática. Para buscar: *Definition of Done*, *dívida técnica*, *retrospectiva*.

## 4. Entrega

O registro do quadro vai em `entregaveis/` e a nota em `docs/nota-m04.md`, dentro de `entregas/<seu-nome>/kanban/modulo-04/`. Branch, título do PR, modelo da nota e critérios de avaliação estão em [como entregar](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/). Um exemplo do que contar na nota: "escrevi uma DoD que ninguém conseguiria conferir: 'ficar bom'; tentei aplicá-la a um cartão e não soube responder sim ou não".

- [ ] Cada coluna do quadro representa uma etapa do fluxo.
- [ ] A DoD tem pelo menos 4 critérios que outra pessoa consegue verificar sem perguntar ao autor.
- [ ] Pelo menos 2 cartões trazem critério de aceite específico.
- [ ] O registro da tarefa urgente mostra o que saiu, parou ou foi negociado para respeitar o WIP.
- [ ] O trabalho está em uma branch, com commits na convenção do time.

Links verificados em: 13/11/2026
