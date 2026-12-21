# documentation-rules.md — GUIA DE DOCUMENTAÇÃO

Guia para escrever a documentação do código neste projeto. Regra simples, retorno grande: documentação que humanos **e** agentes de IA conseguem ler sem ferramentas especiais.

## A Regra: Use OKF

**Toda a documentação do projeto deve ser escrita em OKF (Open Knowledge Format).**

OKF é um formato aberto para representar conhecimento: um diretório de arquivos Markdown com YAML frontmatter. Sem ferramenta proprietária, sem registro de schemas, sem autoridade central. Se você consegue dar `cat` em um arquivo, consegue lê-lo; se você consegue dar `git clone` em um repo, consegue distribuí-lo.

## O que é OKF?

Um bundle OKF é apenas uma pasta de arquivos Markdown. Cada arquivo é um **documento de conceito** — uma unidade de conhecimento (uma API, um módulo, uma tabela do banco, um procedimento, um runbook, uma decisão). Cada documento tem duas partes:

1. **Frontmatter YAML** — metadados estruturados. O único campo obrigatório é `type`.
2. **Corpo** — Markdown padrão (GFM). Sem sintaxe customizada.

Dois nomes de arquivo reservados organizam o bundle e não podem ser usados para documentos de conceito:

- `index.md` — lista os documentos do seu diretório, com descrições. Permite que o leitor (humano ou agente) veja o que existe antes de abrir qualquer coisa.
- `log.md` — histórico cronológico de atualizações, entradas mais recentes primeiro. Registra o que mudou e quando.

## Exemplo: estrutura do bundle

```
docs/
├── index.md          ← listagem raiz
├── log.md            ← histórico de atualizações da raiz
├── decisions/
│   ├── index.md
│   └── connection-pools.md
├── modules/
│   ├── index.md
│   ├── auth.md
│   └── payments.md
└── models/
    ├── index.md
    └── user.md
```

## Exemplo: documento de conceito

```markdown
---
type: Guide
title: Fluxo de autenticação
description: Como funcionam login, refresh de token e expiração de sessão.
tags:
  - auth
  - security
timestamp: 2026-12-21T10:00:00Z
---

# Fluxo de autenticação

Explique o conceito aqui, em Markdown puro.

- Linque para outros conceitos com links Markdown normais (caminhos relativos).
- Cite fontes externas que sustentam uma afirmação quando relevante.
```

Campos do frontmatter (apenas `type` é obrigatório):

| Campo         | Finalidade                                              |
| ------------- | -------------------------------------------------------- |
| `type`        | Que tipo de conhecimento é (ex: `Guide`, `Log`)          |
| `title`       | Nome legível por humanos                                 |
| `description` | Resumo em uma frase (usado em índices e previews)        |
| `tags`        | Strings curtas para categorização transversal           |
| `timestamp`   | Data/hora ISO 8601 da última mudança significativa      |

## Decisões Técnicas

Toda decisão técnica é registrada em `docs/decisions/`: dimensionamento (instância, pool, limite), escolha de recurso ou serviço, modelo de deploy e qualquer requisito técnico que alguém possa contestar.

- **Um arquivo por assunto**, com `type: Decision` no frontmatter
- **Conteúdo obrigatório:** data, o que foi decidido, **as opções descartadas e o porquê** — decisão sem alternativa registrada não sobrevive à primeira pessoa que discordar
- **Mudou a decisão?** Revise o arquivo existente, marcando o que mudou e por quê — nunca crie um segundo arquivo sobre o mesmo assunto
- **Comentário de código e descrição de PR apontam para a decisão**, nunca a substituem

## Quando documentar

- **Novo módulo ou camada** — crie um documento de conceito para ele.
- **Decisão técnica** — registre em `docs/decisions/` (veja **Decisões Técnicas**) e acrescente ao `log.md`.
- **Comportamento alterado** — atualize o documento afetado e acrescente ao `log.md`.

Mantenha os documentos curtos e focados: um conceito por arquivo. Se um documento crescer além de um tópico, divida-o.

## O que NÃO Fazer

- **Não escreva documentação fora do OKF** — sem `.txt` solto, sem lock-in de plataforma de docs.
- **Não crie documentos de conceito sem `type` no frontmatter** — é o único requisito rígido, e é o que torna o arquivo descobrível.
- **Não use `index.md` ou `log.md` para conteúdo de conceito** — são reservados.
- **Não duplique conhecimento** — linke entre documentos em vez de copiar texto.
- **Não registre decisão sem as opções descartadas** — nem só em comentário de código ou descrição de PR.
