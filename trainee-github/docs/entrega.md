---
titulo: "Como entregar e modelo da nota"
trilha: "github"
---

# Como entregar e modelo da nota

Vale para todos os módulos da trilha. Troque `XX` pelo número do módulo, e `<seu-nome>` por `nome-sobrenome`, em minúsculas e sem acentos.

## O caminho da entrega

É o mesmo caminho do [pi-treino](https://github.com/Pijunior-TRAINEE/pi-treino) e da trilha de Git. O [módulo 1](github-colaboracao/modulo-01-fundamentos.md) mostra o fork e o clone passo a passo.

```mermaid
flowchart TB
    O[Repositório oficial<br/>upstream] -- 1: fork --> F[Seu fork<br/>origin]
    F -- 2: clone --> P[Pasta no seu<br/>computador]
    P -- 3: branch e commit --> P
    P -- 4: push --> F
    F -- 5: Pull Request --> O
```

**Uma vez por trilha:** crie o fork, na página do repositório oficial.

![Página de um repositório no GitHub com o botão Fork marcado](assets/github/gh-01-fork.png)

Já na página **do seu fork**, copie o endereço SSH.

![Menu do botão Code, com a aba SSH e o botão de copiar marcados](assets/github/gh-03-copiar-ssh.png)

```bash
cd ~/projetos
git clone git@github.com:<seu-usuario>/trainee-github.git
cd trainee-github
git remote add upstream git@github.com:Pijunior-TRAINEE/trainee-github.git
```

**A cada módulo:** crie a branch a partir do repositório oficial, para a entrega não levar junto o que é de outro módulo.

```bash
git fetch upstream
git switch -c feat/github-mXX-<seu-nome> upstream/main
# crie os arquivos da entrega e então:
git add entregas/<seu-nome>/
git commit -m "feat(github-mXX): adiciona entrega do módulo XX"
git push -u origin feat/github-mXX-<seu-nome>
```

Por fim, abra o seu fork no GitHub, clique em **Compare & pull request**, confira se o destino é a `main` de `Pijunior-TRAINEE/trainee-github` e preencha o modelo que aparece na tela.

![Tela de abertura do PR: base, para onde vai, e head, de onde vem](assets/github/gh-13-base-e-origem.png)

A entrega só existe depois que o Pull Request é aberto.

??? question "Esqueceu o que é cada palavra?"
    | Palavra | O que é |
    |---|---|
    | Repositório | A pasta do projeto com todo o histórico de mudanças. |
    | Fork | A sua cópia do repositório oficial, na sua conta do GitHub. |
    | Clone | Baixar essa cópia para o seu computador. |
    | Branch | Uma linha de trabalho separada, para não mexer direto na `main`. |
    | Commit | Um ponto salvo no histórico, com uma mensagem que diz o que mudou. |
    | Push | Enviar os seus commits do computador para o GitHub. |
    | Pull Request (PR) | O pedido para a equipe revisar o seu trabalho e juntá-lo ao repositório oficial. |

!!! warning "Nesta trilha existem dois tipos de Pull Request"
    - **De treino:** issues, quadro e PRs dos desafios ficam **no seu fork**. O destino do PR é a `main` do seu fork.
    - **De entrega:** um por módulo. É o único que vai para o repositório **oficial**, e altera só a sua pasta em `entregas/`.

    Para guardar a saída de um comando em um arquivo, use `>`. Exemplo: `git remote -v > remotes.txt`.

## Onde entregar

| O quê | Padrão |
|---|---|
| Pasta | `entregas/<seu-nome>/github/modulo-XX/` no seu fork |
| Branch | `feat/github-mXX-<seu-nome>` |
| Título do PR e dos commits | `feat(github-mXX): descrição curta` |
| Nota | `docs/nota-mXX.md`, no modelo abaixo |
| Resultado do desafio | `entregaveis/`, com o que o módulo pede |

```text
entregas/<seu-nome>/github/modulo-XX/
├── docs/nota-mXX.md
├── entregaveis/
└── README.md        # o que você entregou e como reproduzir
```

!!! warning "Regras"
    Não altere nada fora de `entregas/<seu-nome>/`. Nunca crie uma pasta `.git` dentro da entrega. Nada de senhas, chaves ou `.env` em nenhum arquivo. Nomes de arquivos em minúsculas, sem acentos e sem espaços (use hífen).

Os arquivos da entrega são criados por você: não há nada pronto para baixar. O `README.md` explica, em passos, como outra pessoa repete o que você fez. Módulos sem código não têm `src/` nem `pyproject.toml`; quando houver código, o `README.md` diz como rodar com `uv run`. O `.gitkeep` só serve para versionar uma pasta vazia e pode sair quando ela tiver arquivos.

## Modelo da nota

````markdown
# [Nome do módulo]: nota de [Seu Nome]

## Contexto
O que eu precisava resolver, em 2 ou 3 frases.

## O que eu fiz
As decisões principais, na ordem em que aconteceram.
Inclua trechos de código ou comandos importantes em blocos com a linguagem indicada.

## O que deu errado e como resolvi
Pelo menos um erro, dúvida ou beco sem saída, e como saí dele.

## Resposta à pergunta de pesquisa
Minha resposta, com minhas palavras.

**Fontes:**
- [Título da fonte](link)

## Como reproduzir
Passos para outra pessoa repetir meu resultado.

## Dúvidas que ficaram
O que ainda não está claro para mim.
````

- **Primeira pessoa e palavras suas:** não copie trechos das fontes; resuma e cite o link.
- **Curta:** de 1 a 2 páginas.
- **Mostre o processo**, com os erros: eles são a parte mais valiosa da nota.
- **Código em blocos** com a linguagem indicada (` ```python `, ` ```bash `).
- **Nada de segredos:** chaves, senhas e tokens nunca entram na nota nem no código.
- **Revise antes de enviar**, como se fosse outra pessoa tentando reproduzir.

## Um exemplo pronto

??? example "Veja uma nota preenchida"
    É sobre o pi-treino, que não vale nota, para você ver o tamanho e o tom:

    ````markdown
    # pi-treino: nota de Ana Souza

    ## Contexto
    Eu precisava enviar um arquivo para um
    repositório em que não tenho permissão de
    escrita.

    ## O que eu fiz
    Fiz o fork, clonei por SSH e criei a branch
    `feat/treino-ana-souza`. Depois do commit,
    enviei com `git push -u origin
    feat/treino-ana-souza` e abri o Pull Request.

    ## O que deu errado e como resolvi
    O clone respondeu `Permission denied
    (publickey)`. Eu tinha criado a chave SSH no
    PowerShell, e não no Ubuntu. Criei outra dentro
    do Ubuntu, cadastrei no GitHub e conferi com
    `ssh -T git@github.com`.

    ## Resposta à pergunta de pesquisa
    Pergunta: por que a chave SSH tem duas partes?
    A pública funciona como um cadeado, que posso
    entregar ao GitHub. A privada é a chave que abre
    esse cadeado e nunca sai do meu computador.
    Testei tirando a chave pública do GitHub: a
    conexão parou de funcionar.

    **Fontes:**
    - [Sobre o SSH, GitHub Docs](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/about-ssh)

    ## Como reproduzir
    1. Faça o fork do pi-treino e clone por SSH.
    2. Crie a branch, copie o modelo e faça o
       commit.
    3. Envie e abra o Pull Request para o
       repositório oficial.

    ## Dúvidas que ficaram
    O que acontece se duas pessoas mudarem o mesmo
    arquivo?
    ````

**Sem ideia do que contar?** O erro não precisa ser grande. Alguns exemplos por módulo:

| Módulo | O que deu errado | Como percebi e resolvi |
|---|---|---|
| 1 | Clonei o repositório oficial em vez do meu fork. | O `git remote -v` mostrava `Pijunior-TRAINEE` no `origin`. |
| 2 | O meu `push` foi recusado com *fetch first*. | Eu tinha editado pelo site; rodei `git pull` e enviei de novo. |
| 3 | A aba **Issues** não aparecia no meu fork. | Ela vem desativada; liguei em *Settings*. |
| 4 | Abri o PR de treino no repositório oficial. | Li o *base repository* e troquei para o meu fork. |
| 5 | Comentei nas linhas, mas o colega não via nada. | A revisão estava pendente; faltava enviá-la no fim. |
| 6 | O programa parou de funcionar depois que mudei as pastas. | A última linha do erro dizia qual arquivo ele não achava. |

## Como a nota é avaliada

| Critério | Em desenvolvimento | Adequado | Excelente |
|---|---|---|---|
| **Funciona** | Não atende aos critérios de pronto | Atende aos critérios de pronto | Atende e trata casos especiais |
| **Entendimento** | Descreve *o que* fez | Explica *por que* fez | Compara alternativas e justifica a escolha |
| **Pesquisa** | Sem fontes ou fontes fracas | Fontes relevantes citadas | Fontes variadas, comparadas e testadas |
| **Documentação** | Difícil de reproduzir | Outra pessoa consegue reproduzir | Clara, organizada e com erros e aprendizados |
| **Autonomia** | Dependeu de ajuda para avançar | Pediu ajuda depois de tentar e registrar o que tentou | Resolveu sozinho e ajudou outros |
