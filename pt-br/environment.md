# environment.md — AMBIENTE, FERRAMENTAS E CONTAS

O que o agente pode tocar fora do código: ambientes, ferramentas externas e contas. Como rodar o projeto fica no `commands.md`; este arquivo diz o que é permitido contra todo o resto. **Opcional** — apague se o projeto não usa nenhum serviço externo.

## Regras

- **Leitura por padrão.** Contra serviços externos (nuvem, provedor de auth, banco remoto, host do git), só leia. Mudança vai pelo caminho oficial do projeto (IaC, pipeline, painel de administração) — nunca por comando avulso de CLI
- **Confirme o alvo antes de qualquer comando** contra um serviço externo: conta, projeto e ambiente. Nunca toque em recurso de outro produto ou de produção sem pedido explícito
- **Sessão expirada ou falta de permissão** → peça ao usuário para refazer o login. Nunca contorne com outra credencial
- **Nenhum segredo neste arquivo** — sem tokens, senhas ou chaves. Só nomes, alvos e onde cada coisa está

---

> **Template:** preencha as seções abaixo. Cada uma tem um exemplo comentado (`<!-- ex: -->`); apague as seções que não se aplicarem.

## Ambientes

_Liste cada ambiente: o que é, onde roda e como o deploy chega nele._

<!-- ex:
- `local` — sua máquina; bancos sobem via `docker compose` (veja `commands.md`), as aplicações rodam no host
- `dev` — conta de nuvem `<conta>`; deploy no merge para `develop`
- `prod` — conta de nuvem separada; deploy a partir da `main` com aprovação manual
-->

## Ferramentas e Contas

_Uma entrada por ferramenta: para que é usada, como fazer login, o alvo correto e o que é só leitura._

<!-- ex:
- **CLI de nuvem** — login com `<cli> login`; conta `<conta>`, região `<região>`. Só leitura: mudança de infraestrutura vai pelo IaC
- **Provedor de auth** — só o projeto `<projeto>`; os outros projetos da conta são de outros produtos — nunca altere
- **Host do git** — PRs via `<cli> pr create`, sempre para `develop`
-->

## Só na Pipeline

_O que nunca deve rodar no local porque pertence à pipeline._

<!-- ex:
- IaC: no local só `fmt` e `validate`; o `plan` roda em todo PR, o `apply` só na pipeline com aprovação
- Migrations de banco em `dev`/`prod` rodam no deploy, nunca da sua máquina
-->

## Onde Fica Cada Coisa

_Ponteiros para as fontes da verdade dos dados de ambiente — nunca copie os valores aqui._

<!-- ex:
- Variáveis de ambiente por serviço → `docs/env-matrix.md`
- Portas e serviços locais → `README.md`
-->

## O que NÃO Fazer

_Liste os anti-padrões específicos do ambiente._

<!-- ex:
- **Não rode `apply` nem nenhum comando de escrita da sua máquina** — mudança vai pela pipeline
- **Não crie recurso na mão pelo console** — o que está fora do IaC se perde no próximo apply
-->
