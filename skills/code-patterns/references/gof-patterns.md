# GoF design patterns (§1–3)

> Parte da skill `code-patterns`. A numeração (§) é a do documento original e é partilhada pelos três ficheiros de referência: §1–3 em `gof-patterns.md`, §4 em `typescript-idioms.md`, §5 em `clean-code.md`. As regras R0.x, a tabela de anti-patterns (§6) e a checklist (§7) estão no `SKILL.md`.

## 1. Creational

### 1.1 Singleton
- **Intenção:** garantir uma única instância com um ponto de acesso global.
- **Usar quando:** o recurso é de facto único por processo (connection pool, config carregada, logger).
- **Evitar quando:** o objeto tem estado mutável por request ou por utilizador, ou quando só serve como "variável global com outro nome".
- **Forma idiomática em TS:** provider com o scope default do DI container (NestJS já é singleton), ou um módulo ES que exporta a instância. **Não** implementar `getInstance()` à mão.
- **Review — sinais de problema:**
  - `private static instance` + `getInstance()` num projeto com DI → blocking se impedir mocks, senão non-blocking.
  - Singleton com estado mutável (cache sem TTL, contexto do utilizador) → blocking (fuga de dados entre requests).
  - Acesso direto ao singleton dentro de lógica de domínio (dependência escondida) → pedir injeção.

### 1.2 Factory Method
- **Intenção:** deixar que uma subclasse ou função decida que classe concreta instanciar.
- **Usar quando:** a criação depende de um discriminador (tipo, config, ambiente) e há ≥3 variantes reais, ou a criação tem lógica não trivial que não deve ficar espalhada.
- **Evitar quando:** existe uma só implementação, ou a "factory" se limita a `new X()`.
- **Forma idiomática em TS:** função `createX(kind): X` com um `Record<Kind, () => X>`; em NestJS, `useFactory` num provider.
- **Review — sinais:**
  - `switch` de construção repetido em vários sítios → suggestion: centralizar numa factory.
  - Factory com um único ramo → non-blocking: remover.
  - Factory que também executa lógica de negócio → violação de SRP.

### 1.3 Abstract Factory
- **Intenção:** criar **famílias** de objetos relacionados sem acoplar às classes concretas.
- **Usar quando:** há pelo menos duas famílias completas que têm de ser consistentes entre si (ex.: `AwsStorage` + `AwsQueue` vs `LocalStorage` + `LocalQueue`).
- **Evitar quando:** só existe uma família, ou os produtos não têm de variar em conjunto.
- **Forma idiomática em TS:** um módulo de DI por ambiente/provider que regista o conjunto de implementações.
- **Review — sinais:**
  - Mistura de implementações de famílias diferentes no mesmo fluxo (ex.: storage AWS com queue local fora de testes) → issue.
  - Abstract Factory com uma única família concreta → non-blocking, sobre-engenharia.

### 1.4 Builder
- **Intenção:** construir objetos complexos passo a passo e separar a construção da representação.
- **Usar quando:** muitos parâmetros opcionais, invariantes a validar no fim, ou construção em várias etapas (queries, payloads, fixtures de teste).
- **Evitar quando:** um object literal tipado com defaults resolve (`{ ...defaults, ...overrides }`).
- **Forma idiomática em TS:** object literal + tipo + função de validação; Builder fluente sobretudo para query builders e test data builders.
- **Review — sinais:**
  - Construtores com mais de ~4 parâmetros posicionais, sobretudo booleanos → suggestion: options object ou Builder.
  - `build()` que não valida invariantes → o Builder não acrescenta nada.
  - Builder mutável reutilizado entre chamadas → risco de estado partilhado.

### 1.5 Prototype
- **Intenção:** criar novos objetos clonando um protótipo.
- **Usar quando:** a construção é cara e os objetos diferem pouco entre si, ou é preciso copiar configurações complexas.
- **Evitar quando:** a construção é barata; nesse caso clonar só esconde dependências.
- **Forma idiomática em TS:** `structuredClone()` ou spread para estruturas planas. Atenção: spread faz shallow copy.
- **Review — sinais:**
  - Spread usado como deep clone em objetos aninhados → issue (aliasing).
  - `JSON.parse(JSON.stringify(x))` → perde `Date`, `Map`, `undefined`; sugerir `structuredClone`.

