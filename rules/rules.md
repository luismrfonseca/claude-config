# Rules — skills e código

> Origem: sessão de 2026-10-22 (quatro livros destilados em skills, 3 iterações de evals). Revisto: 2026-12-14.
> Vive em `~/.claude/rules/` e aplica-se a todos os projetos. Não leva frontmatter `paths`: sem ele carrega sempre, e há relatos de regras com `paths` ao nível do utilizador não serem carregadas.
> Este ficheiro tem regras de comportamento. O conhecimento técnico vive nas `references/` das skills (secção 3).

## 1. Encaminhamento para skills

As descriptions não fazem estas skills disparar (recall de 0–17% em qualquer variante testada). O encaminhamento é explícito:

| Pedido | Skill |
|---|---|
| Partir serviços, boundaries, sync vs async, ADR, análise de risco | `architecture-tradeoffs` |
| SLO/error budget, alertas, on-call, postmortem, retries/timeouts/overload, launch review | `sre-reliability` |
| Feature com LLM, RAG, evals, prompt injection, custo/latência de inferência | `ai-engineering` |
| Integração entre sistemas, gateway, Kafka/CDC, IAM/SSO, stack de observability | `enterprise-integration` |
| Código ou decisão num projeto NestJS: onde pôr a lógica (guard/interceptor/pipe/filter), scopes, shutdown e health checks, cron em várias instâncias, upgrade v11→v12 | `nestjs` |
| Código num projeto Next.js (App Router), upgrade, ou self-hosting em Docker | `nextjs` |
| Introduzir ou rever um design pattern, modelar tipos em TypeScript, code review de código TypeScript | `code-patterns` |

**Quando carregar.** Sempre que a resposta envolva uma decisão, uma review ou um documento, mesmo que a pergunta pareça simples: o modelo base chega muitas vezes à mesma recomendação, mas sem o método nem a correção técnica.

**Quando não carregar.** Pergunta factual que se responde numa ou duas linhas ("qual é o idle timeout por omissão do ALB?"), ou explicação de um conceito sem decisão associada.

**Quando duas se aplicam.** Carregar as duas, por esta ordem:
1. Primeiro a que decide a forma do sistema (`architecture-tradeoffs`): se a resposta for "não distribuir", o resto deixa de se aplicar.
2. Depois a que decide o mecanismo (`enterprise-integration` para o padrão de integração, `ai-engineering` para a parte de LLM).
3. `sre-reliability` por último, sobre o desenho já escolhido: SLOs, retries, alertas.
4. `nestjs` / `nextjs` só na implementação: dizem como a framework faz o que as outras decidiram. Ambas mandam ler primeiro a versão instalada no `package.json`; o que sabem de memória sobre estas frameworks é anterior à versão em uso.

**Fronteira com as skills de domínio.** Quando o projeto tem skills próprias para o seu código (no `domain-service`: `domain-architect` e `erp-integration`), a implementação vai para essas. As quatro primeiras são para decisões, em qualquer projeto; `nestjs` e `nextjs` são conhecimento de framework e `code-patterns` é critério de código (secção 4); nenhuma traz convenções de um repo, e as convenções do repo prevalecem sobre elas.

## 2. Entregáveis (análises, reviews, ADRs, design docs, postmortems)

- **Sem proveniência no output.** As citações de livro e capítulo existem nas references para navegação. Só aparecem se o utilizador perguntar de onde vem a regra.
  - Mau: "Usar choreography (SolArch ch. 5 §3) (practice, not from book)."
  - Bom: "Usar choreography: cada consumidor reage ao evento e nenhum serviço central conhece o fluxo todo."
- **Jargão dos livros traduzido.** Se o termo ficar, define-se numa frase na primeira ocorrência.
  - Mau: "`reminders` é um quantum separado."
  - Bom: "`reminders` tem de poder fazer deploy, escalar e falhar sem arrastar o resto."
