# Pi Júnior | Trainee de Projetos 2027

**Explore. Investigue. Construa.**

Boas-vindas ao **Trainee de Projetos da Pi Júnior**, empresa júnior do Instituto de Ciências Exatas da Universidade Federal de Minas Gerais (UFMG).

Aqui ficam as trilhas, os desafios e os projetos da sua formação em engenharia de software, dados e inteligência artificial. Mais do que ensinar ferramentas, queremos formar pessoas que investigam problemas, aprendem com autonomia e constroem soluções.

> Não esperamos que você saiba tudo. Esperamos que tenha curiosidade para descobrir.

**Acabou de chegar?** Faça o [nivelamento inicial](#nivelamento-inicial), leia [como entregar](#como-entregar) e comece pela trilha de **Git**, a primeira da [jornada](#nossa-jornada).

**Tem uma dúvida, ideia ou reclamação?** Use o [fórum da turma](https://github.com/orgs/Pijunior-TRAINEE/discussions). Veja [como participar](#fórum-da-turma).

---

## Nivelamento inicial

Antes da primeira trilha, prepare seu computador com os guias da [**Pi lib**](https://pijunior-ufmg.github.io/pi-lib/), a base de conhecimento da Pi Júnior. Você vai voltar a ela durante todo o programa.

> [!IMPORTANT]
> **No Windows, o uso do WSL é obrigatório.** Ele instala um Linux (Ubuntu) dentro do Windows, para que toda a turma trabalhe no mesmo ambiente.
>
> - Comece pela etapa 1 e rode os comandos das etapas seguintes **no terminal do Ubuntu**, não no PowerShell.
> - Nos guias, siga sempre as instruções de **Linux**. A exceção é o VS Code, que é instalado no Windows.
> - Guarde seus projetos em `~/projetos`, dentro do Ubuntu.
>
> Em Linux ou macOS, pule a etapa 1.

**Comece pelo [guia visual de instalação](https://pijunior-ufmg.github.io/pi-lib/tools/instalacao-visual/).** Ele mostra as oito etapas em uma página só, com os comandos para copiar e um print por passo. A tabela serve para conferir e traz o guia completo de cada etapa, para quando algo der errado ou você quiser entender melhor.

Siga a ordem. Se já domina uma etapa, confira apenas a última coluna.

| Etapa | Guia | Pronto quando |
|---|---|---|
| 1 | [WSL](https://pijunior-ufmg.github.io/pi-lib/tools/wsl-windows/) (obrigatório no Windows) | No PowerShell, `wsl --list --verbose` mostra o Ubuntu na versão 2 |
| 2 | [Terminal](https://pijunior-ufmg.github.io/pi-lib/tools/terminal-bash/), até a seção 4.2 | Você cria, move e encontra pastas sem usar o mouse |
| 3 | VS Code: seção 7 do [guia de WSL](https://pijunior-ufmg.github.io/pi-lib/tools/wsl-windows/) no Windows, ou [instalação oficial](https://code.visualstudio.com/docs/setup/setup-overview) nos demais | `code .` abre a pasta atual |
| 4 | [Git](https://pijunior-ufmg.github.io/pi-lib/tools/git/) | `git config --list` mostra seu nome e seu e-mail |
| 5 | [Conectar ao GitHub](https://pijunior-ufmg.github.io/pi-lib/tools/conexao-HTTPS-vs-SSH/) com chave SSH | `ssh -T git@github.com` responde com o seu usuário |
| 6 | **Primeiro Pull Request** no [pi-treino](https://github.com/Pijunior-TRAINEE/pi-treino) | Seu PR aparece como **Merged** |
| 7 | [Python com uv](https://pijunior-ufmg.github.io/pi-lib/tools/python-uv/), seções 5 a 7 | `uv --version` mostra a versão instalada |
| 8 | [Docker](https://pijunior-ufmg.github.io/pi-lib/tools/docker/) e [instalação no Ubuntu](https://docs.docker.com/engine/install/ubuntu/) (no macOS, use o [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/)) | `docker run hello-world` e `docker compose version` funcionam |

**Está começando a programar?** Leia também [Lógica de Programação](https://pijunior-ufmg.github.io/pi-lib/fundamentos/logica-programacao/) e [Python: Fundamentos](https://pijunior-ufmg.github.io/pi-lib/fundamentos/python/), e faça os [exercícios de nivelamento](https://pijunior-trainee.github.io/trainee-python/nivelamento/). Eles usam um notebook no navegador; veja como funciona em [Notebooks Jupyter](https://pijunior-ufmg.github.io/pi-lib/tools/jupyter-notebook/).

> [!IMPORTANT]
> **A etapa 6 é obrigatória antes da primeira trilha.** Todas as trilhas são entregues por fork e Pull Request, inclusive a de Git. O pi-treino explica essas palavras e guia você pelo caminho uma vez, sem valer nota.

Travou na instalação? Isso é comum. Anote o comando e a mensagem de erro, e siga a [escada de ajuda](#como-lidar-com-um-problema).

---

## Nossa jornada

São quatro semanas de fundamentos e duas de projeto final, entre janeiro e o início de março de 2027. A dedicação esperada é de 15 a 25 horas por semana, conforme o seu nível.

| Semana | Trilhas | O que você aprende |
|---|---|---|
| 1 | Nivelamento, Git, GitHub e Kanban, **nesta ordem** | Preparar o ambiente, colaborar em código e organizar o trabalho |
| 2 | Python e SQL | Coletar, validar, guardar e consultar dados |
| 3 | Dados e Web | Analisar dados, criar painéis e entender como a web funciona |
| 4 | IA e Web | Construir e testar uma solução com IA, e conectar sistemas |
| 5 e 6 | Projeto final | Resolver um problema em equipe, do backlog à demonstração |

**A semana 1, passo a passo.** Cada etapa usa o que a anterior ensinou:

```mermaid
flowchart TB
    N[Nivelamento<br/>WSL, terminal, VS Code, Git e chave SSH] --> T[pi-treino<br/>seu primeiro fork e Pull Request]
    T --> P[Python com uv e Docker<br/>fecha o nivelamento]
    P --> G[Trilha de Git<br/>commits, branches e conflitos no seu computador]
    G --> H[Trilha de GitHub<br/>issues, Pull Requests e revisão em equipe]
    H --> K[Trilha de Kanban<br/>organizar o trabalho do time]
```

O Python aparece pela primeira vez no exercício final de GitHub, e o Docker, na semana 2.

**Cada pessoa tem um ritmo.** Quem já domina o conteúdo de uma trilha pode pedir dispensa ao mentor antes de começá-la. A dispensa depende de uma entrevista curta, com perguntas sobre a trilha e um pequeno desafio prático. Não é uma prova: se não der, você faz a trilha normalmente.

### Sem Manual

Duas vezes durante o programa, a rotina de trilhas dá lugar a uma tarde de desafio: o **Sem Manual**. As datas são avisadas em [Announcements](https://github.com/orgs/Pijunior-TRAINEE/discussions/categories/announcements).

**Como funciona**

- Equipes de **3 a 5 pessoas** recebem uma **pergunta real** e têm uma tarde, de **3 a 6 horas**, para respondê-la com tecnologia.
- **Não há manual:** nenhum passo a passo, nenhuma ferramenta obrigatória e nenhuma solução esperada. A proposta apresenta o problema e sugere pontos de partida. O que construir, como dividir o trabalho e quando parar são decisões da equipe.
- O objetivo é um **MVP**: a menor versão que mostra que a ideia funciona e responde à pergunta. Uma resposta simples que roda com dados reais vale mais do que um projeto ambicioso pela metade.
- Mentores circulam durante a tarde, mas **não resolvem**. Eles fazem perguntas e lembram do tempo.
- No fim, cada equipe **apresenta** em cerca de 8 minutos a resposta, a demonstração e o caminho até ela, incluindo o que deu errado.

**Como entregar:** um Pull Request por equipe no repositório [sem-manual](https://github.com/Pijunior-TRAINEE/sem-manual), com o código, um `README.md` (a resposta, como rodar e o que ficou de fora) e um `arquitetura.md` (como a solução funciona e por que a equipe escolheu esse caminho). O passo a passo está no README do repositório.

**Como olhamos:** não há nota nem solução certa. Duas equipes podem responder de jeitos completamente diferentes, e as duas podem estar ótimas. Observamos a **resolução do problema**, a **autonomia**, a **criatividade** e o **trabalho em equipe**, e cada equipe recebe comentários.

**Para chegar preparado:** traga o computador com o ambiente do [nivelamento](#nivelamento-inicial) funcionando e uma conta no GitHub. Não é preciso estudar nada antes: descobrir é parte do desafio.

### Projeto final

A turma se divide em quatro squads. Cada um recebe um backlog e trabalha em uma sprint de 15 dias, com planejamento, reuniões diárias, revisão e retrospectiva. Não há uma solução única: o time precisa investigar, decidir e justificar suas escolhas.

---

## Trilhas

Leia o conteúdo no **site** e use o **repositório** para entregar.

| Trilha | Conteúdo | Acesso |
|---|---|---|
| **Git** | Commits, branches e resolução de conflitos | [Site](https://pijunior-trainee.github.io/trainee-git/) · [Repositório](https://github.com/Pijunior-TRAINEE/trainee-git) |
| **GitHub** | Issues, Pull Requests e revisão de código | [Site](https://pijunior-trainee.github.io/trainee-github/) · [Repositório](https://github.com/Pijunior-TRAINEE/trainee-github) |
| **Kanban** | Metodologia ágil, Scrum e gestão de tarefas | [Site](https://pijunior-trainee.github.io/trainee-kanban/) · [Repositório](https://github.com/Pijunior-TRAINEE/trainee-kanban) |
| **Python** | Fundamentos, APIs e validação de dados | [Site](https://pijunior-trainee.github.io/trainee-python/) · [Repositório](https://github.com/Pijunior-TRAINEE/trainee-python) |
| **SQL** | Consultas, modelagem e integração com Python | [Site](https://pijunior-trainee.github.io/trainee-SQL/) · [Repositório](https://github.com/Pijunior-TRAINEE/trainee-SQL) |
| **Dados** | Pandas, visualização, base de estatística e Streamlit | [Site](https://pijunior-trainee.github.io/trainee-dados/) · [Repositório](https://github.com/Pijunior-TRAINEE/trainee-dados) |
| **Web** | HTTP, APIs, servidores e webhooks | [Site](https://pijunior-trainee.github.io/trainee-web/) · [Repositório](https://github.com/Pijunior-TRAINEE/trainee-web) |
| **IA** | Fundamentos de LLM, arquitetura e testes | [Site](https://pijunior-trainee.github.io/trainee-ia/) · [Repositório](https://github.com/Pijunior-TRAINEE/trainee-ia) |
| **Projeto final** | Repositório base e backlog do squad | Em breve |

### Conheça os projetos da Pi Júnior

As trilhas usam exemplos fictícios, mas tudo o que elas ensinam já apareceu em projetos de verdade. Os **projetos conceito** da Pi lib contam como três deles foram construídos: a arquitetura, os prompts, as decisões e, principalmente, o que deu errado.

| Projeto | O que faz | Onde aparece no trainee |
|---|---|---|
| [**Pi-Importadora**](https://pijunior-ufmg.github.io/pi-lib/poc/piimportadora/) | Chatbot de vendas no WhatsApp: classifica a intenção, recomenda produtos do catálogo, registra a compra e coleta a avaliação | Web (módulo 4) e IA (módulos 1 e 4) |
| [**Pi-Delivery**](https://pijunior-ufmg.github.io/pi-lib/poc/pidelivery/) | Coleta cardápios de uma plataforma de delivery, limpa os dados e classifica cada prato com IA | Web (módulos 5 e 6), Dados e IA (módulos 2 e 4) |
| [**Pi-Editais**](https://pijunior-ufmg.github.io/pi-lib/poc/pieditais/) | Lê PDFs de editais, extrai os campos com IA, uma pessoa revisa e o sistema gera um relatório | IA (módulo 2) |

Leia a **visão geral** de cada um durante a trilha indicada. Antes do projeto final, volte às seções de **decisões de projeto** e **problemas comuns**: elas mostram erros que o seu squad não precisa repetir.

### Quer ir além?

As trilhas cobrem os fundamentos. O aprofundamento fica na [Pi lib](https://pijunior-ufmg.github.io/pi-lib/), com percursos para três perfis: [**IA**](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/), [**Dados**](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/dados/) e **Web**.

---

## Como entregar

1. Faça um **fork** do repositório da trilha. Se ainda não fez isso, faça antes o [pi-treino](https://github.com/Pijunior-TRAINEE/pi-treino). Para relembrar, veja [como criar um fork](https://docs.github.com/pt/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo).
2. Clone o seu fork e crie uma **branch** para a entrega.
3. Trabalhe apenas na sua pasta, dentro de `entregas/`.
4. Abra um **Pull Request** para a `main` do repositório oficial.
5. Responda à revisão e faça os ajustes pedidos.

O passo a passo com prints, o modelo da nota e os critérios estão em [como entregar uma atividade](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/), na Pi lib. O caminho exato da pasta e o nome da branch estão em cada módulo.

> [!WARNING]
> Os repositórios são públicos. Nunca envie senhas, chaves de API, arquivos `.env` ou dados pessoais.

---

## Fórum da turma

O [**GitHub Discussions**](https://github.com/orgs/Pijunior-TRAINEE/discussions) é o canal principal para dúvidas, discussões e reclamações. Lá, a resposta para uma pessoa ajuda a turma inteira.

| Você quer | Categoria |
|---|---|
| Tirar uma dúvida | [Q&A](https://github.com/orgs/Pijunior-TRAINEE/discussions/categories/q-a) |
| Discutir um assunto ou fazer uma reclamação | [General](https://github.com/orgs/Pijunior-TRAINEE/discussions/categories/general) |
| Sugerir uma melhoria | [Ideas](https://github.com/orgs/Pijunior-TRAINEE/discussions/categories/ideas) |
| Mostrar algo que você fez ou descobriu | [Show and tell](https://github.com/orgs/Pijunior-TRAINEE/discussions/categories/show-and-tell) |
| Ler os avisos da equipe | [Announcements](https://github.com/orgs/Pijunior-TRAINEE/discussions/categories/announcements) |

**Antes de perguntar,** busque no fórum: alguém pode ter passado pelo mesmo problema.

**Ao perguntar,** conte o que você quer fazer, o que já tentou e qual foi a mensagem de erro, copiada como texto. Quando resolver, marque a resposta que funcionou.

**Ao responder,** dê pistas e explique o raciocínio, sem publicar a solução pronta de um desafio.

> [!WARNING]
> O fórum é público e mostra o seu usuário. Não publique senhas, chaves de API ou dados pessoais. Se a reclamação envolver uma pessoa ou um assunto delicado, fale em particular com seu mentor ou com alguém da equipe de Projetos.

---

## Como aprendemos

Cada módulo traz o essencial, boas referências e um **desafio aberto**, com pistas em vez de passo a passo. No fim, você registra em uma nota curta o que fez, o que deu errado e o que descobriu.

### Como lidar com um problema?

Siga esta escada, na ordem, e anote o que já tentou:

1. Consulte a documentação oficial.
2. Pesquise na web e nas issues do projeto.
3. Use IA como tutora: peça explicações, confira as respostas e conte na nota como usou.
4. Converse com seus colegas e pergunte no [fórum da turma](#fórum-da-turma).
5. Procure seu mentor.

Resolver um problema é importante. Saber explicar como ele foi resolvido vale tanto quanto.

### O que avaliamos

| Competência | Como ela aparece |
|---|---|
| **Autonomia** | Você pesquisa, testa e faz boas perguntas |
| **Qualidade técnica** | Outra pessoa consegue ler e rodar o seu código |
| **Comunicação** | Suas notas e demonstrações são claras |
| **Colaboração** | Você revisa, ajuda e mantém o trabalho visível para o time |

---

**Este espaço foi feito para ser explorado.** Faça perguntas, teste hipóteses e compartilhe o que descobrir.

Seja bem-vindo(a) à equipe de Projetos!

**Pi Júnior · UFMG · 2027**
