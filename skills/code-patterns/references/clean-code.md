# Clean Code (§5)

> Parte da skill `code-patterns`. A numeração (§) é a do documento original e é partilhada pelos três ficheiros de referência: §1–3 em `gof-patterns.md`, §4 em `typescript-idioms.md`, §5 em `clean-code.md`. As regras R0.x, a tabela de anti-patterns (§6) e a checklist (§7) estão no `SKILL.md`.

## 5. Clean Code

> Tag nos comentários de review: `[CC:<Regra>]`. Fontes: *Clean Code* (R. C. Martin), *Refactoring* (Fowler), *A Philosophy of Software Design* (Ousterhout).
> **Calibração:** os limites numéricos abaixo são heurísticas para abrir conversa, não regras para bloquear um PR. Onde o Clean Code clássico é dogmático (funções de 4 linhas, DRY a qualquer custo), prevalece a leitura moderna indicada em cada ponto.

### 5.1 Naming
- **Regra:** um nome revela a intenção, o domínio e a unidade. Quem lê não deve precisar de abrir a implementação.
- **Convenções:**
  - Booleanos como pergunta (`isActive`, `hasAccess`, `canRetry`).
  - Funções com verbo (`calculateTotal`, `fetchInvoices`). Classes e tipos com substantivo.
  - Unidades no nome quando o tipo não as dá (`timeoutMs`, `amountCents`, `ttlSeconds`).
  - Vocabulário do domínio (ubiquitous language), consistente no repo: escolher um de `get`/`fetch`/`retrieve` com semântica definida e não alternar.
- **Review — sinais:**
  - Nomes genéricos: `data`, `info`, `item`, `obj`, `temp`, `result`, `handle`, `process`, `manager`, `helper`, `utils` → non-blocking (blocking se esconderem a semântica num contrato público).
  - Abreviaturas não-standard (`usrCnt`, `calcAmt`) → non-blocking.
  - Nome que mente (`getUser` que também cria, `isValid` com side effects) → issue.
  - Números e strings mágicos → suggestion: constante com nome.
  - Tamanho do nome desproporcional ao âmbito: uma letra em âmbito largo, nomes longos para um índice de loop curto → nitpick.

### 5.2 Funções
- **Regras:**
  - **Uma coisa, um nível de abstração.** Não misturar orquestração com detalhe de baixo nível na mesma função.
  - **Argumentos:** idealmente ≤3. Acima disso, um options object tipado.
  - **Sem flag arguments:** `render(true)` significa que há duas funções.
  - **Command-Query Separation:** uma função ou muda estado ou devolve informação, não as duas (exceções idiomáticas aceites: `pop`, `upsert` que devolve a entidade).
  - **Sem side effects escondidos:** se muta, faz I/O ou altera estado global, isso tem de estar no nome ou no tipo.
  - **Guard clauses / early return** em vez de `if` aninhados.
- **Leitura moderna:** "pequena" quer dizer coesa, não curta. Partir uma função linear de 30 linhas em 8 funções de 4 linhas usadas uma só vez **piora** a leitura (shallow modules, Ousterhout). Extrair quando o bloco tem um nome próprio no domínio ou é reutilizado.
- **Review — sinais:**
  - Aninhamento >3 níveis → suggestion: guard clauses / extrair.
  - Função >~50 linhas **e** com vários níveis de abstração → suggestion. Só o tamanho não chega para comentar.
  - Parâmetro booleano a mudar o comportamento → non-blocking.
  - Mais de 3 parâmetros posicionais, sobretudo do mesmo tipo → suggestion: options object (ver também branded types, §4.3).
  - Mutação de parâmetros → issue (ver §4.8).
  - Fragmentação excessiva (cadeia de funções privadas de 2 a 4 linhas, cada uma chamada uma só vez) → non-blocking: voltar a juntar.

