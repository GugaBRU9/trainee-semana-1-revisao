---
titulo: "Fundamentos do Ágil"
trilha: "kanban"
nivel: "iniciante"
tempo_estimado: "Leitura de 10 a 15 min; desafio: 30 a 45 min"
pre_requisitos: "nenhum para ler e fazer o desafio; para entregar, as trilhas de Git e de GitHub"
autor: "Diretoria de Projetos — Pi Júnior UFMG"
revisor: "Diretoria de Projetos — Pi Júnior UFMG"
atualizado_em: "25/12/2026"
---

# Fundamentos do Ágil

Ao final, você explica com suas palavras o problema que o Ágil resolve em relação à cascata, resume os quatro valores do Manifesto Ágil (e a regra de que o lado direito não é descartado) e situa o Scrum como o jeito de pôr o Ágil em prática. É o primeiro módulo da trilha; o próximo é [Scrum: papéis, eventos e artefatos](modulo-02-scrum-papeis-eventos-artefatos.md).

**Tempo:** cerca de 1h15 a 1h30, sem contar a nota e a entrega: 15 nesta página, 30 nas leituras indicadas e 30 a 45 no desafio.

## 1. O mapa

Ágil é conduzir um projeto em pedaços pequenos e frequentes, recolhendo feedback de verdade e ajustando o rumo, em vez de planejar tudo de uma vez e só mostrar o resultado no fim. É a diferença entre entregar a casa inteira no último dia e entregar um cômodo por vez, perguntando ao morador se está como ele imaginou.

```mermaid
flowchart TB
    subgraph C[Cascata: o cliente vê só no fim]
        direction TB
        c1[Requisitos] --> c2[Projeto] --> c3[Construção] --> c4[Testes] --> c5[Entrega<br/>primeiro feedback]
    end
    subgraph A[Ágil: feedback a cada entrega]
        direction TB
        a1[Planejar um pedaço] --> a2[Entregar algo<br/>que funciona] --> a3[Feedback<br/>do cliente] --> a4[Ajustar o rumo]
        a4 --> a1
    end
```

| Termo | O que é |
|---|---|
| Cascata (*waterfall*) | Planeja-se tudo no início e executa-se em fases fixas, e o cliente só vê o resultado no final. Funciona com requisitos estáveis; quando eles mudam no meio do caminho, descobrir isso tarde sai caro. |
| Ágil | Uma filosofia, um conjunto de valores: entregas pequenas e frequentes, feedback real e ajuste constante. |
| Feedback | O retorno de quem usa ou paga pelo produto, que orienta o próximo passo. |
| Manifesto Ágil | O documento de 2001 que resume essa mudança de mentalidade em quatro valores (abaixo). |
| Scrum | O framework mais usado para praticar o Ágil, com ciclos curtos, papéis, reuniões e artefatos. É o assunto do próximo módulo. |

**Os quatro valores do Manifesto (2001):** o lado esquerdo vale mais que o direito.

| Valorizamos mais | do que |
|---|---|
| Pessoas e interações | processos e ferramentas |
| Software funcionando | documentação extensa |
| Colaboração com o cliente | negociação de contrato |
| Responder a mudanças | seguir um plano |

!!! tip "Regra de leitura"
    O lado direito não é descartado. Ele só vale menos que o esquerdo quando os dois entram em conflito.

!!! info "Na Pi Júnior"
    Os clientes da Pi Júnior (chatbots, dashboards, scraping e agentes de IA) costumam entender o que querem só quando veem algo funcionando, e descobrir isso no final sai caro. O próprio trainee segue essa lógica: quadro Kanban semanal na turma e, no projeto final, uma sprint com cliente fictício.

