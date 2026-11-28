# typescript

### optional-undefined: write optional properties as `?: T | undefined`

**why:** (guess) `exactOptionalPropertyTypes` is on, so a bare `?: T` rejects `{ fps: maybeUndefined }`, which is how callers forward their own optional options.
**do:** `readonly fps?: number | undefined`
**don't:** `readonly displacement?: number`
**source:** decision 2026-11-28

### error-message-case: start error messages with a capital letter

**why:** (guess) messages show up as `Error: ...` in consoles and test output, and one casing reads as one library.
**do:** `invariant(rate >= 0, 'Ramp rate must be a finite number >= 0')`
**don't:** `'expected a source in motion (a Spring, CompositeSpring, or Ramp); ...'`
**exceptions:** messages that open with a code identifier are an open question in `candidates.md`.
**source:** decision 2026-11-28

### getter-return-types: annotate the return type of every getter on an exported class

**why:** (guess) the annotation is the public contract. with inference, an internal change can widen the api without anyone noticing, and hovers show the declared type.
**do:** `get timeRemaining(): number {`
**don't:** `get timeRemaining() {`
**source:** decision 2026-11-28

### nullish-assign: use `??=` for lazy init, never `||=`

**why:** (guess) lazy fields are `T | null`. `??=` reads as "fill if absent", while `||=` also fires on `0` and `''` and makes the reader check whether that matters.
**do:** `this.#underdampedSolver ??= new UnderdampedSolver(this.#state)`
**don't:** `this.#underdampedSolver ||= new UnderdampedSolver(this.#state)`
**source:** decision 2026-11-28

### invariant-errors: throw through `invariant`, with a lazy message exactly when it interpolates

**why:** one throw path, and no string building on the success path.
**do:**

```ts
invariant(rate >= 0, 'Ramp rate must be a finite number >= 0')
invariant(key in shape, () => `Unknown channel '${joinPath(path)}'`)
```

**don't:**

```ts
if (rate < 0) throw new Error('Ramp rate must be a finite number >= 0')
invariant(key in shape, `Unknown channel '${joinPath(path)}'`)
```

**source:** mined 2026-11-28 (91 `invariant` calls)

### private-fields: use `#private`, never the ts `private` keyword; shared internal state is a documented public field on an internal class

**why:** (guess) `#` is real runtime privacy, and the public api stays protected because users never get the internal object at all. access modifiers don't do that job.
**do:**

```ts
class Motion {
  /** topological rank, written by `FollowGraph`. */
  rank = 0
  readonly #state: MotionState
}
```

**don't:** `private rank = 0`, or a getter/setter pair that exists only so one other internal class can write the field.
**source:** mined 2026-11-28 (179 `#` fields, 0 `private`; `Motion.rank`/`pass`/`frame`, `MotionSet.idleTime`)

### null-vs-undefined: `null` for absent state, `undefined` for lookup misses and optional options

**why:** (guess) `null` is a value someone set on purpose. `undefined` follows the platform (`Map.get`) and optional-property semantics.
**do:** `#leader: SpringSource | null = null`, `recipeOf(source): MappedRecipe | undefined`
**don't:** `#leader: SpringSource | undefined`, or a lookup returning `null` on a miss.
**source:** mined 2026-11-28 (`#leader`, `#settled`, `edge`, `#idleSince`, `onWake`, `Apply`; `recipeOf`, `compositeLeaderOf`, `LeafParser.match`)

### math-shorthand: physics shorthand is for locals inside math; fields and the api use full names

**why:** (guess) inside a formula, `wd` and `zeta` match the math and keep it readable. anywhere a reader meets the name cold, it has to stand alone.
**do:**

```ts
readonly #dampedFrequency: number
// ...
const wd = this.#dampedFrequency
```

**don't:** `readonly #wd: number`, or `zeta` in an options type.
**source:** mined 2026-11-28 (solver fields, `config.ts:344,470`, `spring-motion.ts:148`)