- **Suposições marcadas como suposições.** O que não foi dito pelo utilizador não se escreve como facto sobre o sistema, a equipa ou o incidente.
  - Mau: "Hoje nada na cadeia é idempotente."
  - Bom: "Suposição: as chamadas ao PSP não levam idempotency key. Confirmar no cliente HTTP do módulo de pagamentos."
- **Aritmética mostrada e coerente.** Output tokens × tempo por token + TTFT reproduz a latência observada; a fórmula de sizing bate com o número recomendado; cada linha de uma tabela de custos deriva da anterior.
- **Uma recomendação diz o que perde.** Comparar pelo menos duas alternativas e indicar o que mudaria a decisão.
- **Desconhecidos ficam como `[TBD]`**, não inventados.

## 3. Regras técnicas

Não vivem aqui. Estão nas references das skills, para haver uma só fonte e para não ocuparem contexto em todas as sessões:

| Tema | Ficheiro |
|---|---|
| Deadlines, retries, load shedding, gotchas de ALB/ECS, Node e `pg` | `sre-reliability/references/overload-and-cascading-failures.md` |
| Alertas, burn rate, gotchas de CloudWatch, ordem de migração de alertas | `sre-reliability/references/monitoring-and-alerting.md` |
| Kafka, SQS FIFO, outbox/inbox, single writer, SCA em fluxos assíncronos, push channels | `enterprise-integration/references/event-driven.md` |
| Feeds legacy (HL7/MLLP), ACK vs confirmação, reconciliação por batch | `enterprise-integration/references/api-management.md` |
| Retrieval em Postgres (pgvector, full-text, identificadores) | `ai-engineering/references/rag-and-agents.md` |
| Tamanho do eval set, gates com ruído, AI judge | `ai-engineering/references/evaluation.md` |
| TTFT/TPOT, prompt caching, routing de modelos | `ai-engineering/references/inference-optimization.md` |

Cada um destes ficheiros termina com um "Verification log" (verificado a 2026-12-13) que dá o estado de cada regra:

- `docs` ou `test`: confirmada na documentação do fornecedor ou reproduzida localmente. Pode sustentar uma decisão.
- `secondary`, `partial` ou `absent`: só fontes de terceiros, só parte confirmada, ou funcionalidade não encontrada na documentação. No entregável escreve-se como suposição a confirmar.
- Uma regra com mais de seis meses desde a verificação volta a confirmar-se antes de sustentar uma decisão de produção: quotas, defaults e estado de manutenção de bibliotecas mudam.

## 4. Código: patterns, TypeScript e Clean Code

Origem: catálogo de 2026-12-14 (GoF + TypeScript idioms + Clean Code). O catálogo completo está na skill `code-patterns`; aqui fica só o que vale em qualquer sessão. Se os dois textos divergirem, vale o da skill.

**Regras globais** (o ID serve de tag em review, por exemplo `[R0.5]`):

- **R0.1** Problema primeiro, pattern depois: só entra quando o problema existe hoje no código.
- **R0.2** Regra das três: abstrair à terceira variação real. Com duas, um `if`/`switch` legível chega.
- **R0.3** Idioma da linguagem antes do pattern clássico: em TS, funções, closures, generators ou o DI container.
- **R0.4** Reutilizar o que existe: procurar primeiro a implementação ou convenção equivalente no repo.
- **R0.5** Não nomear por nomear: `*Factory`, `*Strategy`, `*Visitor` só quando o código cumpre o pattern.
- **R0.6** Custo explícito: ao propor um pattern, dizer numa frase o que se ganha e o que se paga.
- **R0.7** Em review, sobre-engenharia é tão grave como acoplamento.

**Antes de escrever código TypeScript:**

1. Input externo (request, env, resposta de API, mensagem de queue, `JSON.parse`) passa por parse com schema na fronteira.
2. Zero `any`, `as` sem prova, `!` e `@ts-ignore`; não enfraquecer `strict` nem o lint.
3. Nenhuma promise por aguardar ou tratar; nenhum `catch` que engole o erro ou perde a causa.
4. Os nomes revelam a intenção e a unidade; cada função faz uma coisa a um só nível de abstração.
5. Decisão escondida (timeout, retry, cache sem TTL, fallback silencioso) fica documentada no código.
6. Comportamento novo tem teste; bugfix tem teste de regressão.