**Leia:** os quatro valores e a frase final do [Manifesto Ágil](https://agilemanifesto.org/iso/ptbr/manifesto.html) (5 min, em português; a página deve abrir com os quatro valores no topo); 3 dos 12 [princípios](https://agilemanifesto.org/iso/ptbr/principles.html) que mais se ligam ao desafio (10 min); e a parte sobre princípios no [Manifesto Ágil da Atlassian](https://www.atlassian.com/br/agile/manifesto), para comparar com a sua leitura (15 min). Para relembrar o caminho da entrega, veja a seção 4.2 (fluxo em seis passos) de [GitHub: Colaboração e Code Review, na Pi lib](https://pijunior-ufmg.github.io/pi-lib/tools/github/#42-o-fluxo-colaborativo-em-seis-passos).

### Autoteste

1. Verdadeiro ou falso: na cascata, o cliente só vê o resultado no final do projeto.

    ??? success "Confira"
        Verdadeiro.

2. Complete: um dos valores do Manifesto é priorizar ___ funcionando em vez de documentação extensa.

    ??? success "Confira"
        Software.

3. Pense em um projeto que você viveu (trabalho, faculdade, hobby). Ele foi mais cascata ou mais ágil? O que mudaria se fosse ao contrário?

    ??? success "Confira"
        Resposta livre. O importante é ver se houve uma entrega única no final (cascata) ou entregas e ajustes ao longo do caminho (ágil).

## 2. Desafio: diagnóstico de um projeto seu

Antes de aceitar um projeto, o gerente da Pi Júnior avalia se a forma de trabalhar combina com o pedido. Para treinar esse olhar, analise um projeto real que você viveu, como se fizesse um diagnóstico para um colega.

Entregue, em uma página de Markdown (nenhuma ferramenta é obrigatória):

- se o projeto foi mais cascata ou mais ágil, com pelo menos duas evidências concretas, e não impressões gerais;
- quando aconteceu o primeiro feedback real e o que ele mudou, ou teria mudado;
- uma versão alternativa do cronograma em que o primeiro feedback chegue mais cedo, com pelo menos duas entregas intermediárias, cada uma seguida de um ponto de feedback;
- pelo menos dois valores do Manifesto usados como argumento, sem tratar planejamento ou documentação como algo a descartar.

**Tempo sugerido:** 30 a 45 min. Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Quando, pela primeira vez, alguém que usaria o resultado viu algo funcionando? Quanto tempo depois do início foi isso?

??? tip "Pista 2: uma lente útil"
    Para cada um dos quatro valores, procure um fato do projeto que mostre se ele foi respeitado ou ignorado.

??? tip "Pista 3: um ponto de atenção"
    Ágil não significa "sem planejamento" nem "sem documentação". Releia a regra de leitura antes de justificar as mudanças.

**Para quem terminar cedo:** repita o diagnóstico para o projeto de um colega da turma e compare as conclusões.

## 3. Pergunta de pesquisa

Em que situações a cascata ainda é uma escolha defensável, e que sinais mostram que um projeto precisa de uma abordagem ágil? Ao receber um pedido, você vai precisar defender essa decisão com argumentos, e não por hábito. Responda em 3 a 6 linhas na nota, com as fontes e, se puder, como testou a resposta na prática. Para buscar: *requisitos estáveis*, *custo de mudança*, *incerteza em projetos*.

## 4. Entrega

O diagnóstico vai em `entregaveis/` e a nota em `docs/nota-m01.md`, dentro de `entregas/<seu-nome>/kanban/modulo-01/`. Branch, título do PR, modelo da nota e critérios de avaliação estão em [como entregar](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/). Um exemplo do que contar na nota: "classifiquei o meu projeto como ágil só porque era rápido; reli os valores: ninguém deu feedback antes do fim".

- [ ] O diagnóstico diz, com evidências, se o projeto foi mais cascata ou mais ágil.
- [ ] O momento do primeiro feedback real está identificado.
- [ ] A versão alternativa tem pelo menos duas entregas intermediárias, cada uma com ponto de feedback.
- [ ] Nenhum argumento trata planejamento ou documentação como algo a descartar.
- [ ] O trabalho está em uma branch, com commits na convenção do time.

Links verificados em: 13/11/2026
