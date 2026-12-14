# TypeScript idioms (§4)

> Parte da skill `code-patterns`. A numeração (§) é a do documento original e é partilhada pelos três ficheiros de referência: §1–3 em `gof-patterns.md`, §4 em `typescript-idioms.md`, §5 em `clean-code.md`. As regras R0.x, a tabela de anti-patterns (§6) e a checklist (§7) estão no `SKILL.md`.

## 4. TypeScript idioms

> Tag nos comentários de review: `[TS:<Idiom>]`. Estes idioms têm precedência sobre a forma clássica GoF sempre que resolvam o mesmo problema (R0.3).

### 4.0 Baseline obrigatória (verificar antes de rever código)
- **tsconfig:** `strict: true` + `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, `noFallthroughCasesInSwitch`. Base recomendada: `@tsconfig/bases` para o runtime alvo.
- **Lint:** `typescript-eslint` com `strict-type-checked` + `stylistic-type-checked`.
- **Format:** Prettier. Não comentar formatação em review: é trabalho do tooling.
- **Review:**
  - PR que desliga flags de `strict` ou adiciona `// eslint-disable` / `@ts-ignore` sem justificação → blocking.
  - `@ts-ignore` → pedir `@ts-expect-error` com um comentário a explicar (falha quando o erro deixar de existir).
- **Exceção conhecida:** projetos NestJS precisam de `experimentalDecorators` + `emitDecoratorMetadata`. Não sinalizar.

### 4.1 Discriminated unions + exhaustive check
- **Intenção:** modelar variantes mutuamente exclusivas e obrigar o compilador a cobrir todas.
- **Usar quando:** estados, eventos, resultados, nós de AST, qualquer "tipo com variantes".
- **Forma:**
  ```ts
  type Payment = { kind: 'card'; last4: string } | { kind: 'mbway'; phone: string };
  switch (p.kind) {
    case 'card': …; break;
    case 'mbway': …; break;
    default: { const _exhaustive: never = p; throw new Error(`Unhandled: ${JSON.stringify(_exhaustive)}`); }
  }
  ```
- **Review — sinais:**
  - Objeto com campos opcionais que só fazem sentido em combinações (`cardNumber?`, `phone?`, `type`) → suggestion: discriminated union.
  - `switch` sobre um discriminador sem `never` no `default` → issue.
  - Verificar o tipo com `'field' in obj` quando existe um discriminador → non-blocking.

### 4.2 Parse, don't validate
- **Intenção:** converter input não confiável num tipo válido na fronteira, uma única vez.
- **Usar quando:** request bodies, query params, env vars, respostas de APIs externas, mensagens de queue, `JSON.parse`.
- **Forma:** schema (Zod/Valibot ou equivalente já usado no repo) + `type T = z.infer<typeof Schema>`. Em NestJS, seguir a convenção existente (`class-validator` ou pipe de Zod), sem misturar as duas.
- **Review — sinais:**
  - `JSON.parse(x) as T` ou `res.json() as T` → blocking em fronteiras externas.
  - Tipo escrito à mão em paralelo com o schema → issue (deriva de tipos).
  - Validação repetida em camadas internas → non-blocking: validar na fronteira e confiar no tipo.
  - `process.env.X!` espalhado pelo código → suggestion: um módulo de config validado no arranque.

### 4.3 Branded types
- **Intenção:** distinguir valores com a mesma representação primitiva (IDs, montantes, emails validados).
- **Usar quando:** funções recebem vários IDs `string` ou valores monetários `number` que podem ser trocados por engano.
- **Evitar quando:** o tipo só circula num sítio. Nesse caso o custo de construção não compensa.
- **Forma:** `type UserId = string & { readonly __brand: 'UserId' }`, criado **só** por uma função de parse/validação.
- **Review — sinais:**
  - Assinaturas como `(userId: string, clinicId: string, orderId: string)` → suggestion.
  - `as UserId` fora da função construtora → issue: anula a garantia.

### 4.4 `as const` + `satisfies` em vez de `enum`
- **Intenção:** constantes tipadas, sem código gerado em runtime e com inferência preservada.
- **Forma:**
  ```ts
  export const Status = { Draft: 'draft', Sent: 'sent' } as const;
  export type Status = (typeof Status)[keyof typeof Status];
  const config = { retries: 3, timeoutMs: 5000 } satisfies RetryConfig;
  ```
- **Review — sinais:**
  - `enum` numérico → issue (aceita qualquer `number`, reverse mapping confuso).
  - `enum` de strings em código novo → non-blocking, salvo se for convenção do repo (R0.4).
  - `const x: Config = {…}` quando a inferência literal é necessária a seguir → suggestion: `satisfies`.
  - Incompatível com `erasableSyntaxOnly` / type stripping do Node: `enum`, `namespace` e parameter properties. Só conta em projetos que usam type stripping. Em NestJS as parameter properties (`constructor(private readonly x: X)`) são a convenção de injeção e o build passa pelo compilador: não sinalizar.

