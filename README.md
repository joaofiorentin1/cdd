# CDD — Compression Driven Development

> Escreva código. Guarde o raciocínio.

CDD é um fluxo de desenvolvimento em 4 etapas, com o Claude, que gera automaticamente uma árvore de conhecimento navegável junto com cada feature que você constrói.

## O problema

Você termina uma feature. O raciocínio por trás de cada decisão ficou em um chat que já se foi, ou na sua cabeça. Três meses depois — você não lembra de nada.

## A solução

O CDD comprime o *porquê* do seu código em um arquivo hierárquico `understanding.json`, navegável por uma TUI interativa.

```
project/
├── .cdd/
│   ├── context.md              ← contexto do projeto (gerado uma vez por /cdd-init)
│   └── <feature-name>/
│       ├── spec.md             ← o que a feature faz
│       ├── plan.md             ← como construí-la
│       └── understanding.json  ← árvore de conhecimento navegável
```

## As 4 etapas

| # | Etapa | Saída |
|---|-------|--------|
| 1 | **Spec** | O que a feature faz — ainda sem código |
| 2 | **Plan** | Arquivos, funções, decisões técnicas |
| 3 | **Build** | Implementação de fato |
| 4 | **Compress** | Árvore de conhecimento, navegável na TUI |

## Skills do Claude Code

Adicione as skills de `.claude/commands/` ao seu projeto e use:

| Comando | Descrição |
|---------|-------------|
| `/cdd-init` | Mapeia o codebase uma vez e salva o contexto em `.cdd/context.md` |
| `/cdd <feature>` | Executa o fluxo completo spec → plan → build → compress |
| `/cdd fix <feature>` | Modificação rápida em uma feature existente |
| `/cdd-view <feature>` | Abre a TUI para navegar no `understanding.json` |

## TUI — visualizador interativo

```bash
# Instala as dependências
uv sync

# Navega em uma feature
uv run cdd.py <feature-name>
```

**Controles:** `↑↓` navegar · `Enter` expandir/recolher · `u` marcar como entendido · `r` desmarcar · `q` sair

## Exemplo

A feature `auth-jwt` está incluída como exemplo completo — autenticação JWT com access + refresh tokens, construída do zero com CDD.

## Requisitos

- Python 3.12+
- [uv](https://github.com/astral-sh/uv)
- [Claude Code](https://claude.ai/code)

## Instalação

```bash
git clone https://github.com/joaofiorentin1/cdd
cd cdd
uv sync

# Copie as skills para o seu projeto
cp .claude/commands/cdd*.md /path/to/your/project/.claude/commands/
```
