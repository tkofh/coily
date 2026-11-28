# docs and comments

## reader

public doc comments address an application developer animating ui. they are fluent in typescript and browser rendering. they have spring intuition (stiffer snaps faster, more friction kills bounce) but no physics background: gloss physical terms in mechanical language on first contact (tension is stiffness, damping is friction), and never assume the spring ode or calculus. when a doc needs the numerical model, link PRECISION.md instead of re-deriving it.

docs in `src/vue/` may also assume working vue 3 knowledge (refs, getters, `setup()`, provide/inject, effect scopes) and never gloss those terms.

internal (non-exported) code addresses a maintainer reading the module. inline comments exist only for what the code cannot say: a why, a constraint from elsewhere, or an invariant the code relies on.

## conventions carried over from CLAUDE.md

these predate the guide and have no written why yet.

- cross-reference symbols with backticked names (`defineSpring`), never `{@link}`.
- PRECISION.md is the deep reference for precision and rest semantics. link it as `https://github.com/tkofh/coily/blob/main/PRECISION.md`.
- put `@default` on optional properties that have a default, and the value must match the code.
- no `@since` tags.
- examples ship only after being executed (or typechecked, for type-level claims) against the current source. format: see `example-tag`.
- write math the way code writes it: `10^-precision`, `sqrt(x)`, `<=`, `t in [0, 1]`. never `10⁻ᵖ`, `√`, `≤`, `∈`.
- on get/set accessor pairs the getter carries the doc block. when reads and assignments take different types (`target`, `value`, `config`), it says what reads return and what assignment accepts.
- units are milliseconds unless a doc says otherwise. say "ms" at every time-valued parameter, property, and return.
- exemplar docs to imitate: `Shape` and `ConfigShape` in `src/composite-spring.ts`, `ShapeView` in `src/shape-tree.ts`.

## rules

### example-tag: put examples under `@example`, as a ```ts fence, at the end of the doc block

**why:** one consistent form for doc renderers and readers to find. (guess) it goes last because tsdoc renders everything after the tag as part of the example, so prose after it gets swallowed.
**do:**

````ts
/**
 * Derives a source that reads a spring's target.
 *
 * @example
 * ```ts
 * const lead = mapSpring({ value: body, target: targetOf(body) }, ...)
 * ```
 */
````

**don't:**

````ts
/**
 * Derives a source that reads a spring's target.
 *
 * ```ts
 * const lead = mapSpring(...)
 * ```
 *
 * The result is a stateless view...
 */
````

**exceptions:** a doc with several examples gets one `@example` per example, all at the end.
**source:** decision 2026-11-28

### lowercase-comments: write inline `//` comments in lowercase

**why:** tim's preference, also stated in `.rules`.
**do:** `// re-anchor the solver silently, because the value did not change.`
**don't:** `// Re-anchor the solver silently, because the value did not change.`
**exceptions:** identifiers and proper nouns keep their case (`SpringMotion`, `V8`, `Tarjan`). whether this also covers `/** */` doc comments is an open question in `candidates.md`.
**source:** decision 2026-11-28

### overload-docs: one doc block per overload; the implementation signature is undocumented and wide

**why:** (guess) hovers and generated docs show the overload the caller matched, so each one needs its own doc. the implementation signature is never visible to callers, so documenting it is noise. widening it and narrowing with casts keeps the overloads as the only contract.
**do:**

```ts
/** Creates a spring for a single number. */
export function createSpring(config?: SpringDefinition): Spring
/** Creates a spring for a nested shape of numbers. */
export function createSpring<T extends Shape>(config: ConfigShape<T>): CompositeSpring<T>
export function createSpring(config?: unknown): Spring | CompositeSpring<Shape> {
  // ...
}
```

**don't:** one doc block above the implementation that covers every overload.
**source:** mined 2026-11-28 (`createSpring` in system and pool, `mapSpring`, `defineSpring`, `useSpring`)
