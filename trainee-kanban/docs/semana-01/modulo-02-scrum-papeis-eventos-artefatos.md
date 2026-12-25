---
titulo: "Scrum: papéis, eventos e artefatos"
trilha: "kanban"
nivel: "iniciante"
tempo_estimado: "Leitura de 15 a 20 min; desafio: 30 a 45 min"
pre_requisitos: "[Módulo 01: Fundamentos do Ágil](modulo-01-fundamentos-do-agil.md)"
autor: "Diretoria de Projetos — Pi Júnior UFMG"
revisor: "Diretoria de Projetos — Pi Júnior UFMG"
atualizado_em: "13/11/2026"
---

# Scrum: papéis, eventos e artefatos

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Distinguir as três responsabilidades do Scrum (Product Owner, Scrum Master e Time de Desenvolvimento).
- Descrever os cinco eventos do Scrum: quando acontecem e para que servem.
- Diferenciar Product Backlog, Sprint Backlog e Incremento.

---

## 1. Mapa do conceito

### O que é

Scrum é um framework que organiza o trabalho em ciclos curtos chamados **sprints**, com responsabilidades, reuniões e artefatos bem definidos. Pense numa cozinha de restaurante: alguém sabe o que os clientes querem pedir e em que ordem (Product Owner), alguém cuida para a cozinha funcionar sem atrapalho (Scrum Master) e os cozinheiros fazem os pratos (Time). Ao longo da semana há um combinado do que será servido, um alinhamento rápido todo dia e, no fim, uma prova do resultado e uma conversa sobre como melhorar.

### Por que importa na Pi Júnior

Em times pequenos e em consultorias, como nos projetos de chatbot e de dashboard, é comum uma mesma pessoa acumular papéis; o gerente de projetos que conduz a reunião com o cliente costuma ser também quem monta o backlog. No programa de trainee você vai viver isso no Projeto 2 (trilha de chatbots e agentes de IA), conduzindo uma sprint de uma semana.

### Como se conecta com o resto

- **Vem antes:** [Fundamentos do Ágil](modulo-01-fundamentos-do-agil.md).
- **Vem depois:** [Kanban na prática](modulo-03-kanban-na-pratica.md) e [Unindo Scrum e Kanban](modulo-04-unindo-scrum-e-kanban.md).

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|---|---|
| Product Owner (PO) | Representa o cliente e o negócio; decide o que fazer e em que ordem. |
| Scrum Master (SM) | Cuida do processo e remove impedimentos; não é “chefe” do time. |
| Time de Desenvolvimento | Quem executa o trabalho e entrega o incremento a cada sprint. |
| Sprint | Ciclo de trabalho de 1 a 4 semanas que contém todos os outros eventos. |
| Sprint Goal | Frase que resume o que a sprint deve alcançar. |
| Product Backlog | Lista viva de tudo o que pode vir a ser feito no produto, priorizada pelo PO. |
| Sprint Backlog | Recorte do backlog que o time se compromete a entregar na sprint. |
| Incremento | Resultado concreto e utilizável entregue ao final da sprint. |

---

## 2. Mínimo para começar

### O essencial

- **Três responsabilidades:** o PO decide *o quê*; o SM cuida do *processo*; o Time *entrega* o incremento.
- **Acúmulo de papéis:** em times pequenos é comum uma pessoa acumular papéis (ex.: gerente de projetos como SM e PO). Não é o ideal segundo o “manual”, mas é uma realidade comum, e será o cenário do exercício final.
- **Sprint e eventos:** a sprint é o “contêiner” dos outros quatro eventos, descritos na tabela abaixo.
- **Artefatos:** Product Backlog (tudo o que pode ser feito), Sprint Backlog (o que será feito nesta sprint) e Incremento (o que foi entregue).

| Evento | Quando acontece | Para que serve |
|--------|-----------------|----------------|
| Sprint | Ciclo de trabalho, geralmente de 1 a 4 semanas | “Contêiner” de todos os outros eventos |
| Sprint Planning | Início da sprint | Definir o que será feito e o Sprint Goal |
| Daily Scrum | Todo dia, cerca de 15 min | O time se alinha sobre progresso e bloqueios |
| Sprint Review | Fim da sprint | Mostrar o que foi entregue e coletar feedback |
| Sprint Retrospective | Fim da sprint, após a Review | O time reflete sobre como melhorar o próprio processo |

### Preparação do ambiente

Nada a instalar. Para este módulo bastam um editor de Markdown e papel e caneta.