---

## 2. Structural

### 2.1 Adapter
- **Intenção:** converter a interface de uma classe noutra que o cliente espera.
- **Usar quando:** integrar SDKs externos, APIs de terceiros, sistemas legados/ERP, ou isolar o domínio de detalhes de vendor.
- **Evitar quando:** a interface externa já é estável e serve tal como está, e só há um ponto de uso.
- **Forma idiomática em TS:** classe que implementa uma interface (port) do domínio e envolve o client externo (Hexagonal: Ports & Adapters).
- **Review — sinais:**
  - Tipos do SDK externo a passar para services ou entidades de domínio → suggestion: Adapter na fronteira.
  - Adapter com lógica de negócio → issue: deve só traduzir.
  - Erros do vendor propagados sem mapeamento para erros de domínio → issue.

### 2.2 Bridge
- **Intenção:** separar uma abstração da sua implementação para que variem de forma independente.
- **Usar quando:** há duas dimensões ortogonais de variação (ex.: tipo de notificação × canal de envio) e a herança levaria a explosão combinatória (N×M classes).
- **Evitar quando:** só uma das dimensões varia na prática.
- **Forma idiomática em TS:** composição: a abstração recebe a implementação por injeção.
- **Review — sinais:**
  - Hierarquias com nomes compostos (`EmailUrgentNotification`, `SmsUrgentNotification`, `EmailDigestNotification`…) → suggestion: Bridge.

### 2.3 Composite
- **Intenção:** tratar objetos individuais e composições de objetos de forma uniforme (árvores).
- **Usar quando:** estruturas hierárquicas reais: menus, permissões aninhadas, BOMs, regras compostas (AND/OR), árvores de categorias.
- **Evitar quando:** a estrutura é plana ou tem profundidade fixa e conhecida.
- **Forma idiomática em TS:** tipo recursivo (`type Node = Leaf | { children: Node[] }`) + função recursiva, ou interface comum com `operation()`.
- **Review — sinais:**
  - `if (isGroup) … else …` repetido em vários sítios para a mesma árvore → suggestion: Composite.
  - Recursão sem limite de profundidade sobre input externo → issue (stack overflow / DoS).

### 2.4 Decorator
- **Intenção:** acrescentar responsabilidades a um objeto dinamicamente, sem herança.
- **Usar quando:** cross-cutting concerns combináveis: cache, retry, logging, métricas, autorização à volta de um service.
- **Evitar quando:** o comportamento extra é sempre obrigatório (fica melhor no próprio objeto) ou a ordem de composição gera ambiguidade.
- **Forma idiomática em TS:** wrapper que implementa a mesma interface; em NestJS, interceptors. Nota: os `@decorators` de TS são uma feature de metaprogramação e **não** são o mesmo que o pattern.
- **Review — sinais:**
  - Lógica de cache, retry e log misturada na regra de negócio → suggestion: Decorator/interceptor.
  - Decorators cuja ordem altera o resultado (ex.: cache antes de auth) sem documentação → issue (risco de segurança).
  - Cache decorator sem TTL nem invalidação → issue: decisão escondida.

### 2.5 Facade
- **Intenção:** dar uma interface simples a um subsistema complexo.
- **Usar quando:** clientes precisam de orquestrar várias chamadas de baixo nível sempre pela mesma ordem.
- **Evitar quando:** a facade se torna um god object que expõe tudo do subsistema.
- **Forma idiomática em TS:** um service de aplicação (use case) que orquestra repositórios e clients.
- **Review — sinais:**
  - Controllers a orquestrar 4+ services → suggestion: Facade / application service.
  - Facade com dezenas de métodos de domínios diferentes → issue: partir por contexto.

### 2.6 Flyweight
- **Intenção:** partilhar estado intrínseco entre muitos objetos para poupar memória.
- **Usar quando:** milhares a milhões de instâncias com dados repetidos e um problema de memória **medido**.
- **Evitar quando:** não há evidência de pressão de memória. É otimização prematura.
- **Forma idiomática em TS:** `Map` de instâncias imutáveis partilhadas (interning) e o estado extrínseco passado por parâmetro.
- **Review — sinais:**
  - Flyweight sem profiling que o justifique → non-blocking.
  - Estado partilhado mutável → blocking.

