# candidates

proposed rules waiting on a decision. accepted ones move to a domain file, rejected ones to `rejected.md` with the reason.

## open questions

- **error-message-case:** how should a message that opens with a code identifier be capitalized? most lowercase messages are this case: `dampingRatio must be > 0 ...`, `createRamp needs options ...`, `useSpringSystem must be called inside setup()`. the options are to keep the identifier's case as an exception, or reword so the message never opens with one (`Expected dampingRatio > 0 ...`).
- **error wording:** messages mix `> 0` with "greater than 0" (`config.ts:258` vs `config.ts:314`). pick one?
- **lowercase-comments:** does lowercase also apply to `/** */` doc comments? those render in editor hovers for library users.
- **getter-return-types:** extend it to every method on exported classes? `on*` methods split the same way: `ramp.ts` annotates `(): () => void`, while `spring.ts` and `composite-spring.ts` don't.
- **below the 3-instance bar:** promote any of these if they're deliberate:
  - tuned constants cite the probe that tuned them (`MANIFOLD_GATE`, `MAX_SUBSTEPS`)
  - `Symbol.for('coily/...')` for identity across bundle copies
  - `// ── section ──` banners

## cleanup backlog

known violations of accepted rules, as of 2026-11-28.

- **optional-undefined** (properties only: parameters already accept `undefined`):
  - `css.ts:30,38,46,93,429,435,442,450`
  - `vue/nuxt.ts:14,21,28,34,41,50`
  - `vue/component.ts:14,21`
  - leave `config.ts:71` (`mass?: undefined`) alone: it already admits only `undefined`
- **error-message-case:** fully lowercase non-identifier openers:
  - `kinematic-source.ts:79,139` (`expected a source ...`)
  - `config.ts:318,323,326,351,356` (`bounce must ...`, `mass is derived ...`)
  - the rest depends on the identifier question above
- **getter-return-types:**
  - `spring.ts:131,160,178,207,212,217,222,227,232,261,271`
  - getters in `composite-spring.ts`, `config.ts`, and the vue refs need a full pass
- **example-tag:** convert the bare fences and move each example to the end of its block:
  - `kinematic-source.ts:152`
  - `ramp.ts:59,215`
  - `system.ts:297`
  - `css.ts:598`
- **invariant-errors:**
  - bare throws at `config.ts:362,365`, `vue/system.ts:34`, `vue/reactive-spring.ts:110`, `composite-spring.ts:121,133`
  - eager template messages at `shape-tree.ts:185,226`
- **lowercase-comments:** every `//` comment in src is currently sentence case
