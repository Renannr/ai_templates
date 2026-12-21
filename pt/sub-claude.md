# sub-claude.md — TEMPLATE DE MÓDULO

Template zerado para guidelines de módulo. **Este arquivo fica sempre na raiz do projeto, ao lado do `CLAUDE.md`** — é a fonte única de verdade do formato de documento de módulo.

Quando precisar criar as guidelines de um módulo, **copie este arquivo** para a pasta do módulo como `CLAUDE.md` (ou `AGENTS.md`) e preencha as seções abaixo — ex: `src/modules/users/CLAUDE.md`. Nunca recrie o formato do zero nem copie o arquivo de outro módulo como base: copiar este template é o que mantém todos os sub-CLAUDEs consistentes.

## Regras para arquivos de módulo

- **Copie, não recrie** — comece sempre a partir deste template para que todos os arquivos de módulo tenham a mesma estrutura
- **Apague o que não preencher** — uma seção que não se aplica ao módulo deve ser removida da cópia; ficam só as seções preenchidas
- **Somente conteúdo específico do módulo** — regras de negócio, padrões locais e restrições deste módulo
- **Sem comandos do projeto** — setup, dev, test e lint ficam no `commands.md` da raiz
- **Sem regras globais** — elas ficam no `CLAUDE.md` da raiz; linque para ele em vez de copiar
- **Mantenha curto** — se o módulo crescer demais, divida em docs mais focados (veja `documentation-rules.md`)

---

> **Template:** preencha as seções abaixo para cada módulo. Apague qualquer seção que deixar vazia.

## Propósito do Módulo

_Do que este módulo é responsável? Um parágrafo, incluindo seus limites: o que ele possui e o que não possui._

<!-- ex: O módulo de usuários é dono das contas de usuário: registro, dados de perfil e desativação. Não trata autenticação (veja o módulo auth) nem permissões (veja o módulo roles). -->

## Regras de Negócio

_As regras de domínio específicas deste módulo._

<!-- ex:
- Um usuário pode ter no máximo 3 sessões ativas
- Desativar um usuário é soft delete — o registro permanece para auditoria
- O email precisa ser verificado antes de o usuário publicar conteúdo
-->

## Padrões Locais

_Padrões usados dentro deste módulo que desviam das convenções globais — com exemplos curtos._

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

## Arquivos Principais

_Liste os arquivos mais importantes deste módulo._

<!-- ex:
- `src/modules/users/users.service.ts` — lógica de negócio
- `src/modules/users/users.routes.ts` — handlers HTTP
- `src/modules/users/users.schema.ts` — validação de entrada
-->

---

## Exemplo preenchido

_Um exemplo completo e mínimo de como fica o arquivo de um módulo depois de preencher este template (módulo "users"):_

```markdown
# CLAUDE.md — módulo users

## Propósito do Módulo

Dono das contas de usuário: registro, dados de perfil e desativação. Não trata
autenticação (veja `../auth/CLAUDE.md`) nem permissões (veja `../roles/CLAUDE.md`).

## Regras de Negócio

- Um usuário pode ter no máximo 3 sessões ativas
- Desativar um usuário é soft delete — o registro permanece para auditoria
- O email precisa ser verificado antes de o usuário publicar conteúdo

## Restrições e Armadilhas

- Nunca consulte a tabela de sessões diretamente — sempre via `SessionService`
- O campo de foto de perfil é armazenado como URL, nunca como base64

## Arquivos Principais

- `users.service.ts` — lógica de negócio
- `users.routes.ts` — handlers HTTP
- `users.schema.ts` — validação de entrada
```

Nota: o exemplo omite "Padrões Locais" porque não se aplica a este módulo — essa é a regra "apague o que não preencher" em ação.
