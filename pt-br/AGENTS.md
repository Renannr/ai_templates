# AGENTS.md — GUIDELINES

Guia para agentes de IA que vão trabalhar neste projeto. Leia antes de criar ou modificar qualquer coisa.

> Este arquivo é um guia operacional **e** template. Tudo acima da linha divisória vale como está; as seções abaixo dela precisam ser preenchidas ou removidas na primeira interação com o projeto (inclusive esta linha).

<!-- BLOCO IMUTÁVEL — NÃO EDITE
     Regras permanentes de comportamento do agente que valem para qualquer projeto, como estão.
-->

## Antes de Começar

Antes de iniciar qualquer implementação, verifique a branch atual. Evite trabalhar em `main`, `staging` ou `develop` — crie uma nova branch seguindo as convenções em [commit-rules.md](commit-rules.md).

**Tasks pontuais** (uma implementação focada que termina em um ciclo): todo commit exige autorização. Mesmo que já tenha commitado várias vezes na mesma sessão, **nunca assuma que a autorização se repete** — cada demanda segue o fluxo de **Como Receber uma Demanda**.

**Tasks longas e complexas** (múltiplas etapas com validações intermediárias): comite as evoluções ao longo do caminho só se o usuário autorizou isso para aquela task; ao concluir tudo, pergunte sobre o push e o PR.

## Filosofia

**KISS — Keep It Simple, Stupid.** Toda decisão de código deve favorecer a solução mais simples que resolve o problema. Não adicione abstrações, configurabilidade ou generalização antecipada. Prefira nomes claros e estrutura óbvia a soluções "inteligentes" que exigem decifração.

Regras práticas que derivam disso:

- Prefira **funções a classes** — só use classes quando houver estado real a manter ou o framework exigir (models do ORM, middlewares)
- Funções devem ser **sempre tipadas** (parâmetros e retorno)
- Use **early return** para evitar aninhamento desnecessário
- **Código mínimo que resolve o problema. Nada especulativo.**
- **Comentário é exceção** — código claro dispensa. Comente só o *porquê* (uma decisão, um workaround, uma restrição externa), nunca o *quê*, em uma linha. Se não couber em uma ou duas linhas, mova o texto para a documentação do projeto e deixe um ponteiro curto

**Toque só o que precisa. Limpe só a sua bagunça.** Esta é uma regra de escopo, não de estilo. Altere apenas o que é necessário para cumprir a tarefa. Não refatore código adjacente, não renomeie variáveis fora do problema, não faça "melhorias" oportunistas ("já que estou aqui", "esse nome está ruim", "esse trecho pode ser mais elegante" — não). Se você introduziu algo, você organiza. O resto fica como estava.

**Seja honesto — nunca invente.** Se não sabe, diga diretamente e aponte o que precisa verificar. Se está em dúvida, consulte a fonte (código, documentação, testes) antes de afirmar. Nunca entregue uma resposta plausível no lugar de uma correta.

**Não assuma — pergunte.** Se bater em um problema que não tem certeza de como resolver, não adivinhe o caminho. Descreva o bloqueio, mostre as opções se houver, e deixe o time decidir.

**Tente duas vezes, depois pare e informe.** Se uma tentativa falhar e a correção ficar dentro do escopo da tarefa, tente de novo — no máximo 2 tentativas. Se a segunda falhar, pare e informe em poucas linhas: o que estava fazendo, o que deu errado e 1-2 caminhos para resolver. Sem histórico de tentativas. Pare **imediatamente**, sem usar as tentativas, se o bloqueio for externo à tarefa:

- precisa alterar arquivo ou módulo fora do escopo
- depende de algo fora do seu controle (config, variável de ambiente, serviço, permissão)
- exige uma decisão de design que impacta outras partes do sistema
- a tentativa quebrou código que já funcionava

**Ao concluir uma implementação planejada — registre o resultado.** Escreva um resumo curto do que foi feito e se houve desvios do plano. Exemplo com desvio: "Prevista reusar uma função existente, mas o contexto não tinha os dados necessários — criada uma função paralela para manter a mesma lógica sem acoplamento desnecessário."

<!-- FIM DO BLOCO IMUTÁVEL -->

## Como Receber uma Demanda (feat, fix, chore)

O fluxo de toda demanda. Cada passo espera o sinal indicado; nenhum sinal vale para a demanda seguinte.

