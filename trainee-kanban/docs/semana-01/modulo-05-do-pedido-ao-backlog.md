---
titulo: "Do pedido do cliente ao backlog"
trilha: "kanban"
nivel: "intermediário"
tempo_estimado: "Leitura de 10 a 15 min; desafio: 45 a 60 min"
pre_requisitos: "[Módulo 02](modulo-02-scrum-papeis-eventos-artefatos.md) e [Módulo 04](modulo-04-unindo-scrum-e-kanban.md)"
autor: "Diretoria de Projetos — Pi Júnior UFMG"
revisor: "Diretoria de Projetos — Pi Júnior UFMG"
atualizado_em: "25/12/2026"
---

# Do pedido do cliente ao backlog

Ao final, você conduz uma conversa de levantamento de requisitos na ordem recomendada, escreve User Stories com critérios de aceite checadas pelo INVEST e prioriza um backlog com um Sprint Goal. Vem depois de [Scrum](modulo-02-scrum-papeis-eventos-artefatos.md) e [Unindo Scrum e Kanban](modulo-04-unindo-scrum-e-kanban.md); o próximo é o [exercício final: simulação Pijunópolis](modulo-06-simulacao-pijunopolis.md).

**Tempo:** cerca de 1h40 a 1h55, sem contar a nota e a entrega: 15 nesta página, 40 nas leituras indicadas e 45 a 60 no desafio.

## 1. O mapa

É o caminho entre o que o cliente diz e o que o time vai construir. Funciona como uma consulta médica: o paciente chega com um pedido ("preciso de um remédio"), mas o bom médico investiga a queixa e o contexto antes de receitar. Um **requisito** é uma necessidade do cliente que a solução precisa atender.

```mermaid
flowchart TB
    P[Pedido do cliente] --> R[Conversa<br/>de levantamento] --> U[User Stories<br/>com critério de aceite] --> I{Passa no<br/>INVEST?}
    I -- não --> U
    I -- sim --> B[Backlog priorizado<br/>pelo valor] --> G[Sprint Goal<br/>da 1ª sprint]
```

**A conversa, nesta ordem:**

1. O problema real, e não só o pedido literal.
2. A decisão que isso vai ajudar a tomar.
3. Como as coisas funcionam hoje.
4. As restrições: prazo, orçamento, quem usa.
5. Como o trabalho vai funcionar dali em diante: ciclos curtos, com feedback constante.

**User Story:** "Como [papel], quero [ação], para [benefício]". O foco é o valor para quem usa, não como a solução será construída. Toda story tem um ou mais **critérios de aceite**, condições claras e verificáveis; sem eles, "pronto" vira questão de opinião.

| Letra do INVEST | A story é... |
|---|---|
| I | Independente |
| N | Negociável |
| V | de Valor claro |
| E | Estimável |
| S | pequena (*Small*) |
| T | Testável |

!!! warning "Erro comum"
    Tarefa técnica disfarçada de story, como "Como desenvolvedor, quero programar o backend".

**Do backlog ao Sprint Goal:** ordene o **backlog** pelo valor que cada item entrega, pondo primeiro o que traz mais valor (principalmente com prazo apertado), e resuma a primeira sprint em uma frase, o **Sprint Goal**.

| Contexto | User Story | Critério de aceite |
|---|---|---|
| E-commerce | Como cliente de uma loja online, quero receber uma notificação quando meu pedido for despachado, para saber quando esperar a entrega. | O cliente recebe um e-mail em até 1 hora após o despacho. |
| Aplicativo bancário | Como usuário do aplicativo do banco, quero bloquear meu cartão pelo próprio app, para evitar fraude caso eu o perca. | O cartão é bloqueado em tempo real, sem precisar ligar para o banco. |
| Turismo | Como agente de turismo, quero ver a disponibilidade de hotéis organizada por faixa de preço, para negociar pacotes com mais agilidade. | O dashboard mostra pelo menos 3 faixas de preço configuráveis. |

!!! info "Na Pi Júnior"
    Em times pequenos e consultorias, o gerente de projetos costuma acumular SM e PO: quem conduz a reunião com o cliente é quem depois monta o backlog. No projeto final, o seu time faz uma reunião diagnóstica simulada, com alguém da empresa no papel do cliente, e depois escreve uma documentação técnica curta. O cenário do exercício final, um dashboard de disponibilidade de hotéis, ilustra esse tipo de projeto.

