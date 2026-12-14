---
name: code-patterns
description: Regras para decidir e rever design patterns (GoF), idioms de TypeScript e Clean Code em projetos TypeScript/Node.js (NestJS). Usar em desenvolvimento antes de introduzir uma abstração (Factory, Strategy, Builder, Adapter, Decorator, State, Observer...), ao modelar tipos (discriminated unions, branded types, parse com schema, Result types, `as const`/`satisfies`), e em code review para detetar pattern mal aplicado, sobre-engenharia, `any`/`as` sem prova, floating promises, erros engolidos, code smells ou violações de SOLID. Usar também quando o pedido é "isto devia ser uma Strategy?", "faz review deste PR", "este service está a ficar grande", "como tipo isto?". Dá o critério (usar quando / evitar quando / forma idiomática em TS / sinais em review) e a severidade de cada comentário.
---

# Code patterns: GoF, TypeScript idioms e Clean Code

Âmbito: regras para usar em **desenvolvimento** (decidir se aplica um pattern) e em **code review** (detetar um pattern mal aplicado, aplicado a mais ou em falta). Stack de referência: TypeScript / Node.js (NestJS). Os princípios valem para qualquer linguagem OO.

## Como usar

1. Ler as regras globais (§0) abaixo. Prevalecem sobre tudo o resto.
2. Abrir só a referência de que a tarefa precisa:

| Preciso de | Ficheiro | Secções |
|---|---|---|
| Decidir ou rever um pattern clássico (creational, structural, behavioral) | `references/gof-patterns.md` | §1–3 |
| Tipos, narrowing, parse de input, erros como valores, async, tsconfig/lint | `references/typescript-idioms.md` | §4 |
| Naming, funções, comentários, error handling, testes, SOLID, DRY/KISS/YAGNI, code smells | `references/clean-code.md` | §5 |

3. Em review, percorrer primeiro a tabela de anti-patterns (§6) e fechar com a checklist (§7).

A numeração das secções (§) e das regras (R0.x) é única entre os quatro ficheiros; uma referência como §4.3 ou R0.5 aponta sempre para o mesmo sítio.

## Fronteiras com outras skills

- **`roberto-code-reviewer`**: quando o review é feito por ele, o formato do relatório (`CodeReview.md`, categorias) é o dele. Esta skill dá o critério, a severidade e as tags (`[GoF:…]`, `[TS:…]`, `[CC:…]`, `[R0.x]`).
- **`nestjs`**: como a framework faz as coisas (ordem do pipeline, scopes, validação na v12). Esta skill decide se o pattern se justifica; a `nestjs` diz qual é o mecanismo.
- **`ponytail`**: mesma direção que R0.1–R0.2 (fazer menos). Sem conflito.
- Convenções do repo em que se está a trabalhar prevalecem sobre a forma preferida aqui (R0.4).

---

## 0. Regras globais (prevalecem sobre tudo o resto)

1. **Problema primeiro, pattern depois.** Um pattern só entra quando o problema descrito em "Usar quando" existe **hoje** no código. Nunca por antecipação ("pode vir a ser preciso").
2. **Regra das três.** Abstrair (Factory, Strategy, Template Method…) só à terceira variação real. Com duas, um `if`/`switch` legível é aceitável.
3. **Idioma da linguagem > pattern clássico.** Em TS muitos patterns resolvem-se com funções, closures, generators ou com o DI container. Preferir sempre a forma idiomática (ver "Forma idiomática em TS").
4. **Reutilizar o que existe.** Antes de introduzir um pattern, procurar no repo se já há uma implementação ou convenção equivalente e segui-la.
5. **Não nomear por nomear.** Classes `*Factory`, `*Strategy`, `*Visitor` só quando o código cumpre de facto o pattern. Um nome de pattern em código que não o implementa é um defeito.
6. **Custo explícito.** Cada pattern acrescenta indireção. Ao propor um, declarar numa frase o que se ganha (testabilidade, extensão, desacoplamento) e o que se paga (mais ficheiros, mais saltos ao ler).
7. **Em review, sobre-engenharia é tão grave como acoplamento.** Sinalizar ambos com o mesmo rigor.

