# Revisão da semana 1 do trainee

Rascunho da minha proposta para a semana 1 do trainee de Projetos da Pi Júnior. O conteúdo continua o mesmo; mudam a ordem e a forma, para funcionar com quem nunca programou. **Cada parte virou um Pull Request separado,** para aceitar ou recusar sem depender das outras. A exceção é o da Pi lib: os links das trilhas e da página inicial precisam dele.

> **Novo:** a avaliação por níveis saiu das oito trilhas e da Pi lib, e entrou o retorno por completude. Os Pull Requests já estão no oficial, na ordem de aceite:
>
> 1. [Pi lib nº 11](https://github.com/PiJunior-UFMG/pi-lib/pull/11), primeiro, porque as trilhas apontam para ela
> 2. [Git nº 5](https://github.com/Pijunior-TRAINEE/trainee-git/pull/5), [GitHub nº 3](https://github.com/Pijunior-TRAINEE/trainee-github/pull/3) e [Kanban nº 3](https://github.com/Pijunior-TRAINEE/trainee-kanban/pull/3), os mesmos de antes, já atualizados
> 3. [Python nº 5](https://github.com/Pijunior-TRAINEE/trainee-python/pull/5), [SQL nº 1](https://github.com/Pijunior-TRAINEE/trainee-SQL/pull/1), [Dados nº 6](https://github.com/Pijunior-TRAINEE/trainee-dados/pull/6), [Web nº 2](https://github.com/Pijunior-TRAINEE/trainee-web/pull/2) e [IA nº 2](https://github.com/Pijunior-TRAINEE/trainee-ia/pull/2)
>
> O [PR nº 1 deste repositório](https://github.com/GugaBRU9/trainee-semana-1-revisao/pull/1) mostra tudo junto, só para consulta.

## O que foi feito e por quê

- **Git antes de Kanban.** Kanban abria a semana e já cobrava fork e Pull Request, que só GitHub explicava.
- **Guia visual de instalação, com 19 prints.** Era um guia em texto para cada ferramenta.
- **Comandos iguais do começo ao fim.** Alguns falhavam ou contradiziam o nivelamento.
- **39% menos texto, com 52 prints e 17 diagramas.** Os módulos não tinham nenhuma imagem.
- **Uma página de entrega só, na Pi lib, com exemplos prontos.** As regras se repetiam em todo módulo.

## Prioridades

| Grupo | Mudanças, em ordem de importância |
|---|---|
| O que trava | 1. Git antes de Kanban · 2. Guia visual de instalação · 3. Comandos iguais do começo ao fim |
| O que confunde | 4. Prints e diagramas · 5. Erros comuns e exemplos prontos · 6. Uma página só para a entrega · 7. Tempo total em cada módulo |
| O que cansa | 8. Menos texto · 9. Mesmo formato e botão "Próximo" |

Se só der para fazer três agora, sugiro as três primeiras.

## Para decidir

Com 18 notas e 18 Pull Requests, estimo de 26 a 29 horas, e o programa promete de 15 a 25. Com uma entrega por trilha, a semana fica perto de 21 horas.

## Onde está cada coisa

| Pasta | O que é | Comece por | Pull Request |
|---|---|---|---|
| `pagina-inicial/` | Página inicial da organização | [README](pagina-inicial/profile/README.md) | [nº 4](https://github.com/Pijunior-TRAINEE/.github/pull/4) |
| `pi-lib/` | Pi lib, com o guia de instalação e a entrega | [Guia visual](pi-lib/docs/tools/instalacao-visual.md) e [como entregar](pi-lib/docs/tools/como-entregar.md) | [nº 9](https://github.com/PiJunior-UFMG/pi-lib/pull/9), já aceito |
| `pi-treino/` | Primeiro fork e Pull Request | [README](pi-treino/README.md) | [nº 1](https://github.com/Pijunior-TRAINEE/pi-treino/pull/1) |
| `trainee-git/` | Trilha de Git | [Módulos](trainee-git/docs/versionamento/index.md) | [nº 5](https://github.com/Pijunior-TRAINEE/trainee-git/pull/5) |
| `trainee-github/` | Trilha de GitHub | [Módulos](trainee-github/docs/github-colaboracao/index.md) | [nº 3](https://github.com/Pijunior-TRAINEE/trainee-github/pull/3) |
| `trainee-kanban/` | Trilha de Kanban | [Módulos](trainee-kanban/docs/semana-01/index.md) | [nº 3](https://github.com/Pijunior-TRAINEE/trainee-kanban/pull/3) |

As pastas `trainee-python/`, `trainee-SQL/`, `trainee-dados/`, `trainee-web/` e `trainee-ia/` são o material original, só para comparar com o PR nº 1. A pasta `pi-lib/` já inclui o que foi aceito no oficial.

**Para ver o antes e o depois,** abra os *commits*: o primeiro é o material original, o segundo é a proposta, o terceiro leva "como entregar" para a Pi lib e o quarto traz os originais das outras trilhas.
