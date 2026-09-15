---
tipo: log
projeto: ia-agent
criado: 2026-09-15
cssclasses:
  - ia-agent
---

# Wiki Log

Cronologico e append-only. Nao reescreva entrada historica: quando uma conclusao cai, a entrada nova
derruba a antiga e diz que derrubou.

O prefixo e fixo, para o log ser consultavel com ferramenta simples:
`grep "^## \[" log-ia-agent.md | tail -5`

## [2026-09-15] bootstrap | brain criado do zero pela regra atual

Estrutura criada: `schema.md`, `raw/`, `sources/`, `entities/`, `concepts/`, `synthesis/`, [[index-ia-agent]],
este log e [[ia-agent-harness]]. Nenhuma fonte ingerida.

O brain anterior, de 2026-09-11, foi descartado por decisão do usuário: a arquitetura dele não seguia a
regra atual. Nada dele foi reaproveitado.