### 2.7 Proxy
- **Intenção:** um substituto que controla o acesso a outro objeto.
- **Usar quando:** lazy loading, controlo de acesso, rate limiting, remote proxy (client HTTP tipado), caching transparente.
- **Evitar quando:** um Decorator explícito comunica melhor a intenção. O Proxy controla o acesso; o Decorator acrescenta comportamento.
- **Forma idiomática em TS:** classe com a mesma interface, ou `Proxy` nativo de JS (usar com moderação: é opaco a quem lê e ao debugger).
- **Review — sinais:**
  - `new Proxy()` nativo com traps genéricos em código de negócio → non-blocking: preferir uma classe explícita.
  - Lazy proxy sem tratamento de erro na primeira carga → issue.

---

## 3. Behavioral

### 3.1 Chain of Responsibility
- **Intenção:** passar um pedido por uma cadeia de handlers até um o tratar (ou todos o processarem).
- **Usar quando:** pipelines de validação, middlewares, regras de aprovação sequenciais.
- **Evitar quando:** a ordem é fixa e curta; chamadas diretas são mais legíveis.
- **Forma idiomática em TS:** array de funções `(ctx, next) => …`; em NestJS: middleware → guards → interceptors → pipes.
- **Review — sinais:**
  - Cadeia onde nenhum handler trata o pedido e não há fallback → issue (falha silenciosa).
  - Ordem dos handlers relevante mas implícita → pedir documentação ou ordem explícita.

### 3.2 Command
- **Intenção:** encapsular um pedido como objeto (parametrizar, enfileirar, registar, desfazer).
- **Usar quando:** filas de jobs, undo/redo, audit log de ações, retries, CQRS command handlers.
- **Evitar quando:** a ação é síncrona, única e sem necessidade de enfileirar ou registar.
- **Forma idiomática em TS:** DTO serializável + handler; ou closure para casos in-process.
- **Review — sinais:**
  - Commands enfileirados que não são idempotentes → blocking (retries duplicam efeitos).
  - Command com referências não serializáveis enviado para uma queue → issue.

### 3.3 Interpreter
- **Intenção:** definir uma gramática e um interpretador para uma linguagem simples.
- **Usar quando:** DSLs pequenas e estáveis (regras de filtro, expressões de pricing).
- **Evitar quando:** a gramática é complexa (usar um parser generator ou uma lib), ou o input é externo e não confiável sem sandboxing.
- **Forma idiomática em TS:** AST como discriminated union + `evaluate()` com `switch` exaustivo (`never` check).
- **Review — sinais:**
  - `eval` / `new Function` para "interpretar" regras → blocking (injeção de código).
  - `switch` sobre o AST sem exaustividade → issue.

### 3.4 Iterator
- **Intenção:** percorrer uma coleção sem expor a sua representação.
- **Usar quando:** coleções custom, paginação, streams, datasets grandes processados de forma lazy.
- **Evitar quando:** um array já serve.
- **Forma idiomática em TS:** `[Symbol.iterator]`, generators (`function*`), `AsyncIterable` + `for await` para paginação de APIs ou cursors de BD.
- **Review — sinais:**
  - Carregar todos os registos em memória para iterar → suggestion: async iterator / stream.
  - Classe `XIterator` com `hasNext()/next()` à Java → non-blocking: usar o protocolo nativo.

### 3.5 Mediator
- **Intenção:** centralizar a comunicação entre objetos para que não se refiram uns aos outros diretamente.
- **Usar quando:** muitos componentes com interações N:N (ex.: formulários complexos, coordenação entre módulos).
- **Evitar quando:** o mediator se torna um god object com toda a lógica.
- **Forma idiomática em TS:** event bus interno / `CommandBus` / `EventBus` (NestJS CQRS).
- **Review — sinais:**
  - Services que se importam mutuamente (dependência circular, `forwardRef`) → suggestion: Mediator/eventos.
  - Mediator com regras de negócio de vários domínios → issue.