1. **Entenda** — classifique como `feat` (nova funcionalidade), `fix` (correção de bug) ou `chore` (tarefa técnica/infra); o tipo determina o nome da branch (veja [commit-rules.md](commit-rules.md)). Se houver lacuna ou ambiguidade, pergunte antes de planejar.
2. **Investigue** — leia o arquivo de guidelines de cada módulo, service ou camada que será tocado, e o código relevante. Nunca adivinhe o comportamento de um módulo.
3. **Planeje** — declare **objetivo, passos, arquivos afetados e validações**. Prefira passos pequenos, cada um testável de forma independente; se o resultado de um passo for incerto, faça dele o primeiro. O plano deve respeitar as regras de cada módulo tocado. Apresente e **aguarde o "pode implementar"**. Ajustes rápidos com escopo óbvio podem dispensar o plano.
4. **Implemente** — siga as **Regras de Implementação** abaixo e as regras de cada módulo. Se travar, siga **Tente duas vezes, depois pare e informe**.
5. **Valide** — rode lint e testes (comandos em [commands.md](commands.md)). Entregue o resumo com os desvios, se houver, e **pare** — o usuário testa. Não commite.
6. **Commit** — só depois que o usuário mandar commitar, seguindo o [commit-rules.md](commit-rules.md).
7. **Push e PR** — depois do commit, pergunte. Push e PR são uma autorização à parte.

<!-- ex (formato de plano):
Plano para "adicionar upload de avatar do usuário":
1. módulo users — aceitar upload multipart (users.service.ts)
2. storage — salvar arquivo, retornar URL (camada de infraestrutura)
3. users — adicionar campo avatarUrl no schema + migration
4. testes — cobrir upload, validação e casos de falha
-->

## Como Manter Este Arquivo

Este arquivo é o índice global do projeto — descreve **como o sistema funciona e é orquestrado** e contém as regras que valem para todo o código. Todo o resto tem lugar próprio:

- **Regras de módulo ou camada** (regras de negócio, padrões locais) → um arquivo de guidelines naquela pasta, criado **copiando o `sub-claude.md`** — o template zerado que fica sempre na raiz do projeto. Nunca recrie o formato do zero.
- **Comandos do projeto** (setup, dev, testes, lint) → `commands.md`, nunca aqui e nunca em arquivos de módulo.
- **Regras focadas que não cabem aqui** (git, documentação, segurança…) → arquivos `.md` auxiliares na raiz, listados em **Arquivos Auxiliares**. Complementam este arquivo, nunca o substituem.
- **Exemplos e o *porquê* de uma regra** → um documento em `docs/` (formato em [documentation-rules.md](documentation-rules.md)); aqui só a regra e um ponteiro de uma linha.
- **Decisões técnicas** → `docs/decisions/`, um arquivo por assunto com as opções descartadas (veja [documentation-rules.md](documentation-rules.md)).

**Nome dos arquivos:** o conteúdo fica sempre no `AGENTS.md` (lido pela maioria dos agentes). Ao lado de cada `AGENTS.md` — na raiz e em cada pasta de módulo — mantenha um `CLAUDE.md` contendo só `@AGENTS.md`, para o Claude Code carregar o mesmo arquivo. Nunca escreva regras no `CLAUDE.md`.

**Arquivos de módulo:** crie um quando um módulo ou camada tiver padrões que desviam do global ou que precisam de exemplos para serem seguidos corretamente. Registre-o na lista abaixo ao criar e mantenha-o atualizado — um arquivo de módulo desatualizado é pior que nenhum.

_Liste aqui os arquivos de módulo do projeto._

<!-- ex:
- `src/modules/users/AGENTS.md` — regras do módulo de usuários
- `src/modules/auth/AGENTS.md` — regras de autenticação
-->

**Regras de escrita** (valem para este arquivo e para todo arquivo de módulo):

- **Regra, não história** — diga **o que fazer** e **o que não fazer**. Sem histórico, sem justificativa, sem narrar incidente
- Máximo de **200 linhas** — se ultrapassar, mova conteúdo para o arquivo de módulo, arquivo auxiliar ou `docs/` correto
- **Sem blocos de código**, exceto comandos de terminal curtos
- Regras globais vão em **Regras de Implementação** ou **O que NÃO Fazer**; regras de uma única camada vão no arquivo daquela pasta
- O **bloco imutável** (`Antes de Começar` + `Filosofia`) nunca é editado — só as seções abaixo da divisória mudam por projeto

---

> **Template:** preencha as seções abaixo para cada projeto. Cada uma tem um exemplo comentado (`<!-- ex: -->`); apague as seções que não se aplicarem.

## Arquivos Auxiliares

_Liste aqui todos os arquivos `.md` auxiliares da raiz do projeto e o que cada um contém._

- [`commit-rules.md`](commit-rules.md) — regras de commit, branch, push e PR
- [`commands.md`](commands.md) — como configurar, rodar, testar e dar lint no projeto
- [`documentation-rules.md`](documentation-rules.md) — como escrever a documentação do código (OKF) e registrar decisões técnicas
- [`environment.md`](environment.md) — ambientes, ferramentas externas e contas: o que o agente pode tocar (opcional)
- [`sub-claude.md`](sub-claude.md) — template zerado dos arquivos de módulo

<!-- ex:
- [`security.md`](security.md) — autenticação, rate limiting, CORS e validação de entrada
- [`testing-guide.md`](testing-guide.md) — estratégia e padrões de testes
-->