### 4.5 Narrowing: type guards e assertion functions
- **Intenção:** estreitar tipos com prova em runtime em vez de os afirmar.
- **Forma:** `function isX(v: unknown): v is X`, `function assertX(v: unknown): asserts v is X`.
- **Review — sinais:**
  - `as T` para converter `unknown`/`any` → issue (exceto em testes e no resultado de um parse).
  - Non-null assertion `!` → issue; pedir uma guard ou um tratamento explícito do `undefined`.
  - Type guard cuja implementação não verifica o que o predicado promete → blocking (mente ao compilador).
  - `as unknown as T` → blocking salvo justificação escrita.

### 4.6 `unknown` em vez de `any`
- **Intenção:** forçar o narrowing antes de usar valores de tipo desconhecido.
- **Review — sinais:**
  - `any` explícito → issue. `any` implícito → o lint/tsconfig deveria apanhar; verificar a baseline.
  - `catch (e)` tratado como `Error` sem verificação → issue: `if (e instanceof Error)`, ou normalizar.
  - Generics com `any` como default (`<T = any>`) → non-blocking: usar `unknown`.

### 4.7 Result types para erros esperados
- **Intenção:** tornar falhas previsíveis parte do tipo de retorno; `throw` fica para o que é excecional.
- **Usar quando:** falhas de negócio esperadas (validação, "não encontrado", saldo insuficiente, recusa de um provider externo).
- **Evitar quando:** o projeto já usa exceções de domínio + exception filters de forma consistente (NestJS). Não misturar os dois modelos no mesmo módulo.
- **Forma:** `type Result<T, E> = { ok: true; value: T } | { ok: false; error: E }`, ou uma lib (`neverthrow`) se já existir no repo.
- **Review — sinais:**
  - `throw` para controlar o fluxo normal de negócio → suggestion.
  - Result cujo `ok: false` é ignorado pelo chamador → issue.
  - Dois modelos de erro no mesmo módulo → issue de consistência.

### 4.8 Imutabilidade nas fronteiras
- **Intenção:** impedir mutações inesperadas de inputs e de estado partilhado.
- **Forma:** `readonly` em propriedades, `ReadonlyArray<T>` / `readonly T[]` e `Readonly<T>` nos parâmetros de funções públicas.
- **Review — sinais:**
  - Função que muta o array/objeto recebido sem o declarar → issue.
  - `.sort()` / `.reverse()` sobre inputs → usar `toSorted()` / `toReversed()` (ES2023).

### 4.9 Derivar tipos em vez de duplicar
- **Intenção:** uma única fonte de verdade para cada forma de dados.
- **Forma:** `Pick`, `Omit`, `Partial`, `ReturnType`, `Parameters`, `Awaited`, `z.infer`, tipos gerados por ORM/OpenAPI.
- **Review — sinais:**
  - DTO que copia campos da entidade à mão → suggestion: derivar.
  - Tipo de resposta da API escrito à mão quando há um spec OpenAPI → suggestion: gerar.
- **Limite:** tipos derivados com 3+ níveis de utility types aninhados → non-blocking: dar um nome intermédio por legibilidade.

### 4.10 Template literal e mapped types
- **Intenção:** tipar strings estruturadas (nomes de eventos, rotas, chaves de i18n) e transformar tipos.
- **Usar quando:** há um conjunto finito e conhecido de chaves que hoje são `string` livre.
- **Evitar quando:** o resultado é type-level programming ilegível para a equipa. A complexidade dos tipos também é custo (R0.6).
- **Review — sinais:**
  - `emit(event: string)` com um conjunto fixo de eventos → suggestion: `` `${Entity}.${Action}` ``.
  - Tipos condicionais recursivos sem um teste de tipos (`expectTypeOf`, `tsd`) → non-blocking.

### 4.11 Módulos e organização
- **Review — sinais:**
  - `namespace` em código novo → issue: usar ES modules.
  - Barrel files (`index.ts`) que reexportam tudo e causam ciclos ou matam o tree-shaking → non-blocking.
  - `export default` → non-blocking: preferir named exports (refactor e auto-import mais fiáveis), salvo onde a framework o exige.
  - `import type` em falta para imports só de tipos (com `verbatimModuleSyntax`) → o lint deve apanhar.

### 4.12 Async
- **Review — sinais:**
  - Promise não aguardada nem tratada (floating promise) → blocking (`@typescript-eslint/no-floating-promises`).
  - `await` dentro de um loop para operações independentes → suggestion: `Promise.all` / `Promise.allSettled` com limite de concorrência.
  - `async` em função sem `await` → non-blocking.
  - `Promise.all` sobre input sem limite (ex.: milhares de chamadas HTTP) → issue: limitar a concorrência.
