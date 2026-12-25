---
titulo: "Kanban na prática"
trilha: "kanban"
nivel: "iniciante"
tempo_estimado: "Leitura de 10 a 15 min; desafio: 40 a 60 min"
pre_requisitos: "[Módulo 01: Fundamentos do Ágil](modulo-01-fundamentos-do-agil.md); conta no GitHub"
autor: "Diretoria de Projetos — Pi Júnior UFMG"
revisor: "Diretoria de Projetos — Pi Júnior UFMG"
atualizado_em: "25/12/2026"
---

# Kanban na prática

Ao final, você explica a origem do Kanban e seus três princípios, monta um quadro com colunas por etapa e limite de trabalho em andamento (WIP) e compara Scrum e Kanban, entendendo por que muitos times usam os dois. Vem depois de [Fundamentos do Ágil](modulo-01-fundamentos-do-agil.md) e, para o contraste, de [Scrum](modulo-02-scrum-papeis-eventos-artefatos.md); o próximo é [Unindo Scrum e Kanban](modulo-04-unindo-scrum-e-kanban.md).

**Tempo:** cerca de 1h40 a 2 h, sem contar a nota e a entrega: 15 nesta página, 45 nas leituras indicadas e 40 a 60 no desafio.

## 1. O mapa

Kanban é um método para **visualizar e controlar o fluxo** de qualquer trabalho. Nasceu no sistema de produção da Toyota, como forma visual de evitar sobrecarga. Pense num cozinheiro com dez panelas no fogo: nada fica pronto. O Kanban faz o contrário: põe o trabalho à vista e limita quantas coisas estão em andamento, para **terminar antes de começar**. Diferente do Scrum, ele não tem sprints, papéis fixos nem reuniões obrigatórias.

| Princípio | O que significa |
|---|---|
| Visualizar o trabalho | Cada tarefa vira um **cartão** num **quadro**, um conjunto de colunas que são as etapas do fluxo. Todo mundo vê o que está sendo feito. |
| Limitar o WIP | Cada coluna tem um número máximo de cartões ao mesmo tempo (*work in progress*), para ninguém começar tudo e não terminar nada. |
| Gerenciar o fluxo | Os cartões andam de forma constante, da esquerda para a direita, sem **gargalos** (pontos onde eles se acumulam). Idealmente, um cartão nunca volta. |

Um quadro simples:

| A Fazer | Fazendo (WIP: 2) | Em Revisão | Concluído |
|---|---|---|---|
| Card D | Card B | Card C | Card A |
| Card E | | | |

Scrum x Kanban:

| | Scrum | Kanban |
|---|---|---|
| Ciclo | Sprints fixas | Fluxo contínuo |
| Papéis | PO, SM e Developers | Não define papéis fixos |
| Mudança no meio do ciclo | Evitada durante a sprint | Pode entrar a qualquer momento, respeitando o WIP |
| Ferramenta central | Backlog e reuniões | Quadro visual |

Os dois combinam: o Scrum dá o *ritmo* das entregas e o Kanban mostra o *fluxo* dentro de cada sprint. A combinação se chama **Scrumban**, assunto do próximo módulo.

!!! info "Na Pi Júnior"
    A turma usa um quadro no GitHub Projects com as colunas Backlog, Em andamento, Bloqueado, Em revisão e Concluído, e limite de 2 cartões em andamento por pessoa. O quadro é planejado na segunda e revisto na retrospectiva de sexta; um cartão bloqueado por mais de um dia entra na pauta da mentoria. O mesmo quadro é usado no projeto final. Fica assim:

    ![Quadro de exemplo com as cinco colunas da turma, a coluna Em andamento com 2 de 2 cartões e um cartão em Bloqueado](../assets/kanban/kanban-12-quadro-exemplo.png)

