# sub-claude.md — TEMPLATE DE MÓDULO

Template zerado para guidelines de módulo. **Este arquivo fica sempre na raiz do projeto, ao lado do `AGENTS.md`** — é a fonte única de verdade do formato dos arquivos de módulo.

Para criar um arquivo de módulo, **copie este arquivo** para a pasta do módulo como `AGENTS.md`, preencha as seções abaixo e crie ao lado um `CLAUDE.md` contendo só `@AGENTS.md` — ex: `src/modules/users/AGENTS.md`. Nunca recrie o formato do zero nem copie o arquivo de outro módulo como base.

## Regras para arquivos de módulo

> **Arquivo de módulo é regra, não documentação.** Ele diz os padrões a seguir e o que não fazer naquela pasta — nunca o que o código faz, que muda a cada refactor. Se uma linha só descreve um arquivo ou uma função, apague.

- **Copie, não recrie** — comece sempre a partir deste template para que todos os arquivos de módulo tenham a mesma estrutura
- **Apague o que não preencher** — só as seções preenchidas ficam na cópia
- **Somente conteúdo específico do módulo** — sem regras globais (linque para o `AGENTS.md` da raiz) e sem comandos do projeto (ficam no `commands.md`)
- **Mesmas regras de escrita do arquivo raiz** — regra, não história; sem blocos de código além de comandos de terminal curtos; máximo de 200 linhas
- **Exemplos e o *porquê*** → um documento em `docs/` (veja `documentation-rules.md`); aqui só a regra e um ponteiro de uma linha
- **Registre-o** na lista de arquivos de módulo do `AGENTS.md` da raiz
- **Ficou grande?** Mova as regras de uma subpasta para um arquivo de módulo próprio (ex: `integrations/redis/AGENTS.md`)

---

> **Template:** preencha as seções abaixo para cada módulo. Apague qualquer seção que deixar vazia.

# <pasta>/ — <papel em poucas palavras>

_Uma linha sobre os limites: o que este módulo possui e o que não possui._

<!-- ex:
# users/ — contas de usuário

Dono do registro, dos dados de perfil e da desativação. Não trata autenticação (veja `../auth/AGENTS.md`) nem permissões (veja `../roles/AGENTS.md`).
-->

## Regras de Negócio

_As regras de domínio específicas deste módulo._

<!-- ex:
- Um usuário pode ter no máximo 3 sessões ativas
- Desativar um usuário é soft delete — o registro permanece para auditoria
- O email precisa ser verificado antes de o usuário publicar conteúdo
-->

## Padrões Locais

_Padrões usados dentro deste módulo que desviam das convenções globais._

<!-- ex:
- Todas as funções de service retornam `Result<T, Error>` em vez de lançar exceção
- Endpoints de listagem sempre paginam com cursor-based pagination, nunca offset
-->

## Restrições e Armadilhas

_O que não fazer neste módulo, pitfalls conhecidos, notas de performance._

<!-- ex:
- Nunca consulte a tabela de sessões diretamente — sempre via `SessionService`
- O campo de foto de perfil é armazenado como URL, nunca como base64
-->

## Pontos de Entrada

_Só os 1-3 arquivos onde o trabalho neste módulo começa — uma linha cada, com o papel, nunca o conteúdo. Não liste todos os arquivos._

<!-- ex:
- `users.routes.ts` — entrada HTTP, delega ao service
- `users.service.ts` — regras de negócio
-->
