# Shape: sequential

One unit at a time, in order. Each step finishes one unit (ports one service, migrates one table,
moves one team onto the new system) before the next starts, and later steps reuse what earlier
ones built.

## When it fits

- The epic is a set of similar units that each have to be converted: a language port, a
  datastore migration, moving services onto a new platform.
- Each unit can ship on its own, and the old and new versions can run side by side.
- Later units are easier because earlier ones produced shared code or proved the approach.

It fits badly when the units are unlike each other, or when value only appears once several
units are done. Use `iterative` for the second.

## Ordering

- Put first the unit that is simplest and needs the most commonly shared pieces. It builds those
  pieces with the least risk. Put last the units that depend on the most, or carry the most risk.
- **Shared code is built in the first step that needs it,** each piece in its own PR, merged
  before that step's main change. Later steps reuse it. A piece whose second consumer is not in
  this epic still needs one named somewhere in the codebase, if the repo's conventions require
  two consumers.
- Each step's `after` is the step before it, unless a step really is independent.
- Work bound to the clock (a side-by-side run on real traffic) can overlap the next step's build.
  Say so in the Blocked by line, for example "step 3 merged; its side-by-side run may still be
  going". The run is a rollout step for the humans, recorded in `soak_days` and the epic body.
  It is never a Done-when line; the parity test is what proves the step.

## Issues

Title: `<Verb> <unit> (step N of M)`. Give each step `n`.

Default sections, in order:

1. One intro paragraph: what the epic is, the order of the steps, and where this one sits.
2. `**Size:**`, `**Blocked by:**` and `**Unblocks:**` as separate paragraphs.
3. `## What <unit> does`: the current behaviour, in plain words.
4. `## Shared packages built first`: one `### <name>` block per piece, with its path, size, why
   it is shared, scope bullets, `**Later users:**`, `**Existing users:**`, and its own
   `Done when:` list.
5. `## Already built in earlier steps`: the pieces this step uses, with the step that built each.
6. `## <the main change>`: scope bullets with `file:line` references.
7. The test plan (below).
8. `## Done when`: the test plan passing in CI comes first.
9. `## Risks` and `## References`.

## Test plan

When the new unit has to behave exactly like the old one (a port or a rewrite), the test plan is
a **black-box parity test**:

- Run the old and new implementations with the same config, against the same recording fakes,
  with the same inputs. Diff everything each does at its boundaries: responses, calls to
  dependencies, published messages, stored objects, metrics, files, exit codes.
- List **Fakes**, **Inputs driven**, **Outputs recorded and compared**, **Scenarios** (concrete,
  such as "a correction rejected for each auth reason"), **Normalized before comparing** (what
  and why it is safe), and **Open** (anything not yet confirmed, such as whether a timer can be
  shortened by config).
- Before the old code is deleted, commit its recorded outputs as golden files. From then on the
  test runs the new code alone.

When behaviour is meant to change, use behavioural tests at the outermost surface instead, as
the testing guide says.

## The epic body

Approach (the order and why), the rule for shared code, how parity is proven and how cutover
works, Out of scope, `{{issues}}`, Open questions.
