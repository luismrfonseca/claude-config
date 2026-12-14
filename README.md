# claude-config

Espelho versionado de `~/.claude`, com `.gitignore` deny-by-default: só
`skills/`, `rules/`, o `README.md` e os manifestos de `.claude-plugin/` são
tracked. Tudo
o resto (credenciais, transcripts, estado local) fica de fora por omissão.

## Também é um marketplace de plugins

Skills em `~/.claude/skills/` vivem no disco de uma máquina. Sessões do Claude
Code na web correm num container efémero na cloud, que não vê esse diretório —
os skills simplesmente não existem lá.

Isso é pior do que parece quando as preferências globais mandam usá-los: as
instruções falham em silêncio. O agente não diz «não tenho o
`julia-second-brain`», faz outra coisa qualquer ou improvisa. Foi exatamente o
que aconteceu a 2026-09-21, com um `@session` pedido numa sessão web.

Os dois manifestos em `.claude-plugin/` resolvem isso sem mover nada: o repo
declara-se marketplace (`marketplace.json`) e plugin (`plugin.json`), e o
`skills/` que já existe é descoberto automaticamente.

```
.claude-plugin/marketplace.json   # catálogo — aponta para "./" (este repo)
.claude-plugin/plugin.json        # manifesto do plugin lf-skills
skills/<nome>/SKILL.md            # cada skill, auto-descoberto
```

O `plugin.json` não lista skills nenhum: acrescentar um é criar
`skills/<nome>/SKILL.md` e mais nada.

## Instalar

```bash
/plugin marketplace add https://github.com/luismrfonseca/claude-config.git
/plugin install lf-skills@lf-skills
```

Repo público — o URL HTTPS acima clona sem credenciais. Se o `owner/repo` curto
falhar com `Permission denied (publickey)`, usa esse URL.

## Rules

`rules/rules.md` é o ficheiro de rules do utilizador (`~/.claude/rules/`):
encaminhamento explícito para as skills, regras para entregáveis e o resumo de
critério de código. Carrega em todas as sessões, por isso mantém-se curto; o
conhecimento técnico fica nas `references/` das skills.

O plugin **não** instala rules: não são um componente de plugin. Numa máquina com
`~/.claude` clonado a partir deste repo chega por `git pull`; noutra, copia-se:

```bash
mkdir -p ~/.claude/rules
curl -fsSL https://raw.githubusercontent.com/luismrfonseca/claude-config/main/rules/rules.md -o ~/.claude/rules/rules.md
```

Em sessões na web o ficheiro não existe, e sem ele as skills de decisão não
disparam sozinhas: invoca-as pelo nome.

## Skills

`ai-engineering` · `architecture-tradeoffs` · `auth-rbac` · `code-patterns` · `codebase-memory` ·
`domain-architect` · `enterprise-integration` · `erp-integration` · `graphify` ·
`headroom` · `julia-second-brain` · `michael` · `nestjs` · `nextjs` ·
`orchestrator` · `ponytail` · `product-owner` · `qa-fitness` ·
`roberto-code-reviewer` · `sre-reliability`

### Skills de decisão (destiladas de livros)

`architecture-tradeoffs`, `sre-reliability`, `ai-engineering` e
`enterprise-integration` foram destiladas de *Fundamentals of Software
Architecture*, *Site Reliability Engineering*, *AI Engineering* (Huyen) e
*Solution Architecture Patterns for Enterprise*. Estão cortadas por tarefa e não
por livro. Cada uma tem um `SKILL.md` curto e `references/` por tema, com
citação de capítulo para navegação; o output final não cita os livros.

Validadas com 3 iterações de evals (com skill vs sem skill, 2 casos
NestJS/AWS cada). Na última, o delta de pass rate ficou entre +41 e +58 pontos.

**Disparam mal por si.** A otimização das descriptions (`run_loop` do
skill-creator, 5 iterações) deu recall de 0–17% com qualquer variante: o modelo
responde diretamente a perguntas de arquitetura, SRE ou LLM em vez de carregar a
skill. Invocá-las explicitamente (`/architecture-tradeoffs`) ou pôr a regra de
encaminhamento nas preferências globais.

Fronteira com as skills de domínio: código dentro do `domain-service` vai para
`domain-architect` ou `erp-integration`; estas quatro são para decisões.

### Skills de framework (NestJS, Next.js)

`nestjs` e `nextjs` vêm só de fontes primárias, lidas a 2026-12-13: o repo da
documentação do NestJS (commit `1c631a3`, v12) e a documentação que vem dentro
do pacote `next@16.5.1`. Não têm convenções de nenhum projeto.

- `nestjs` é completa: onde pôr a lógica (middleware, guard, interceptor, pipe,
  filter), scopes, shutdown e health checks, os pacotes de reliability da v12 e
  o upgrade v11→v12.
- `nextjs` é fina de propósito: manda ler a documentação instalada em
  `node_modules/next/dist/docs/` e acrescenta a checklist de self-hosting. A
  própria documentação do Next.js reporta melhores resultados com docs
  empacotados do que com skills de conhecimento.

Eval por amostra (um caso por skill, com e sem skill): qualidade igual, 7/7 e
6/6 em ambos os lados. O modelo sem skill chegou às mesmas respostas a
pesquisar a documentação. O que muda é o custo: no caso NestJS, 10 tool calls e
80 s com a skill contra 42 e 201 s sem ela; no caso Next.js, 18 e 121 s contra
30 e 192 s. Sem sinal de qualidade, não se escalou a avaliação.

Rever ao subir de major em qualquer das duas frameworks, ou ao fim de seis
meses.

### Skill de critério de código (`code-patterns`)

Catálogo próprio de regras para desenvolvimento e code review em TypeScript:
design patterns GoF (usar quando, evitar quando, forma idiomática em TS, sinais
em review), idioms de TypeScript e Clean Code, com severidade por comentário e
tags (`[GoF:…]`, `[TS:…]`, `[CC:…]`). Carrega a pedido; o resumo que vale
sempre fica nas rules do utilizador. Não foi avaliada com evals.

### Avisos

**`roberto-code-reviewer` também existe como plugin autónomo publicado na
conta.** Desinstala-o antes de instalar o `lf-skills`, senão ficas com duas
cópias do mesmo nome vindas de plugins diferentes, e a daqui deixa de receber
as atualizações que fizeres na outra sem nada avisar.

**`julia-second-brain` foi reconstruído, não recuperado.** O original não foi
encontrado em nenhuma máquina (`~/.claude/skills/` no Linux e no Windows), o que
sugere que nunca existiu como ficheiro — o comportamento vivia nas preferências
globais e cada sessão improvisava a partir delas. O que está em
`skills/julia-second-brain/SKILL.md` foi escrito a 2026-09-21 por engenharia
inversa: o template saiu da nota de 17-09 lida na íntegra, as regras das
preferências globais. A 2026-10-30 foi reescrito para o vault Obsidian
`velvetmed/segundo-cerebro` (`sessions/`, commit e push só lá), porque o Linear
deixou de ser o Segundo Cérebro a 28-09. Compara com o que esperas antes de
confiar nele.

**`ponytail-review`, `ponytail-audit` e `ponytail-debt` não são skills
separados** — `skills/ponytail/` só tem `SKILL.md`. São modos dentro do
`ponytail`.