### 3.6 Memento
- **Intenção:** capturar e restaurar o estado interno de um objeto sem violar o encapsulamento.
- **Usar quando:** undo, drafts, snapshots, rollback de operações em memória.
- **Evitar quando:** o estado é grande e muda com frequência (custo de memória); considerar Event Sourcing ou diffs.
- **Forma idiomática em TS:** snapshot imutável (`Readonly<State>` + `structuredClone`).
- **Review — sinais:**
  - Snapshots sem limite de histórico → issue (memory leak).
  - Snapshot que expõe campos privados para fora → viola o propósito.

### 3.7 Observer
- **Intenção:** notificar automaticamente dependentes quando o estado de um objeto muda (pub/sub).
- **Usar quando:** desacoplar o produtor de eventos dos consumidores (domain events, UI reativa, webhooks internos).
- **Evitar quando:** o fluxo exige ordem garantida e tratamento de erro síncrono; uma chamada direta é mais honesta.
- **Forma idiomática em TS:** `EventEmitter`, `@nestjs/event-emitter`, RxJS. Para fora do processo: broker (Outbox, se precisar de consistência).
- **Review — sinais:**
  - Listeners nunca removidos → issue (memory leak, warning `MaxListenersExceeded`).
  - Erro num listener async engolido ou a derrubar o emitter → issue.
  - Evento emitido antes do commit da transação → blocking (consumidor vê dados inexistentes).
  - Lógica crítica de negócio escondida em listeners → pedir rastreabilidade.

### 3.8 State
- **Intenção:** alterar o comportamento de um objeto quando o seu estado interno muda.
- **Usar quando:** máquinas de estados reais com transições e regras por estado (encomenda, pagamento, workflow de aprovação).
- **Evitar quando:** são 2 estados com pouca lógica; um enum + guard chega.
- **Forma idiomática em TS:** discriminated union + tabela de transições (`Record<State, State[]>`) ou uma lib de state machines (XState) para casos complexos.
- **Review — sinais:**
  - `if (status === 'X' && …)` espalhado por vários services → suggestion: State / tabela de transições.
  - Transições permitidas implícitas (qualquer estado pode ir para qualquer estado) → issue.
  - Update de estado sem controlo de concorrência (optimistic lock / `WHERE status = ?`) → blocking.

### 3.9 Strategy
- **Intenção:** definir uma família de algoritmos intercambiáveis em runtime.
- **Usar quando:** ≥3 variantes de um algoritmo selecionadas por config, tenant, tipo ou feature flag (pricing, cálculo de impostos, providers de pagamento).
- **Evitar quando:** 2 variantes estáveis; um `if` é mais simples.
- **Forma idiomática em TS:** função passada como argumento, ou `Record<Key, Fn>`; em DI, injeção por token.
- **Review — sinais:**
  - `switch` crescente sobre o mesmo discriminador em múltiplos sítios → suggestion: Strategy.
  - Interface + classe para uma strategy que é uma função pura de uma linha → non-blocking: usar uma função.
  - Sem fallback para uma key desconhecida → issue.

### 3.10 Template Method
- **Intenção:** definir o esqueleto de um algoritmo numa classe base e deixar subclasses redefinir passos.
- **Usar quando:** vários processos partilham a mesma sequência com passos variáveis (importadores, exportadores, jobs ETL).
- **Evitar quando:** a herança cria acoplamento frágil; preferir composição (Strategy para os passos).
- **Forma idiomática em TS:** função de ordem superior que recebe os passos como callbacks; classe abstrata só se já for convenção do repo.
- **Review — sinais:**
  - Hierarquias com mais de 2 níveis de herança → suggestion: composição.
  - Subclasses que fazem override do método template em si → issue: quebra o pattern.

### 3.11 Visitor
- **Intenção:** acrescentar operações a uma estrutura de objetos sem alterar as classes.
- **Usar quando:** estrutura estável (AST, árvore de documento) com muitas operações diferentes (render, validar, exportar).
- **Evitar quando:** os tipos de nó mudam com frequência (cada novo tipo obriga a alterar todos os visitors).
- **Forma idiomática em TS:** discriminated union + `switch` exaustivo, ou um objeto de handlers `{ [K in Node['type']]: (n) => R }`. O double dispatch clássico raramente compensa em TS.
- **Review — sinais:**
  - `accept(visitor)` / double dispatch em TS onde um `switch` exaustivo bastava → non-blocking.
  - Falta de exaustividade (novo tipo de nó ignorado em silêncio) → issue.