### Formato de comentários em code review

Usar **Conventional Comments**, citando o pattern e a regra:

```
issue(blocking): Singleton manual com estado mutável partilhado entre requests. [GoF:Singleton]
suggestion: Este switch de 4 ramos por `paymentType` é candidato a Strategy. [GoF:Strategy]
nitpick (non-blocking): `UserFactory` só faz `new User()`; remover a indireção. [GoF:Factory Method][R0.5]
praise: Adapter isola bem o SDK do ERP do domínio. [GoF:Adapter]
```

Severidade:
- **blocking**: bug, estado partilhado inseguro, ou acoplamento que impede testes.
- **non-blocking**: sobre-engenharia, nomes enganadores, oportunidade de simplificar.
- **suggestion**: pattern em falta com ganho concreto e já justificado (regra das três cumprida).

---

## 6. Anti-patterns transversais a sinalizar em review

| Sinal | Severidade | Ação |
|---|---|---|
| Pattern introduzido sem um problema atual que o justifique | non-blocking | Pedir justificação ou remover (R0.1, R0.2) |
| Nome de pattern sem o pattern (`XFactory` que só faz `new`) | non-blocking | Renomear ou simplificar (R0.5) |
| Estado mutável partilhado (Singleton, Flyweight, Builder reutilizado) | blocking | Tornar imutável ou por request |
| Eventos emitidos antes do commit | blocking | Emitir após o commit / Outbox |
| `eval`/`new Function` em Interpreter ou em regras dinâmicas | blocking | AST + avaliador seguro |
| Cache (Decorator/Proxy) sem TTL nem invalidação | issue | Tornar a decisão explícita |
| Herança profunda para reutilizar código | suggestion | Composição |
| Pattern clássico onde o idioma TS resolve | non-blocking | Usar a forma idiomática (R0.3) |
| `JSON.parse`/`res.json()` com `as T` em fronteira externa | blocking | Parse com schema (§4.2) |
| `any`, `as` sem prova, `!`, `@ts-ignore` | issue | Narrowing / `unknown` (§4.5–4.6) |
| Floating promises | blocking | `await` ou tratamento explícito (§4.12) |
| `switch` sobre union sem exhaustive check | issue | `never` no `default` (§4.1) |
| `catch` vazio / erro engolido / causa perdida | blocking | Tratar, enriquecer com `cause`, ou converter (§5.6) |
| Mesma regra de negócio em 2+ sítios | issue | Uma fonte de verdade (§5.11) |
| Nome que mente sobre o comportamento | issue | Renomear ou separar (§5.1, §5.2) |
| Bugfix sem teste de regressão | issue | Adicionar teste (§5.8) |
| PR funcional misturado com refactor não relacionado | non-blocking | Separar PRs (§5.12) |

---

## 7. Checklist do agent

**Em desenvolvimento, antes de introduzir um pattern:**
1. Qual é o problema concreto, hoje, neste código?
2. Já há ≥3 variações reais? (senão: código direto)
3. Existe convenção ou implementação equivalente no repo?
4. Há uma forma idiomática em TS mais simples (§4)?
5. Declarei o custo (indireção) vs. o ganho?
6. Input externo passa por parse com schema? Zero `any`, `as` sem prova, `!`?
7. Os nomes revelam a intenção? As funções fazem uma coisa a um só nível de abstração?
8. Os erros têm contexto e nenhum é engolido? O comportamento novo tem teste?

**Em code review, para cada pattern encontrado ou em falta:**
1. O pattern está corretamente implementado ou é só o nome?
2. Resolve um problema real ou é especulativo?
3. Introduz estado partilhado, ordem implícita ou falha silenciosa?
4. A baseline de tsconfig/lint (§4.0) foi enfraquecida pelo PR?
5. Há code smells do catálogo (§5.13), erros engolidos ou testes em falta?
6. Comentário em Conventional Comments com a tag `[GoF:<Pattern>]`, `[TS:<Idiom>]` ou `[CC:<Regra>]` e a severidade. Não comentar formatação.