**Quando carregar a skill.** Antes de introduzir uma abstração ou um pattern, ao modelar tipos com variantes, e em qualquer code review de TypeScript. Se o review for do `roberto-code-reviewer`, o formato do relatório é o dele; a `code-patterns` dá o critério, a severidade e as tags. Não comentar formatação: é do tooling.

## 5. Trabalho pesado (subagentes, evals, loops longos)

- Antes de lançar fan-out de subagentes ou um loop de otimização, dizer o custo estimado: número de runs e ordem de grandeza de tokens ou chamadas.
- Correr primeiro uma amostra pequena (um caso, uma iteração). Só escalar se a amostra mostrar sinal.
- Definir à partida o critério de paragem. Um loop que não melhora em duas iterações pára.
- Um resultado negativo regista-se com os números, não se esconde nem se repete com outra variante à espera de sorte.
- Guardar o estado em disco à medida que as runs terminam (timings, outputs), para uma interrupção por limite de sessão não obrigar a repetir.

## 6. Criar skills a partir de fontes (livros, docs)

- Cortar por tarefa, não por fonte. Ninguém pede "aplica o livro X".
- `SKILL.md` curto (workflow, regras de decisão, mapa das references) e `references/` por tema, carregadas só quando preciso.
- Síntese própria com citação ao nível da secção; nunca copiar passagens.
- Retirar o que é específico de um vendor ou interno de uma empresa; ficar com o padrão.
- Não duplicar o workflow de skills genéricas já instaladas. O valor está nos critérios, fórmulas, checklists e anti-patterns concretos.
- Description com no máximo 1 024 caracteres, com linha de fronteira para skills vizinhas.
- Assertions de eval testam correção técnica e outcomes, não presença de tópicos. Uma assertion por verificação.
- A baseline sem skill pode ser reutilizada entre iterações; a run com skill repete-se sempre que a skill muda.
- Uma correção feita depois da última iteração conta como não testada até haver nova run.
- Os subagentes das evals herdam preferências e memória do utilizador e podem introduzir contexto que não está no prompt.

## 7. Repos e distribuição

- Nunca commitar `CodeReview.md` nem `commit-message.md`. Verificar o stage antes de cada commit.
- Uma skill tem uma só fonte. Cópia no plugin `lf-skills` e em `.claude/skills/` de um repo cria duas versões com o mesmo nome; a do repo ganha e deixa de receber correções.
- `claude-config` é `.gitignore` deny-by-default: só `skills/`, `rules/`, `README.md` e `.claude-plugin/` são tracked. Este ficheiro vive lá em `rules/rules.md`; o plugin não o instala, por isso chega a uma máquina por `git pull` em `~/.claude` ou por cópia. Skill nova = `skills/<nome>/SKILL.md`, mais bump de versão em `plugin.json` e `marketplace.json`.
- Alterações a skills partilhadas entram por branch e PR, não por push direto a `main`.
- Notas de sessão vão para `segundo-cerebro/sessions/`, nunca para o Linear nem diretamente para `concepts/` ou `kb/`. Sem acesso ao vault, entrega-se a nota como ficheiro.

## 8. Manutenção deste ficheiro

- **Entra** uma regra que veio de uma falha real (uma eval, um incidente, uma correção repetida do utilizador) e que muda o comportamento. Leva a origem numa frase.
- **Não entra** conhecimento técnico (vai para a reference da skill, com data e estado de verificação) nem nada que já esteja nas preferências globais.
- **Sai** uma regra quando a fonte muda, quando é contrariada por uma decisão posterior, ou quando passa seis meses sem ter sido relevante.
- Rever a data do topo em cada alteração. Regras técnicas nas references levam a data em que foram verificadas, ou a indicação de que não foram.
