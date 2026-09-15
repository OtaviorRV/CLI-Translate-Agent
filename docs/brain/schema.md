---
tipo: schema
projeto: ia-agent
gerado-da-rule: 2026-09-15
---

# Schema do Second Brain — ia-agent

Padrão LLM Wiki de Andrej Karpathy (gist `karpathy/442a6bf555914893e9891c11519de94f`). Este arquivo diz ao agente, de qualquer harness, como a wiki deste projeto é estruturada e mantida. Evolua junto com o projeto e registre as mudanças no log.

## Camadas

- `docs/brain/raw/`: fontes curadas pelo humano. Imutáveis. O agente lê e nunca escreve.
- `docs/brain/wiki/`: páginas do agente. Ele cria, atualiza, mantém referências cruzadas e consistência.
- Este arquivo: estrutura, convenções e workflows.

## Estrutura

```text
docs/brain/
├── schema.md
├── raw/
└── wiki/
    ├── index-ia-agent.md   tipo: indice
    ├── log-ia-agent.md     tipo: log
    ├── sources/             tipo: fonte
    ├── entities/            tipo: entidade (inclui ia-agent-harness)
    ├── concepts/            tipo: conceito
    └── synthesis/           tipo: sintese
```

- O destino de uma página vem do `tipo:` do frontmatter.
- Nomes únicos no vault: índice e log com sufixo do projeto; nome genérico prefixado com o projeto.
- Toda página indica `projeto: ia-agent`, ou `projeto: transversal`.

## Ingest

1. Snapshot da fonte em `raw/`, nunca o arquivo vivo. `sha256` completo no frontmatter da página de fonte, conferido byte a byte.
2. Leia a fonte inteira. Discuta os pontos-chave com o usuário antes de arquivar. Uma fonte por vez; lote só se o usuário pedir, registrado em *Convenções Deste Projeto*.
3. Página de fonte em `sources/` com o *porquê*, não um índice dos títulos.
4. Pessoa, produto, serviço, repositório ou tabela tratado como coisa própria: `entities/`. Ideia, decisão, padrão ou regra de negócio que sobrevive à fonte: `concepts/`. Uma fonte pode tocar 10 a 15 páginas; uma só indica decomposição não feita.
5. Integre nas páginas existentes. Onde a fonte contradiz uma página, edite a página velha e marque a contradição nela.
6. Conhecimento que não pertence a uma fonte isolada: `synthesis/`.
7. Atualize referências cruzadas, índice e log (`## [YYYY-MM-DD] ingest | <titulo>`). Relate o que escreveu, editou e as lacunas. Não commite sem pedir.

Não entra em `raw/`: código-fonte. A wiki guarda o *porquê*.

## Query

1. Leia o índice primeiro, depois só as páginas relevantes. Não releia `raw/`.
2. Responda com citação por wikilink. Diferencie conhecimento consolidado de inferência nova.
3. Se a wiki não tem a resposta, diga isso. Não complete com conhecimento geral.
4. Resposta boa e reutilizável volta como página em `synthesis/`, ligada no índice. Não salve toda resposta de chat.

## Lint

Procure: contradição, página órfã, afirmação superada, referência faltando, conceito sem página, lacuna preenchível por busca web, `sha256` que não confere, original que mudou, `tipo:` fora da subpasta, afirmação sem fonte, link quebrado ou ambíguo, duplicata, inconsistência, harness desatualizado, import quebrado no `CLAUDE.md`. Relate por severidade e ofereça correção item por item. Não corrija em massa sem confirmação.

## Evidência e Marcações

```markdown
> [!failure] Superada — ver [[pagina-nova]]
> [!abstract] Spec — alvo, não implementado
> [!note] Análise — leitura do agente, a fonte não discute
> [!question] Lacuna — ausência do documento, não fato sobre o sistema
> [!warning] Risco — análise, não afirmação da fonte
```

- Separe o que a fonte afirma do que o agente concluiu.
- Contradição: mantenha as duas versões com origem e data. Não force consenso.
- Nome de pasta não prova comportamento. Leia os arquivos antes de documentar.

## Harness

- O harness deste projeto está mapeado em `wiki/entities/ia-agent-harness.md`.
- O brain não altera arquivos do harness.

## Sessões

- Continuidade entre sessões do Claude Code fica em `.claude/sessions/sessao.md` (4 resumos e o contexto completo da última sessão), local e não versionada.
- Da sessão, só sobe para a wiki a decisão ou o conhecimento com evidência, pelas operações acima.

## Convenções Deste Projeto

<Exceções e convenções locais. Vazio até existir necessidade concreta.>
