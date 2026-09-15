---
tipo: entidade
projeto: ia-agent
repositorio: ia-agent
harness: Claude Code
criado: 2026-09-15
cssclasses:
  - ia-agent
---

# ia-agent — repositorio e harness

CLI em Node.js e TypeScript que resume, reescreve e traduz textos com a API da OpenAI (`openai`, `dotenv`, `ts-node`).

Mapa, nao copia. O brain nao altera os arquivos do harness.

## Harness

```text
CLAUDE.md                          importa docs/brain/schema.md                        verificado 2026-09-15
.claude/settings.json              ask para Edit(docs/brain/raw/**)                     verificado 2026-09-15
.claude/sessions/sessao.md         camada de sessão, local, em .git/info/exclude       verificado 2026-09-15
```

## Como o harness foi identificado

Nenhum arquivo de agente versionado existia na verificação. O harness foi montado no bootstrap, conforme *Projeto Sem Harness*: `CLAUDE.md` importa o schema e `.claude/settings.json` pede confirmação antes de editar `docs/brain/raw/`.

## Fontes ingeridas deste repositorio

Nenhuma.