**Como conferir que deu certo:** Em uma folha, desenhe uma sprint de duas semanas e marque onde acontece cada um dos cinco eventos. O resultado esperado é uma linha do tempo em que o Planning abre a sprint e a Review e a Retrospective a fecham, nessa ordem.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---|---|---|---|---|
| [Guia do Scrum 2020 (pt-BR)](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-Portuguese-BR.pdf) | documentação oficial | pt | 30 min | Seções sobre o Time Scrum e os eventos; observe como o guia descreve a finalidade de cada evento. |
| [Scrum Open Assessment](https://www.scrum.org/open-assessments/scrum-open) | exercício | en | 20 min | Faça o teste sem consultar nada e anote o que errou; use como autodiagnóstico antes do desafio. |

### Autoteste rápido

Tente responder antes de abrir as respostas.

1. **Associe cada papel à sua responsabilidade:** Product Owner, Scrum Master e Time de Desenvolvimento. Quem decide *o quê* fazer? Quem cuida do *processo*? Quem entrega o incremento?

    ??? success "Confira"
        O PO decide o quê; o SM cuida do processo; o Time entrega o incremento.

2. **Complete a lacuna:** a reunião diária e rápida de alinhamento do time se chama ___.

    ??? success "Confira"
        Daily Scrum.

3. **Cenário:** o time vive estourando o prazo da sprint porque as prioridades mudam no meio do caminho. Qual evento e qual papel deveriam ajudar a evitar isso?

    ??? success "Confira"
        Um Sprint Planning bem feito, com o PO trazendo as prioridades já definidas antes de a sprint começar, e o SM reforçando que mudanças no meio da sprint devem ser exceção, não regra.

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Meu ambiente está funcionando (verificação acima).
- [ ] Sei onde consultar a documentação oficial quando travar.

---

## 3. Desafio aberto

### Contexto

Um time de três pessoas da Pi Júnior vai construir um chatbot de atendimento para um cliente fictício, em uma sprint de uma semana, como no Projeto 2. Ninguém sabe ainda quem faz o quê nem quando o time conversa com o cliente.

### Enunciado

Entregue um “mapa da sprint”: um documento em Markdown (tabela ou diagrama) que mostre quem assume cada responsabilidade do Scrum, em que dia e com que duração acontece cada evento, qual é o Sprint Goal e o que o time faz se o cliente mudar a prioridade no meio da sprint.

### Requisitos e restrições

- As três responsabilidades atribuídas a nomes (podem ser fictícios); se alguém acumular papéis, o documento diz qual é o risco.
- Os cinco eventos aparecem com dia e duração aproximada, e a duração tem uma fonte citada.
- Sprint Goal em uma frase que não seja uma lista de tarefas.
- Um parágrafo de 3 a 5 linhas sobre o que acontece quando a prioridade muda no meio da sprint.
- A sprint dura uma semana, como as do Projeto 2.
- Tempo sugerido: 30 a 45 min.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"

    Trate cada evento como a resposta a uma pergunta: o que vamos fazer? Como estamos indo? O que entregamos? Como melhoramos?

??? tip "Pista 2: uma ferramenta ou conceito útil"

    O Guia do Scrum é a fonte oficial para as durações máximas (timeboxes) e para a finalidade de cada evento. Procure como elas se ajustam a sprints mais curtas.

??? tip "Pista 3: um ponto de atenção"

    Quem acumula PO e SM pode entrar em conflito (um cobra prazo, o outro protege o time). Além disso, um Sprint Goal que vira lista de tarefas deixa de orientar decisões.

### Critérios de pronto

O desafio está concluído quando:

- [ ] Cada uma das três responsabilidades tem um responsável.
- [ ] Os cinco eventos têm dia e duração, com a fonte da duração citada.
- [ ] O Sprint Goal é uma frase e descreve um resultado, não tarefas.
- [ ] A mudança de prioridade é tratada por uma regra: quem decide, quando e o que acontece com a sprint.
- [ ] O trabalho está em uma branch, com commits seguindo a convenção do time.

**Para quem terminar cedo:** Refaça o mapa para uma sprint de duas semanas e descreva o que muda.

---

## 4. Pergunta de pesquisa

### A pergunta

Por que o Scrum recomenda que o escopo da sprint não mude no meio do ciclo, e o que o time pode fazer quando surge uma demanda urgente mesmo assim?

### Por que essa pergunta

Projetos com cliente sempre têm urgências; saber como absorvê-las sem destruir o ritmo do time evita promessas que não podem ser cumpridas.

### Por onde começar (opcional)

- Palavras-chave para buscar: Sprint Goal, cancelamento de sprint, refinamento do backlog

### Como responder

Escreva de 3 a 6 linhas na sua nota (seção 5) contendo:

1. a resposta, com suas palavras;
2. as fontes consultadas (com link);
3. se possível, como você testou a resposta na prática.

---
## 5. Entregável documentado

### O que entregar

1. O resultado do desafio, dentro da subpasta `entregaveis/` (e/ou `src/`, quando houver código).
2. Uma **nota em Markdown** com o modelo abaixo, salva em `docs/nota-m02.md`.

**Onde entregar:** no seu **fork** deste repositório, dentro da pasta exclusiva `entregas/<seu-nome>/kanban/modulo-02/`, abrindo um **Pull Request** para a `main` com título no padrão `feat(kanban-m02): descrição curta`. A branch segue `feat/kanban-m02-<seu-nome>`.

Os artefatos da entrega são **criados por você** — não há arquivos prontos para baixar. Para a visão
geral do processo, veja [como entregar os módulos](../index.md#como-entregar-os-modulos).

### Estrutura de arquivos da sua entrega

```text
entregas/<seu-nome>/kanban/modulo-02/
├── docs/                      # Nota e documentação extra
│   └── nota-m02.md            # Nota em Markdown com a reflexão e respostas
├── src/                       # Código-fonte (só se o desafio tiver código)
│   └── main.py                # Script/Entrypoint principal
├── pyproject.toml             # Dependências com uv (só se houver código Python)
├── entregaveis/               # Artefatos textuais, diagnósticos, prints ou exports
│   └── .gitkeep
└── README.md                  # Apresentação da entrega e como reproduzir
```

### Observações

- Não altere nenhum arquivo fora de `entregas/<seu-nome>/`.
- Módulos sem código **não** criam `src/` nem `pyproject.toml`.
- Nunca crie uma pasta `.git` dentro da sua entrega.
- O `README.md` da sua entrega deve explicar **como reproduzir** o que foi feito (usando comandos `uv run ...` caso haja código Python).
- O `.gitkeep` serve apenas para o Git versionar pastas vazias; pode ser removido assim que você adicionar arquivos reais na pasta.
- Nomes de arquivos e pastas sempre em minúsculas, sem acentos e sem espaços (use hífen).

### Modelo da nota

````markdown
# [Nome do módulo]: nota de [Seu Nome]

## Contexto
O que eu precisava resolver, em 2 ou 3 frases.

## O que eu fiz
As decisões principais, na ordem em que aconteceram.
Inclua trechos de código ou comandos importantes em blocos com a linguagem indicada.

## O que deu errado e como resolvi
Pelo menos um erro, dúvida ou beco sem saída que encontrei, e como saí dele.

## Resposta à pergunta de pesquisa
Minha resposta, com minhas palavras.

**Fontes:**
- [Título da fonte](link)

## Como reproduzir
Passos para outra pessoa conseguir repetir meu resultado.

## Dúvidas que ficaram
O que ainda não está claro para mim.
````

### Diretrizes para a nota

- **Primeira pessoa e linguagem própria.** Não copie trechos de fontes; resuma e cite o link.
- **Curta:** de 1 a 2 páginas. Clareza vale mais que volume.
- **Mostre o processo**, incluindo erros: eles são a parte mais valiosa da nota.
- **Código em blocos** com a linguagem indicada (` ```python `, ` ```bash `).
- **Nada de segredos:** chaves de API, senhas e tokens nunca entram na nota nem no código.
- **Revise antes de enviar:** releia como se você fosse outra pessoa tentando reproduzir.

### Como a nota é avaliada

| Critério | Em desenvolvimento | Adequado | Excelente |
|----------|--------------------|----------|-----------|
| **Funciona** | O resultado não atende aos critérios de pronto | Atende aos critérios de pronto | Atende e trata casos especiais |
| **Entendimento** | Descreve *o que* fez | Explica *por que* fez | Compara alternativas e justifica a escolha |
| **Pesquisa** | Sem fontes ou fontes fracas | Fontes relevantes citadas | Fontes variadas, comparadas e testadas |
| **Documentação** | Difícil de reproduzir | Outra pessoa consegue reproduzir | Clara, organizada e com erros e aprendizados |
| **Autonomia** | Dependeu de ajuda para avançar | Pediu ajuda após tentar e registrar o que tentou | Resolveu sozinho e ajudou outros |

---

Links verificados em: 13/11/2026