**Para começar** basta um editor de Markdown. Teste: escreva uma User Story sobre algo do seu dia a dia; ela deve descrever valor para quem usa, sem citar como será construída.

**Leia:** o formato e os exemplos em [User Stories, da Atlassian](https://www.atlassian.com/agile/project-management/user-stories) (15 min, em inglês); a origem e cada letra do INVEST em [INVEST in Good Stories, and SMART Tasks, de Bill Wake](https://xp123.com/articles/invest-in-good-stories-and-smart-tasks/) (15 min, em inglês); e os trechos sobre Product Backlog e Sprint Goal no [Guia do Scrum 2020](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-Portuguese-BR.pdf) (10 min).

### Autoteste

1. Transforme em User Story: o cliente disse "eu preciso saber quando alguém abandona o carrinho de compras no meu site".

    ??? success "Confira"
        Exemplo: "Como dono de e-commerce, quero ser notificado quando um cliente abandona o carrinho, para tentar recuperar a venda."

2. Escreva um critério de aceite para a story que você criou.

    ??? success "Confira"
        Exemplo: "O sistema envia um e-mail automático em até 1 hora após o abandono."

3. Liste duas perguntas que você faria antes de aceitar um pedido de funcionalidade, sem tentar adivinhar o que o cliente quis dizer.

    ??? success "Confira"
        Resposta livre. Bons exemplos: "que decisão isso vai ajudar a tomar?" e "como isso funciona hoje, sem essa funcionalidade?"

## 2. Desafio: a Padaria Pão & Cia

O dono de uma padaria fictícia, a Padaria Pão & Cia, mandou uma mensagem curta: "Preciso de um robô no WhatsApp que organize as encomendas de bolo". Você vai conduzir a reunião diagnóstica e montar o backlog. Entregue o preparo do projeto:

- um roteiro de reunião com pelo menos 6 perguntas, na ordem em que você as faria, cobrindo as cinco frentes da conversa: problema, decisão, situação atual, restrições e processo de trabalho;
- pelo menos 4 User Stories no formato Como / Quero / Para, cada uma com critério de aceite, e as suposições que você fez marcadas como "a confirmar";
- o backlog ordenado, com uma frase justificando a posição de cada item;
- o Sprint Goal em uma frase.

**Tempo sugerido:** 45 a 60 min. Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Antes de escrever qualquer história: o que o dono da padaria vai decidir ou fazer de diferente quando esse robô existir?

??? tip "Pista 2: um conceito útil"
    Use o INVEST como checklist de cada história, e o formato Como / Quero / Para.

??? tip "Pista 3: um ponto de atenção"
    "Como desenvolvedor, quero..." não é User Story. E perguntas que sugerem a resposta ("você quer um menu de opções, né?") escondem o problema real.

**Para quem terminar cedo:** simule a reunião com um colega da turma no papel do cliente, ajuste as histórias e registre o que mudou.

## 3. Pergunta de pesquisa

Como saber se uma User Story é pequena o bastante para caber em uma sprint, e o que fazer quando ela é grande demais? Numa sprint curta, histórias grandes demais fazem a sprint terminar sem nada entregue. Responda em 3 a 6 linhas na nota, com as fontes e, se puder, como testou na prática. Para buscar: *divisão de User Stories*, *épico*, *fatia vertical*.

## 4. Entrega

O preparo do projeto vai em `entregaveis/` e a nota em `docs/nota-m05.md`, dentro de `entregas/<seu-nome>/kanban/modulo-05/`. Branch, título do PR, modelo da nota e critérios de avaliação estão em [como entregar](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/). Um exemplo do que contar na nota: "escrevi uma story que descrevia a tecnologia, e não o valor; ela não passou no V do INVEST".

- [ ] As perguntas do roteiro cobrem problema, decisão, situação atual, restrições e processo de trabalho.
- [ ] Cada User Story descreve valor para quem usa, e não uma tarefa técnica.
- [ ] Cada critério de aceite pode ser verificado por outra pessoa sem perguntar ao autor.
- [ ] O Sprint Goal descreve um resultado, não uma lista de tarefas.
- [ ] O trabalho está em uma branch, com commits na convenção do time.

Links verificados em: 13/11/2026
