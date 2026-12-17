# Shape: foundations first

Build the shared pieces first, in parallel, then build the features that use them. Features can
also run in parallel once their foundations have merged.

## When it fits

- Several features in the epic need the same new pieces (a client library, a schema, a component
  set, an event contract), and those pieces are well understood now.
- The work can be spread across several agents or people at once.
- The features are hard to start until the shared pieces exist, because each would otherwise
  build its own copy.

It fits badly when the shared pieces are guesses. A foundation designed before anything uses it
tends to grow options nobody calls. If you can't write down exactly how each consumer will call a
piece, prefer `sequential` or `iterative`, where code lands with its first user.

## Ordering

- Foundations have no `after` among themselves unless one really needs another. They are the
  first wave.
- Each feature's `after` lists exactly the foundations it uses, and any feature it really builds
  on. Features that only share foundations run in parallel.
- Put a thin end-to-end feature early. It proves the foundations fit together before every
  feature depends on them.
- A foundation's API is fixed by its consumers: each one names the features in this epic that
  use it and how they will call it. Add nothing that no named consumer calls.

## Issues

**Foundation issues** (`kind: "foundation"`). Title: what it provides, such as "Add the shared
pricing client".

1. One intro paragraph: the epic, and which features wait for this piece.
2. `**Size:**`, `**Blocked by:**`, `**Unblocks:**`.
3. `## Consumers in this epic`: each feature that uses it, and the call it makes, with a code
   sketch where it helps.
4. `## Contract`: the types, functions, endpoints or schema, written out.
5. `## Scope`: files and changes.
6. Test plan: behavioural tests that exercise the contract the way the consumers will.
7. `## Done when`, `## References`.

**Feature issues** (`kind: "feature"`). Title: what it delivers.

1. Intro, Size, Blocked by (the foundations), Unblocks.
2. `## What changes`: the behaviour users or callers get.
3. `## Uses`: each foundation and the part of its contract this feature calls.
4. `## Scope`, test plan, `## Done when`, `## References`.

## The epic body

The shared pieces and their consumers (a table works well), the waves, Out of scope,
`{{issues}}`, Open questions. If the repo requires two consumers for shared code, the table shows
two for every foundation.
