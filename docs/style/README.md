# style guide

the written conventions for coily's source. read this index, then load only the domain files the task touches.

when the guide and the surrounding code disagree, follow the guide and flag the conflict. don't match the local inconsistency.

## principles

- a write that throws changes nothing (`atomic-writes`)
- user callbacks can't break internal state or starve each other (`callback-isolation`)
- nothing emits mid-advance (`silent-advance`)
- ms at the public edge, seconds in the math (`ms-outside-seconds-inside`)
- errors go through `invariant` (`invariant-errors`)

## domains

- `docs.md`: who doc comments and inline comments address, and how they're written, examples included
- `architecture.md`: runtime guarantees (atomic writes, callback isolation, event timing, time units, weak registries)
- `typescript.md`: types, option shapes, errors, class members, naming
- `candidates.md`: proposed rules waiting on a decision, open questions, and the cleanup backlog
- `rejected.md`: patterns that look like conventions but aren't, with the reason

## upkeep

mechanically checkable rules belong in `.oxlintrc.json` or `.oxfmtrc.json`, not here. once a lint rule lands, its prose rule is deleted. budget: about 15 principles here and about 30 rules per domain file. over budget means merge or cut.