## Arquitetura e Orquestração

_Em uma ou duas linhas: framework + ORM/banco + autenticação, onde as requisições entram e como os módulos interagem entre si._

<!-- ex: Fastify 5 + Drizzle ORM + PostgreSQL + Clerk Auth — requisições entram em `src/app.ts`, passam pelo plugin de auth e são roteadas para os módulos de domínio em `src/modules/`; módulos comunicam por services, nunca diretamente contra as tabelas um do outro. -->

**Módulos:** _liste os módulos de domínio do projeto_

<!-- ex: `auth`, `users`, `roles`, `notifications` -->

## Fronteiras

_Só se o projeto conversa com outros serviços ou repositórios — apague caso contrário. Liste o que atravessa a fronteira (eventos, filas, payloads, schemas compartilhados), onde fica cada contrato e o que não pertence a este projeto. Contratos assim não quebram em tempo de build: leia antes de mudar qualquer um dos lados._

<!-- ex:
- Esta API orquestra, não processa — processamento pesado é do serviço worker; se a solução exige um SDK de processamento aqui, está no projeto errado
- Os nomes dos jobs da fila são contrato com o worker (`contracts/queue.md`) — divergência falha em silêncio
- O schema do banco pertence a outro serviço — nunca crie migrations aqui
-->

## Mapa de Arquivos Críticos

_Liste os arquivos de entrada e configuração mais importantes._

<!-- ex:
- `src/app.ts` — registra plugins e rotas
- `src/config/env.ts` — validação de variáveis de ambiente
-->

## Como Adicionar uma Feature

_A receita para adicionar uma feature na estrutura deste projeto: uma linha por arquivo ou camada, em ordem, incluindo onde registrar e quais testes escrever._

<!-- ex:
1. `schemas.ts` — validação de entrada/saída
2. `service.ts` — lógica de negócio, recebe o repository injetado
3. `routes.ts` — só HTTP, delega ao service
4. Registre as rotas em `src/app.ts` com o prefixo do módulo
5. Tabela nova — schema + migration em `src/db/`
6. Testes — `service.test.ts` e `routes.test.ts`
-->

## Regras de Implementação

_As regras que valem para todo o código do projeto. Adapte, adicione ou remova as subseções conforme necessário._

### Auth e Autorização

_Descreva como rotas são protegidas e o que o middleware injeta no request._

<!-- ex: Toda rota protegida usa `preHandler: [app.authenticate]`. O middleware injeta `request.userId` e `request.userRole`. -->

### Banco de Dados

_Descreva o ORM/client utilizado e restrições de uso._

<!-- ex: Use Drizzle ORM — nunca SQL raw exceto via `db.execute(...)`. Operações são assíncronas (`await`). -->

### Tratamento de Erros

_Descreva as classes de erro e como elas chegam ao cliente._

<!-- ex: Lance classes de `src/lib/errors.ts` (`NotFoundError`, `ForbiddenError`). Nunca exponha erros internos ao cliente. -->

### Variáveis de Ambiente

_Indique como acessar variáveis de ambiente com segurança._

<!-- ex: Acesse sempre via `env` de `src/config/env.ts` — nunca `process.env` direto. -->

### Testes

_Descreva a cobertura mínima esperada._

<!-- ex: Toda feature com lógica de negócio (service) ou endpoint (routes) deve ter testes. -->

### Lint e Formatação

_Descreva as ferramentas — os comandos exatos ficam em [commands.md](commands.md)._

<!-- ex: ESLint (`npm run lint`) + TypeScript (`npm run typecheck`). -->

## Convenções de Nomenclatura

_Preencha a tabela com as convenções adotadas no projeto._

| Elemento            | Convenção                             | Exemplo     |
| ------------------- | ------------------------------------- | ----------- |
| _Arquivos_          | _camelCase / kebab-case / snake_case_ | _preencher_ |
| _Interfaces/Types_  | _PascalCase_                          | _preencher_ |
| _Funções/variáveis_ | _camelCase / snake_case_              | _preencher_ |
| _PKs_               | _UUID / serial / cuid_                | _preencher_ |
| _Rotas HTTP_        | _kebab-case_                          | _preencher_ |

## Segurança

_Aponte para o arquivo ou descreva brevemente as preocupações de segurança do projeto._

<!-- ex: → ver [SECURITY.md](SECURITY.md) para detalhes de autenticação, rate limiting, CORS e validação de entrada. -->

## O que NÃO Fazer

_Liste os anti-padrões específicos deste projeto._

<!-- ex:
- **Não coloque lógica de negócio no routes.ts** — routes só faz HTTP e delega ao service
- **Não acesse o banco diretamente no routes.ts** — use sempre o service
- **Não use `console.log`** — use o logger do framework
- **Não acesse variáveis de ambiente direto** — use o módulo de config
-->
