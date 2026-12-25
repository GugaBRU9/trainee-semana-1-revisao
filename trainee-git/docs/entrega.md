---
titulo: "Como entregar e modelo da nota"
trilha: "git"
---

# Como entregar e modelo da nota

Vale para todos os módulos da trilha. Troque `XX` pelo número do módulo, e `<seu-nome>` por `nome-sobrenome`, em minúsculas e sem acentos.

## O caminho da entrega

É o mesmo caminho que você fez no [pi-treino](https://github.com/Pijunior-TRAINEE/pi-treino). Ainda não fez? Faça antes: ele guia cada passo, sem valer nota. Fork e Pull Request são explicados a fundo na próxima trilha, a de [GitHub](https://pijunior-trainee.github.io/trainee-github/).

```mermaid
flowchart TB
    O[Repositório oficial<br/>upstream] -- 1: fork --> F[Seu fork<br/>origin]
    F -- 2: clone --> P[Pasta no seu<br/>computador]
    P -- 3: branch e commit --> P
    P -- 4: push --> F
    F -- 5: Pull Request --> O
```

**Uma vez por trilha:** crie o fork, na página do repositório oficial.

![Página de um repositório no GitHub com o botão Fork marcado](assets/git/gh-01-fork.png)

Já na página **do seu fork**, copie o endereço SSH.

![Menu do botão Code, com a aba SSH e o botão de copiar marcados](assets/git/gh-03-copiar-ssh.png)

```bash
cd ~/projetos
git clone git@github.com:<seu-usuario>/trainee-git.git
cd trainee-git
git remote add upstream git@github.com:Pijunior-TRAINEE/trainee-git.git
```

**A cada módulo:** crie a branch a partir do repositório oficial, para a entrega não levar junto o que é de outro módulo.

```bash
git fetch upstream
git switch -c feat/git-mXX-<seu-nome> upstream/main
# crie os arquivos da entrega e então:
git add entregas/<seu-nome>/
git commit -m "feat(git-mXX): adiciona entrega do módulo XX"
git push -u origin feat/git-mXX-<seu-nome>
```

Por fim, abra o seu fork no GitHub, clique em **Compare & pull request**, confira se o destino é a `main` de `Pijunior-TRAINEE/trainee-git` e preencha o modelo que aparece na tela.

![Tela de abertura do PR: base, para onde vai, e head, de onde vem](assets/git/gh-13-base-e-origem.png)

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

!!! warning "O repositório do exercício fica fora do seu fork"
    Os desafios pedem `git init` e vários commits. Faça tudo em uma pasta de treino, como `~/treino-git-mXX/`. Uma pasta `.git` dentro de `entregas/` quebra o PR. Para entregar, copie para `entregaveis/` só as evidências em texto.

    Para guardar a saída de um comando em um arquivo, use `>`. Exemplo: `git log --oneline > historico.txt`.

## Onde entregar

| O quê | Padrão |
|---|---|
| Pasta | `entregas/<seu-nome>/git/modulo-XX/` no seu fork |
| Branch | `feat/git-mXX-<seu-nome>` |
| Título do PR e dos commits | `feat(git-mXX): descrição curta` |
| Nota | `docs/nota-mXX.md`, no modelo abaixo |
| Resultado do desafio | `entregaveis/`, com o que o módulo pede |

```text
entregas/<seu-nome>/git/modulo-XX/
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
| 1 | Criei `.gitignore.txt` sem querer, e o Git continuava listando o `.env`. | Vi no `git status` e tirei a extensão do nome. |
| 2 | Usei `git add .` por hábito, e todos os arquivos entraram juntos. | Vi os três em verde no `git status` e pesquisei como tirá-los antes do commit. |
| 3 | Criei a branch antes do primeiro commit, e a `main` sumiu da lista. | Vi no `git branch`; recomecei com um commit na `main`. |
| 4 | Rodei o merge sem voltar para a `main`, e nada aconteceu. | O `git status` mostrou que eu ainda estava na branch. |
| 5 | Resolvi o conflito, mas esqueci o `git add`, e o Git não deixou fazer o commit. | Li o `git status`, que dizia o que faltava. |
| 6 | O `.env` continuava aparecendo no `git status`. | A regra estava escrita errada no `.gitignore`; corrigi antes do commit. |

## Como a nota é avaliada

| Critério | Em desenvolvimento | Adequado | Excelente |
|---|---|---|---|
| **Funciona** | Não atende aos critérios de pronto | Atende aos critérios de pronto | Atende e trata casos especiais |
| **Entendimento** | Descreve *o que* fez | Explica *por que* fez | Compara alternativas e justifica a escolha |
| **Pesquisa** | Sem fontes ou fontes fracas | Fontes relevantes citadas | Fontes variadas, comparadas e testadas |
| **Documentação** | Difícil de reproduzir | Outra pessoa consegue reproduzir | Clara, organizada e com erros e aprendizados |
| **Autonomia** | Dependeu de ajuda para avançar | Pediu ajuda depois de tentar e registrar o que tentou | Resolveu sozinho e ajudou outros |