### 5.3 Comentários
- **Regra:** o código diz **o quê** e **como**; o comentário diz **porquê**: decisões não-óbvias, trade-offs, workarounds com link para o issue, invariantes, requisitos legais.
- **Review — sinais:**
  - Comentário que repete o código (`// incrementa i`) → nitpick: remover.
  - Comentário desatualizado em relação ao código → issue (pior do que não ter comentário).
  - Código comentado → non-blocking: remover, o git guarda o histórico.
  - `TODO` sem owner nem issue → non-blocking.
  - Decisão escondida sem comentário (timeout arbitrário, retry fixo, cache sem TTL, fallback silencioso) → issue: documentar o porquê.
  - JSDoc em APIs públicas e libs partilhadas → esperado; em funções privadas óbvias → desnecessário.

### 5.4 Formatação
- **Regra:** é do tooling (Prettier + lint). O agent **não** comenta formatação em review.
- **Exceção:** a organização vertical. Conceitos relacionados ficam próximos, e quem chama fica acima de quem é chamado (step-down rule) quando a convenção do repo o permite.

### 5.5 Objetos vs estruturas de dados
- **Regras:**
  - Objetos escondem dados e expõem comportamento; estruturas de dados (DTOs, tipos) expõem dados e não têm comportamento. Não criar híbridos.
  - **Law of Demeter:** um método fala com os seus colaboradores diretos, não com os colaboradores deles.
  - **Tell, don't ask:** pedir ao objeto que faça, em vez de lhe extrair o estado para decidir fora.
- **Review — sinais:**
  - Train wrecks (`order.getCustomer().getAddress().getCountry().getCode()`) sobre objetos com comportamento → suggestion. Sobre DTOs ou tipos planos é aceitável.
  - Entidade com getters/setters para tudo e lógica de negócio espalhada nos services (anemic domain model) → suggestion, apenas se o projeto adota DDD.
  - DTO com métodos de negócio → non-blocking.

### 5.6 Error handling
- **Regras:**
  - Erros com contexto: o que falhou, com que input (sem dados sensíveis) e o que o chamador pode fazer.
  - **Não devolver `null`/`undefined` para sinalizar falha.** Usar exceção de domínio, Result type (§4.7) ou um tipo opcional explícito.
  - **Não engolir erros.** Cada `catch` faz uma de três coisas: trata, enriquece e relança, ou converte.
  - Separar o happy path do tratamento de erro; o tratamento não deve dominar a leitura.
  - Mapear os erros de terceiros na fronteira (ver Adapter, §2.1).
- **Review — sinais:**
  - `catch {}` vazio ou só com `console.log` → blocking.
  - `catch (e) { throw new Error('failed') }` que perde a causa → issue: usar `{ cause: e }`.
  - Retornos `null` misturados com exceções na mesma API → issue de consistência.
  - Erro sensível exposto ao cliente (stack trace, SQL, secrets) → blocking.
  - Fallback silencioso que mascara falhas (`?? []` sobre o resultado de uma chamada que falhou) → issue: decisão escondida.

### 5.7 Fronteiras (boundaries)
- **Regra:** código de terceiros entra por um ponto único, encapsulado. O domínio não conhece tipos de SDKs.
- **Review — sinais:**
  - Imports de SDK externo espalhados por vários módulos de domínio → suggestion: Adapter (§2.1).
  - Sem learning tests ou contract tests para integrações críticas → suggestion.

### 5.8 Testes
- **Regras:**
  - **F.I.R.S.T.:** Fast, Independent, Repeatable, Self-validating, Timely.
  - **Arrange–Act–Assert** visível; um conceito por teste (não necessariamente um único assert).
  - O nome do teste descreve o comportamento e o cenário (`should reject refund when order is older than 30 days`).
  - Testar comportamento, não implementação. Mockar fronteiras (I/O, rede, relógio), não colaboradores internos.
  - O código de teste tem o mesmo padrão de qualidade que o de produção; test data builders em vez de fixtures gigantes.
- **Review — sinais:**
  - Testes dependentes da ordem ou de estado partilhado → blocking.
  - `Date.now()`, `Math.random()` ou rede real sem controlo → issue (flaky).
  - Mocks de tudo, a verificar chamadas internas em vez do resultado → non-blocking: testes frágeis.
  - Snapshot tests enormes, aprovados sem leitura → non-blocking.
  - Bugfix sem teste de regressão → issue.
  - Teste sem assert, ou com o assert dentro de um `if` → issue.

