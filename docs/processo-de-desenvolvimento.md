# Processo de desenvolvimento

O Julius usa um quadro Kanban para acompanhar as issues e pull requests para integrar uma mesma branch de tarefa em `test` e `main`. A sequência de colunas, o padrão de nomes de branches e as regras de promoção são convenções do projeto. [Quadro do Julius](https://github.com/users/felipedpgabriel/projects/1/views/1)

## Issues e movimentação no quadro

Registre uma issue por mudança verificável. Comece com o objetivo ou problema e acrescente o escopo, os critérios de aceite e as dependências antes de colocá-la em **Ready for development**. Quando a entrega já tiver uma versão prevista, associe a issue ao milestone correspondente. O cartão representa a issue e os PRs ficam vinculados a ela.

| Coluna | Quando mover a issue para cá |
| --- | --- |
| **Backlog** | A ideia ou solicitação foi registrada e aguarda refinamento. |
| **Ready for development** | O escopo está definido, os critérios de aceite são verificáveis e as dependências para começar estão resolvidas. |
| **In development** | A issue foi assumida e a implementação começou numa branch criada a partir de `main`. |
| **Development done** | A implementação está pronta e o PR para `test` está aberto com instruções de validação. A issue aguarda o início do teste. |
| **In test** | O PR foi integrado em `test` e começou a validação da mudança nesse ambiente. |
| **Test done** | Os critérios de aceite passaram e a evidência está registrada. A issue aguarda integração em `main`. |
| **Finished** | O PR foi integrado em `main` e a issue vinculada foi fechada. A publicação de uma versão é registrada em uma release. |

Se um teste falhar, registre o cenário e o resultado observado, mova a issue para **In development** e corrija na mesma branch. Se houver bloqueio, registre o motivo na issue e mantenha visível a etapa em que o trabalho parou. Feche e arquive no quadro as issues descartadas com o motivo registrado.

Para trabalho individual, o limite inicial é de duas issues somadas entre **In development** e **Test done**, incluindo as filas de espera. Observe o tempo até **Finished** e ajuste o limite conforme a capacidade de desenvolvimento e validação.

### Automações do GitHub Project

- **Auto-add to project** inclui issues abertas de `julius` que atendam a `is:issue is:open`. **Item added to project** coloca os novos cartões em **Backlog**. **Auto-add sub-issues to project** inclui as sub-issues vinculadas.
- As movimentações a partir de **Backlog** são manuais e seguem os critérios da tabela. **Auto-close issue**, **Item closed**, **Pull request linked to issue** e **Pull request merged** ficam desativados no Project.
- O PR para a branch padrão `main` fecha a issue com `Closes #<número>` ao ser integrado. Depois do merge, confirme o fechamento e mova a issue para **Finished**. [GitHub — Automações do Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-built-in-automations) · [GitHub — Vínculo entre PR e issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)

## Branches, commits e pull requests

`main` é a branch padrão e a referência para releases. `test` é a branch de integração e validação e começa a partir de `main`. Cada tarefa usa uma branch própria criada a partir da versão atual de `main`.

O nome segue `task/<tipo>/<número-da-issue>-<descrição-curta>`, com letras minúsculas e palavras separadas por hífen. Exemplos de tipos são `feat`, `fix`, `docs`, `test`, `refactor` e `perf`. O prefixo `task/` permite usar o tipo `test` ao lado da branch de ambiente `test`.

| Branch da tarefa | Exemplo de commit |
| --- | --- |
| `task/feat/12-importar-itens-da-nota` | `feat(ingestao): importar itens da nota fiscal` |
| `task/fix/18-evitar-duplicidade-no-reprocessamento` | `fix(ingestao): evitar duplicidade ao reprocessar nota` |
| `task/test/24-validar-conversao-para-kg` | `test(normalizacao): validar conversao para kg` |

O formato das branches é local. As mensagens de commit seguem Conventional Commits, com o tipo e a descrição da mudança e um escopo opcional. [Especificação Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/)

1. **PR da tarefa para `test`.** Referencie a issue com `Refs #<número>`. Descreva o que mudou, como reproduzir os critérios de aceite e que documentação foi afetada. Revise o diff e execute as verificações disponíveis antes da integração.
2. **Validação em `test`.** Registre o SHA da branch da tarefa, o SHA integrado em `test` e o resultado dos cenários de aceite. Use evidências reproduzíveis, como reprocessar uma nota de exemplo e conferir que a quantidade de itens continua igual. Ao alterar a branch da tarefa, valide a nova revisão.
3. **PR da mesma tarefa para `main`.** Inclua `Closes #<número>` e o link do PR de teste. Confira a integração e as verificações contra `main`, pois `test` pode conter outras tarefas. Depois do merge, confirme que a issue fechou e mova-a para **Finished**.

Use **Create a merge commit** nos dois PRs para preservar os commits da tarefa. Mantenha a branch disponível até o PR para `main` ser integrado. Sincronize mudanças de `main` em `test` por PR quando necessário. [GitHub — Métodos de merge](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github)

## Changelog e releases

- Registre em **Unreleased**, no [CHANGELOG.md](../CHANGELOG.md), as mudanças relevantes para quem usa ou avalia o projeto. Inclua a referência à issue ou ao PR quando existir. Atualize o changelog no mesmo PR da mudança.
- Use o milestone para reunir o escopo planejado. Ao preparar a versão, confira as issues integradas, transfira as entradas correspondentes de **Unreleased** para uma seção com versão e data e mantenha as demais em **Unreleased**.
- Crie a tag no commit de `main` que contém a versão e publique a GitHub Release com as mudanças e os PRs incluídos. Use o milestone para acompanhar o que foi planejado e a release para identificar o que foi publicado.
- A numeração deve comunicar o contrato publicado. Quando houver uma interface pública definida, como uma CLI ou um esquema de exportação, use SemVer para expressar compatibilidade. [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/) · [GitHub — Milestones](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/about-milestones) · [GitHub — Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)

## Documentação

O [README do repositório](../README.md) apresenta o propósito, o escopo e os caminhos para usar e contribuir com o Julius. O README do GitHub Project resume o quadro. A pasta `docs/` guarda este processo e, conforme as entregas avançam, a documentação do modelo relacional, das regras de ingestão e normalização, do recorte Oracle e PL/SQL e das medições de desempenho em SQL. Atualize os documentos afetados no PR que introduz a mudança.

### Referências do fluxo

- [The Kanban Guide](https://kanbanguides.org/the-kanban-guide/2025.5/) — definição do fluxo de trabalho e controle do trabalho em andamento.
- [Microsoft Learn — Split columns](https://learn.microsoft.com/en-us/azure/devops/boards/boards/add-columns?view=azure-devops#split-columns) — distinção entre terminar uma etapa e iniciar a próxima.
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow) — trabalho em branches, revisão e integração por pull request.
