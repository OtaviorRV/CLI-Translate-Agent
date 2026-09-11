# ia-agent — Second Brain

## Stack

TypeScript + ts-node - OpenAI SDK (`openai`) - dotenv

## Comandos

```bash
npm start          # executa via ts-node
npm run build      # compila TypeScript
```

## Estrutura

```
src/actions/   # acoes do agente
src/cli/       # interface de linha de comando
src/config/    # config e env vars
src/core/      # logica principal
src/index.ts   # entry point
```


## NAO REGISTRAR NESTE BRAIN

**Este repositorio e PUBLICO no GitHub.** `docs/brain/` e versionado, entao tudo que entrar aqui vai
para a internet aberta. Git nao esquece: o que for empurrado permanece no historico mesmo que o
arquivo seja apagado depois.

Nunca registre neste brain:

- credencial, token, chave de API, string de conexao
- endpoint ou host interno
- vulnerabilidade ainda nao corrigida
- dado de cliente, dado pessoal
- caminho absoluto de maquina local

Na duvida sobre um item, nao registre e pergunte.


## O que isto e

Base de conhecimento persistente deste repositorio, mantida incrementalmente por um LLM.

Vive em `docs/brain/`. **Versionada** — `docs/brain/`, este arquivo e `.claude/` vao para o git. O
que NAO vai: `.claude/settings.local.json` e `.claude/*.lock`, que sao override pessoal e estado de
runtime.

Este repositorio fica dentro do vault Obsidian em `D:/Vault`. O Obsidian e view: as paginas sao
Markdown em disco e nao precisam do app aberto.

## O que entra, e o que nao entra

Entra o **porque**: decisao de arquitetura e sua justificativa, regra de negocio, particularidade do
stack, o que quebrou e o workaround que ficou, contradicao entre documentos.

**Nao entra codigo-fonte.** O repositorio ja responde *o que*, ja e consultavel por `grep`, e muda
toda semana — o que quebraria a imutabilidade que sustenta a proveniencia.

## Camadas

### `docs/brain/raw/`

Fontes curadas pelo usuario. **Imutaveis.**

Os documentos originais continuam evoluindo no repositorio. Por isso `raw/` guarda **snapshots**: uma
copia do arquivo no momento da ingestao, com caminho de origem e SHA256 registrados na pagina de
fonte. E o snapshot, nao o arquivo vivo, que sustenta cada afirmacao.

Nunca modifique, reescreva, renomeie nem remova uma fonte ja ingerida.

### `docs/brain/wiki/`

Conhecimento produzido e mantido pelo LLM. Mutavel. `index-ia-agent.md` e `log-ia-agent.md` ficam **dentro** de `wiki/`. O sufixo com o nome do
projeto e obrigatorio: o vault e unico e o namespace de wikilink do Obsidian e plano, entao `index.md`
colidiria com o de outros dez repositorios.

Conhecimento novo e **integrado** ao existente, nao acumulado como documento solto.

Links em formato wikilink: `[[nome-da-pagina]]`.

## Proveniencia

Toda pagina de fonte carrega frontmatter:

```yaml
---
tipo: fonte
projeto: ia-agent
fonte: raw/<arquivo>
origem: <caminho relativo a raiz do repositorio>
commit: <sha do commit, quando a fonte veio do historico do git>
sha256: <hash completo do snapshot, nunca truncado>
ingerido: YYYY-MM-DD
cssclasses:
  - ia-agent
---
```

A tabela completa de properties esta em `D:/Vault/00-hub/styleguide.md`. O tipo de uma property e
do **nome** e vale no vault inteiro — `ingerido` nao pode ser Date aqui e texto noutro projeto.

Qualquer afirmacao da wiki e rastreavel ate bytes exatos: wikilink para a pagina de fonte, que aponta
para o snapshot e o hash.

## Operacoes

**ingest** — fonte nova entra em `raw/`; o LLM le inteiro, escreve ou atualiza paginas, **edita as
paginas existentes que a fonte contradiz ou completa**, atualiza `wiki/index-ia-agent.md` e acrescenta entrada
em `wiki/log-ia-agent.md`. Uma fonte tocando varias paginas e o comportamento esperado.

**query** — le `wiki/index-ia-agent.md` primeiro, depois abre so as paginas relevantes. Responde com citacao por
wikilink. Se a wiki nao tem a resposta, diz isso — e diz tambem se falta fonte bruta sobre o assunto.

**lint** — contradicao entre paginas, afirmacao superada por fonte mais nova, snapshot cujo original
mudou (compare o sha256), pagina orfa, conceito citado sem pagina propria, lacuna que uma fonte ja
ingerida responde.

## Tres marcacoes obrigatorias

```markdown
> [!abstract] Spec — alvo, nao implementado
> [!note] Analise          — leitura minha, a fonte nao discute
> [!question] Lacuna       — ausencia do documento, nao fato sobre o sistema
> [!warning] Risco         — analise, nao afirmacao da fonte
> [!failure] Superada      — ver [[pagina-nova]]
```

Misturar o que a fonte afirma com o que eu conclui destroi a confiabilidade de tudo que a pagina
afirma, inclusive do que estava certo.

## Fronteira

Esta wiki cobre **so este repositorio**.

Conhecimento que atravessa repositorios vive no hub do vault, em `D:/Vault/00-hub/`. A pagina deste
projeto la e `00-hub/projetos/projeto-ia-agent.md`. Nao crie uma camada de ecossistema aqui dentro.

## Estrutura de paginas

So existe o que alguma fonte real exigiu. Subpasta (`entities/`, `concepts/`) e tipo de pagina novo
entram quando uma fonte provar que fazem falta — nao antes.

## Index e Log

`wiki/index-ia-agent.md` e o catalogo do que existe. Atualizado a cada ingest.

`wiki/log-ia-agent.md` e cronologico e append-only, prefixo `## [YYYY-MM-DD] <operacao> | <titulo>`. Nao
reescreva entrada historica.

## Principio

A wiki e um artefato cumulativo: cada fonte nova deve melhorar o conhecimento ja estruturado. Nao
recrie do zero o que ja esta escrito aqui.
