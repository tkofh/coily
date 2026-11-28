# architecture

runtime guarantees the library keeps, and the shapes of code that keep them.

### atomic-writes: a write that throws changes nothing

**why:** a caller who catches can trust that state is untouched.
**do:** validate everything first, then mutate. tree writes do a dry run with a `null` apply before the real pass.

```ts
set target(value) {
  // checked before unfollowing, so a rejected write keeps the follow.
  invariant(Number.isFinite(value), 'Spring target must be a finite number')
  this.#unfollow()
  this.#setTarget(value)
}
```

**don't:** mutate as you go and throw halfway, leaving some channels written and others not.
**source:** mined 2026-11-28 (`spring.ts:105,116`, `composite-spring.ts:414,538-559`, `Ramp` constructor)

### callback-isolation: a loop over user callbacks catches per callback, finishes, then rethrows

**why:** internal subscribers share listener lists with user code, so one throwing user callback must not starve the rest or leave internal state half-updated.
**do:**

```ts
let error: unknown = NO_ERROR
for (const callback of callbacks) {
  try {
    callback()
  } catch (caught) {
    error = joinErrors(error, caught)
  }
}
// finish internal bookkeeping here, then:
if (error !== NO_ERROR) throw error
```

**don't:** let the first throw escape the loop.
**source:** mined 2026-11-28 (`emitter.ts:46`, `flush-queue.ts:38`, `motion-set.ts:385`, `composite-spring.ts:214`)

### silent-advance: nothing emits during an advance

**why:** listeners must not run mid-advance. they would observe a frame where some motions have stepped and others haven't.
**do:** a mutation that can happen mid-tick gets a silent twin, plus an emitting wrapper for the public path: `rebase` / `position=`, `rest` / `finish`, `advance` / `tick`. events are collected and fired after the pass.
**don't:** call `emit` from anything reachable inside `advance`.
**source:** mined 2026-11-28 (`motion.ts:12`, `spring-motion.ts:71,227`, `spring.ts:425`)

### ms-outside-seconds-inside: public apis speak ms, tick math runs in seconds

**why:** the physics constants are per-second, and converting at one edge rules out double scaling.
**do:** convert once where time enters (`SpringSystemImpl.advance`, `Ticker.#step`, duration-based config) and once where it leaves (`timeRemaining`).

```ts
advance(dt: number): void {
  invariant(Number.isFinite(dt) && dt >= 0, 'dt must be a finite, non-negative number of milliseconds')
  this.#motions.tick(dt / 1000)
}
```

**don't:** pass ms into a solver or accept seconds from a caller.
**source:** mined 2026-11-28 (`system.ts:199`, `ticker.ts:323`, `config.ts:242,422`)

### weak-registries: metadata about user-facing objects lives in module-scoped weak collections

**why:** (guess) user-facing objects stay clean (no extra enumerable or symbol-keyed props), and entries go away with the object.
**do:**

```ts
const RECIPES = new WeakMap<object, MappedRecipe>()
```

register lazily when creation is a hot path (`spring.ts:45`: registering eagerly slowed creation 8x).
**don't:** hang internal state off a user-visible object as a property.
**source:** mined 2026-11-28 (`RECIPES`, `MOTION_BACKING`, `joined`, `localProvides`)