**Leia:** a seção 1, "Gestão de Tarefas e Revisão de Código", de [GitHub: Colaboração e Code Review na Pi lib](https://pijunior-ufmg.github.io/pi-lib/tools/github/); as práticas centrais do [Kanban Guide](https://kanbanguides.org/) (30 min; confira no site se há versão em português); e a parte sobre quadros e limites de WIP em [O que é Kanban, da Atlassian](https://www.atlassian.com/agile/kanban) (15 min, em inglês). O passo a passo oficial do GitHub está no [Quickstart for Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/quickstart-for-projects) (20 min, em inglês); os prints abaixo mostram o mesmo caminho.

## 2. Monte o seu quadro no GitHub Projects

Você vai usar este quadro no desafio e, depois, na turma. Se já criou um na trilha de GitHub, reaproveite-o e comece por **Ajustar as colunas**.

**Criar o projeto**

![Perfil do GitHub com a aba Projects marcada como passo 1 e o botão New project como passo 2](../assets/kanban/kanban-01-novo-projeto.png)

![Janela Create project com a opção Board, em Start from scratch, marcada](../assets/kanban/kanban-02-modelo-board.png)

![Formulário do novo board: nome do projeto, caixa de importar itens desmarcada e botão Create project](../assets/kanban/kanban-03-criar-projeto.png)

**Ajustar as colunas.** O quadro começa com Todo, In Progress e Done. Renomeie e crie as que o seu fluxo precisa.

![Menu de uma coluna aberto pelos três pontos, com Edit details marcado](../assets/kanban/kanban-04-menu-coluna.png)

![Janela Edit option com o nome da coluna, a descrição e o botão Save marcados](../assets/kanban/kanban-05-editar-coluna.png)

![Botão + à direita da última coluna e a opção New column](../assets/kanban/kanban-06-nova-coluna.png)

**Definir o limite de WIP**

![Menu da coluna Em andamento com a opção Set limit marcada](../assets/kanban/kanban-07-definir-limite.png)

![Janela Set column limit com o valor 2 e o botão Save](../assets/kanban/kanban-08-limite-2.png)

![Cabeçalho da coluna Em andamento mostrando 0 / 2](../assets/kanban/kanban-09-limite-no-cabecalho.png)

**Criar e mover cartões**

![Botão + da coluna Backlog, a caixa de título no rodapé e a opção Create a draft](../assets/kanban/kanban-10-novo-cartao.png)

!!! warning "Enter ou Ctrl + Enter"
    Só Enter abre a criação de uma *issue* em um repositório seu. Para um cartão simples do quadro, use **Ctrl + Enter** (Create a draft).

![Menu de um cartão com a opção Move to column marcada](../assets/kanban/kanban-11-mover-cartao.png)

**Como conferir que deu certo:** o quadro abre na visão Board com as suas colunas, e você consegue criar um cartão e levá-lo de uma coluna para outra.

### Autoteste

1. Um cartão está há 10 dias parado em "Fazendo", uma coluna com WIP 2, e já há outros 2 cartões lá. O que provavelmente está errado?

    ??? success "Confira"
        O WIP está sendo ignorado: o time começou mais tarefas do que consegue terminar ao mesmo tempo.

2. Monte um quadro de 4 colunas para as suas tarefas pessoais desta semana. Quais seriam as colunas?

    ??? success "Confira"
        Não existe resposta única; um exemplo comum é A Fazer / Fazendo / Aguardando Aprovação / Feito.

3. Verdadeiro ou falso: Scrum e Kanban não podem ser usados juntos.

    ??? success "Confira"
        Falso. A combinação dos dois se chama Scrumban.

## 3. Desafio: o seu quadro da semana

Para a turma funcionar, cada pessoa precisa organizar o próprio trabalho sem se sobrecarregar. Antes de usar o quadro da turma, monte e teste o seu.

Entregue um quadro no GitHub Projects com as suas tarefas **reais** da próxima semana, e um registro dos momentos em que os cartões andaram:

- pelo menos 4 colunas que representem etapas do fluxo, e não pessoas nem prioridades;
- pelo menos 8 cartões com título claro, que outra pessoa consiga dizer se estão prontos ou não;
- um limite de WIP declarado no quadro, e a sua conclusão: a ferramenta impõe o limite sozinha, ou ele depende de acordo do time?
- capturas de tela ou uma tabela de pelo menos 3 momentos de movimentação, sem estourar o WIP;
- uma leitura curta de onde apareceu o gargalo ou o cartão parado, e por quê.

**Tempo sugerido:** 40 a 60 min. Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Antes de desenhar colunas, pergunte: por quais etapas as minhas tarefas passam, desde que surgem até serem entregues?

??? tip "Pista 2: um conceito útil"
    O WIP é um limite por coluna, e não uma meta de quantas tarefas fazer. Veja como os exemplos dos materiais o aplicam.

??? tip "Pista 3: um ponto de atenção"
    Um cartão que não anda há dias é sinal a investigar, não decoração.

**Para quem terminar cedo:** acrescente uma coluna Bloqueado e a regra de que cartão bloqueado por mais de um dia vira pauta com o mentor.

## 4. Pergunta de pesquisa

Como se escolhe o limite de WIP de uma coluna, e o que acontece com o fluxo quando ele é alto ou baixo demais? Saber isso evita, no quadro da turma e nos projetos, tanto a sobrecarga quanto o time parado esperando uma etapa. Responda em 3 a 6 linhas na nota, com as fontes e, se puder, como testou na prática. Para buscar: *Lei de Little*, *tempo de ciclo*, *WIP limit*.

## 5. Entrega

O registro do quadro vai em `entregaveis/` e a nota em `docs/nota-m03.md`, dentro de `entregas/<seu-nome>/kanban/modulo-03/`. Branch, título do PR, modelo da nota e critérios de avaliação estão em [como entregar](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/). Um exemplo do que contar na nota: "o meu quadro abriu cheio de itens que eu não criei; deixei marcada a opção de importar do repositório".

- [ ] As colunas têm nomes que representam etapas do fluxo.
- [ ] O limite de WIP está declarado, e nenhum momento registrado o ultrapassa.
- [ ] Os cartões são tarefas que outra pessoa consegue dizer se estão prontas.
- [ ] A leitura do gargalo aponta um cartão ou uma coluna concretos.
- [ ] O trabalho está em uma branch, com commits na convenção do time.

Links verificados em: 13/11/2026