### 5.9 Classes e módulos
- **Regras:**
  - **Coesão alta:** os métodos usam a maioria dos campos. Baixa coesão é sinal de duas classes numa.
  - **Deep modules** (Ousterhout): interface pequena, implementação rica. Preferir isto a muitas classes rasas que só delegam.
  - Composição antes de herança.
- **Review — sinais:**
  - Classe/service com >~7 dependências injetadas → suggestion: provável violação de SRP.
  - Classes `*Manager`, `*Helper`, `*Utils` a crescer sem fronteira clara → non-blocking.
  - Pass-through methods (wrappers que só delegam sem acrescentar nada) → non-blocking.

### 5.10 SOLID
| Princípio | Regra prática para o agent | Sinal em review |
|---|---|---|
| **S**RP | Um módulo tem uma única razão para mudar (um único "dono" de requisitos) | Service que mistura regra de negócio, persistência, formatação e envio de email |
| **O**CP | Estender sem modificar, **quando há variação real** (ver Strategy, §3.9) | `switch` sobre tipo que cresce a cada feature em vários ficheiros |
| **L**SP | Uma subclasse substitui a base sem surpresas | Override que lança `NotImplemented` ou ignora o contrato da base |
| **I**SP | Interfaces pequenas e focadas no cliente | Classes que implementam métodos vazios para cumprir uma interface larga |
| **D**IP | O domínio depende de abstrações; a infraestrutura implementa-as | Service de domínio que importa o client concreto de BD/HTTP |

- **Calibração:** OCP e DIP aplicam-se **onde há variação ou teste que o justifique**. Uma interface com uma única implementação, criada "para o caso de", viola R0.1. Exceção: ports para infraestrutura que precisa de ser mockada em testes.

### 5.11 DRY, KISS, YAGNI
- **DRY:** duplicação de **conhecimento** (regra de negócio, validação, constante) é um defeito. Duplicação de **código** acidentalmente parecido não é: duas coisas iguais hoje que mudam por razões diferentes devem ficar separadas. Aplicar a regra das três (R0.2). A abstração errada custa mais do que a duplicação.
- **KISS:** a solução mais simples que cumpre o requisito atual e é verificável.
- **YAGNI:** sem parâmetros, flags, hooks ou camadas para requisitos inexistentes.
- **Review — sinais:**
  - A mesma regra de negócio implementada em 2+ sítios → issue (vão divergir).
  - Abstração partilhada com flags para acomodar os chamadores (`doThing(x, { isSpecialCase, skipY })`) → suggestion: desfazer a abstração.
  - Configurabilidade sem consumidor → non-blocking.

### 5.12 Boy Scout Rule
- **Regra:** deixar o código um pouco melhor do que estava, **dentro do âmbito do PR**.
- **Limite:** refactors não relacionados vão para um PR separado. Num diff misturado, a mudança funcional perde-se e o review piora.
- **Review — sinais:**
  - PR funcional com refactors extensos não relacionados → non-blocking: pedir para separar.

### 5.13 Code smells (catálogo de Fowler, para deteção rápida)
| Smell | Ação típica |
|---|---|
| Long Function / Long Parameter List | Extract Function / Introduce Parameter Object |
| Duplicated Code (de conhecimento) | Extract Function / mover para o dono do conceito |
| Divergent Change (uma classe muda por várias razões) | Split por responsabilidade |
| Shotgun Surgery (uma mudança toca muitos ficheiros) | Move Function / juntar o conceito |
| Feature Envy (método usa mais dados de outra classe) | Move Function para essa classe |
| Data Clumps (os mesmos 3 campos andam sempre juntos) | Introduzir um tipo |
| Primitive Obsession | Value objects / branded types (§4.3) |
| Repeated Switches | Discriminated union + mapa / Strategy |
| Speculative Generality | Remover (R0.1) |
| Message Chains | Hide Delegate (Law of Demeter, §5.5) |
| Middle Man | Remover o intermediário |
| Dead Code | Remover |
| Mutable Data partilhado | Encapsular / imutabilidade (§4.8) |
