# Feature pipeline conventions

Shared reference for `plan-feature` and `build-feature`. This file defines **how** the two
skills scale their work and address the owner. It contains no stages and orchestrates nothing —
each skill runs its own phases end to end and loads this for the rules below.

Companion files: [`pipeline-state.md`](pipeline-state.md) (the plan/build handoff contract),
[`review-findings.md`](review-findings.md) (the review/remediation handoff contract),
[`profiles/`](profiles/) (per-domain slices), and [`tiers.md`](tiers.md) (the model resolver).

The rule every skill applies to a real finding is **"Implement, don't defer"**, below.

## Portability across agents

These skills are agent-agnostic. They reference a **skills root** and **sub-skill intents**, not
agent-specific paths or tool names.

- **Skills root (`$SKILLS_ROOT`).** Resolve `$SKILLS_ROOT` to the directory that holds this
  `feature-pipeline/` package. Under Claude Code it is `~/.claude/skills`; under Pi it is the pi
  skills path; under other agents, wherever these skills are installed. Replace `$SKILLS_ROOT`
  with the actual path for the running agent before reading a referenced file.
- **Sub-skill intents.** The pipeline names sub-skills by the **work they do**, then invokes the
  host's implementation of that intent. The canonical map:

  | Intent | What it does | Implementations |
  |--------|--------------|-----------------|
  | `subagent-driven-development` | execute a plan across fresh per-task subagents | Claude: `superpowers:subagent-driven-development`; Pi: `pi-subagents` parallel dispatch |
  | `executing-plans` | execute a plan inline in the current session | Claude: `superpowers:executing-plans`; Pi: native plan execution |
  | `reviewing-plans` | fresh-context reviewer fan-out over a plan | Claude: `superpowers:reviewing-plans`; Pi: `pi-subagents` reviewer fan-out |
  | `reviewing-commits` | fresh-context reviewer fan-out over a diff, then its fixes, in one session | Claude: `superpowers:reviewing-commits`; Pi: `pi-subagents` reviewer fan-out |
  | `producing-review-findings` | the fan-out alone, ending at the findings artifact | Claude: `producing-review-findings`; Pi: `pi-subagents` reviewer fan-out with no fix phase |
  | `executing-review-findings` | apply a findings artifact, one fresh subagent per file group | Claude: `executing-review-findings`; Pi: `pi-subagents` parallel dispatch over the groups |
  | `brainstorming` / `writing-plans` | design exploration / plan authoring | Claude: `superpowers:brainstorming` / `superpowers:writing-plans`; Pi: native equivalents |

  Where a skill below spells out `superpowers:<name>`, read it as "invoke the host's
  `<name>` implementation" — the work is the same under every agent.
- **PR review bot.** The review source is detected per repo, not assumed to be a specific bot
  (see `pr-feedback-loop` and the "repositories without a PR review bot" rule below).

## Project standards docs

Every pipeline skill reads the project's rules from repo files. This section is the one
definition of which files those are. A skill that says "the conventions doc" means the resolved
set below; a skill that says "the testing guide" means the file named under "The testing guide".

**The conventions doc** is every one of these that exists, read in this order:

1. At the repo root: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `CONVENTIONS.md`,
   `STANDARDS.md`, `STYLEGUIDE.md`/`STYLE.md`, `TESTING.md`.
2. Every repo doc that a file in step 1 links to as a rule source (for example
   `[CONVENTIONS.md → Logging](CONVENTIONS.md#logging)`, `docs/go/CONVENTIONS.md`).
3. A scoped doc in or above a directory the change touches (`docs/<language>/CONVENTIONS.md`,
   `<pkg>/CONVENTIONS.md`, `<pkg>/TESTING.md`). It adds to the root docs for that code.

Read all of them. They are not alternatives; a later file adds to an earlier one. Only
`AGENTS.md`/`CLAUDE.md` load into an agent session automatically. Every other file in the set is
read only when a step tells the agent to read it, so give subagents the paths, not "the
conventions doc" as a phrase.

**Machine-enforced style** — `.editorconfig` and the linter/formatter configs — is the source of
truth for format and lint rules. The mechanical gates run it.

### The testing guide

The testing guide is `TESTING.md` (root or scoped), or else the section of the conventions doc
that sets rules for tests. When a testing guide exists:

- **Every agent that writes, changes, plans, or reviews a test reads the testing guide first.**
  This includes implementers, review remediators, PR-feedback fixers, and plan authors. The
  dispatch prompt names its path.
- **The testing guide overrides this pipeline's test rules.** "One test per behaviour, at the
  outermost surface", "cover it with a test", and "missing tests are a finding" are defaults, and the guide wins in both directions: they never delete a test the guide requires, and never require a
  test the guide bans. When the guide says a test must catch a named bug, a function with no
  such bug to catch gets no test, and that is not a finding.
- **A test the guide bans is a defect, the same as a bug.** A reviewer flags it at the severity
  of a blocking change (HIGH) and cites the guide's section. The prescribed fix is to delete it.
  If the behaviour it claimed to cover has no real test, the fix also names the behavioural test
  to add in its place (for example, boundary rows in an existing encode/decode test).
- **PR acceptance evidence cites behavioural tests only.** A PR body, plan acceptance criterion,
  or `Tests:` line that points at a test the guide bans is wrong evidence. Point it at the test
  that exercises the behaviour.

When no testing guide exists, the pipeline's default test rules apply.

## Profiles: scale to the domain

Right-Sizing (below) scales ceremony to the *weight* of a change. **Profiles** scale it to the
*domain*. The axes are orthogonal — every change has both. "Full-stack" is not a third profile;
it is `frontend` + `backend` both active, plus the `seam` addendum.

- `profiles/backend.md` — server, data, APIs. **The default.**
- `profiles/frontend.md` — UI, client state, styling, interaction, accessibility.
- `profiles/seam.md` — thin addendum, active whenever both of the above are.

Each profile supplies three slices: **planner** (used by `plan-feature`), **executor** (used by
`build-feature`), and **reviewer** (used by both — plan review and commit review).

**Selection:** infer from the surfaces the premise check enumerated — UI/client files →
`frontend`; server/data/API files → `backend`; both → both + `seam`. Default to `backend` when
the signal is absent or ambiguous, and say so in the plan so the human can redirect before the
gate. `plan-feature` records the result in Pipeline State's `profile`; both skills load the
file(s) and apply the matching slice.

## Right-Sizing: scale the ceremony to the change

**Classify by risk, not file count.** Renaming a config var across 12 files is trivial;
reimplementing one file's internals is not. Score on three dimensions and take the *highest*
triggered. The active profile gives each dimension its domain meaning — read the profile's
planner slice for concrete triggers.

- **New surface** — adds a dependency, DB table/migration, public API/route, config var, or
  subsystem? (adds surface → at least Standard; new subsystem/schema/cross-repo contract → Large)
- **Risky boundary** — auth/authz, payments/money, data integrity, concurrency, migrations, or a
  security-relevant path? (yes → at least Standard, usually Large regardless of size)
- **Mechanical vs. semantic** — does correctness follow from a *uniform, interface-preserving*
  edit, or does it require *per-site reasoning about new behavior*? Mechanical → Small even
  across many files; semantic → Standard+ even in one file.

When unsure, pick the heavier class.

| | **Small** | **Standard** | **Large** |
|---|---|---|---|
| **Trigger** | mechanical / interface-preserving, adds no surface, touches no risky boundary | adds surface OR is semantic/behavioral OR touches a risky boundary in a contained way | new subsystem, schema/migration, security or money boundary, cross-repo contract, or a semantic change spanning many consumers |
| **Spec** | SKIP the written spec — the premise check is the correctness gate and the plan doubles as the spec | written spec | written spec (decompose if needed) |
| **Brainstorm** | premise check + confirm approach in one exchange | full brainstorming, unless the issue already carries a design | full brainstorming + decompose, unless the issue already carries a design |
| **Plan** | lightweight (still house style; tasks may be coarse) | full plan | full plan |
| **Plan review** | ONE reviewer pass (combined dimensions), unless the premise check flagged risk | four-dimension `reviewing-plans` | four-dimension `reviewing-plans` |
| **Implementation** | inline (`executing-plans`), no per-task subagent relay | subagent-driven, batch trivial tasks | subagent-driven, one task per subagent |
| **Commit review** | mechanical gates + one self-review against the profile rubric | the whole-diff fan-out: profile-aware `reviewing-commits` | the whole-diff fan-out |

You may **right-size** a review; you may never **skip** it. Neither may you skip the premise
check — it is *most* valuable on changes that look small, because a small-looking change built
on a wrong assumption produces a fast, confident, completely wrong PR that every later layer
then blesses.

## Model tiering: senior plans, mid executes, senior reviews

Skills name **tiers**, never concrete models. [`tiers.md`](tiers.md) resolves each tier to a
concrete model for the running agent (or inherits the session's model). This keeps the pipeline
provider-agnostic — the same tier means the same thing under Claude, OpenAI, Gemini, or any
other agent.

| Work | Tier | Effort |
|------|------|--------|
| Planning — premise check, brainstorm, design sync, plan authoring (`plan-feature`; `ship-feature` stage 1) | senior | **high** |
| Reviewer subagents — plan review and commit review | senior | high |
| Per-task implementation (`build-feature`; `ship-feature` stage 3) | mid | default |
| Per-group remediation subagents (`executing-review-findings`) | mid | default |
| Cross-cutting remediation subagents (`executing-review-findings`) | senior | high |
| Orchestration + review triage | senior | high |

Remediation sits at `mid` for the same reason implementation does, and the reason is the artifact:
a finding whose prescribed fix names the symbol, the line, and the change is a well-specified task,
and a well-specified task does not need a senior executor. This is also why the reviewer stays
`senior` — the specification the mid tier consumes is written there.

**`plan-feature` runs entirely at the `senior` tier — the orchestrating session and every
subagent it dispatches.** Planning is the highest-leverage step in the pipeline: a
well-specified plan is what lets a mid-tier executor produce correct code without heavy
per-task review. There is no cheap path through planning, and no task within it is "mechanical
enough" to downgrade.

**Resolve the model, then dispatch.** Read `tiers.md` and resolve this run's `senior` / `mid`
model per the resolver: provider row → env override → inherit. When resolution yields a model,
pass it explicitly when dispatching a subagent. When it resolves to `inherit`, **omit** the
model parameter so the subagent inherits the invoking session's model — that is the intended
fallback for an unmapped agent, not a silent defeat of the tiering.

If the executor struggles, the fix is a better-specified plan — not a more expensive executor.

## Implement, don't defer

This section is the single definition of when work may be deferred. Every skill in this pipeline
that plans, implements, reviews, or triages applies it. None redefines it.

**The issue and the approved plan describe the outcome. They are not a boundary on fixing
defects, and they are the boundary on new behaviour.** Every agent in this pipeline, the
implementers and the reviewers alike, is trusted to leave the code better than it found it. A real
defect found while doing the work is fixed while doing the work.

**"Fix" means fix a defect. It does not mean build.** A finding that asks for behaviour the issue
did not request — an option, a validation rule, a hardening path, a helper for a future caller —
is not a defect. It is **Reject** with the note "not in the issue", or a new GitHub issue if the
reviewer still believes it is needed. The "Never deferrable" list below is unchanged: security,
data integrity, and a defect this branch introduced are always Fix.

### A real finding is Fix

Fix it in this run. None of these is a reason to do anything else:

- **"Pre-existing."** The defect was there before this branch.
- **"Outside this branch's diff."** The fix is in a file, package, or layer the branch does not
  otherwise touch.
- **"The plan did not mention it"** or **"the plan made the opposite choice."** Fixing it is a
  deviation. Log it as a deviation (see `build-feature`'s Autonomy contract) and do it.
- **"The spec lists it as not addressed."** A spec's out-of-scope list says what the issue does
  not ask for. It never permits a defect to stay on the feature's path.
- **"It needs a migration, a proto field, a schema change, or a new test harness."** That is work,
  not a reason to skip work. Nothing has shipped that makes the change hard to reverse.
- **"It changes a shared primitive or token, so it restyles every consumer."** Make the change,
  check the consumers, and log it as a deviation.
- **"It spans several file groups"** or **"it is not a mechanical edit."** Use a cross-cutting
  Fix (see `review-findings.md`).
- **"The reviewer's prescribed fix is wrong"** or **"it is hard to specify."** Write the right fix.
- **"LOW severity," "cosmetic," "it needs a test," "it is bounded today."** Fix it.

### Never deferrable

These are always Fix, whatever size the fix is:

- Security, authorization, entitlement, tenant isolation, and data integrity.
- Anything the feature advertises or depends on. If the UI says "kept for 30 days," the job that
  enforces 30 days is in scope.
- A defect this branch introduced, or made reachable, or made load-bearing.
- A finding that was already deferred once, as a `TODO` comment or an open issue. The second time,
  it is Fix.

### The one exception: a major refactor

Defer a finding only when the fix is a **major refactor**. All of these must be true:

1. The fix restructures a subsystem or a module boundary across many consumers. It is a project of
   its own, not a change to some files.
2. The branch's own behavior is correct and safe without it.
3. It is not on the "never deferrable" list above.

A deferred finding becomes a **GitHub issue**, never a `TODO` comment:

```bash
gh issue create --title "<type>(<scope>): <the refactor>" --body-file <file>
```

The issue body states the finding, the evidence (file and line), why it is a major refactor, and
the approach you recommend. Link the issue number from wherever the finding is recorded (the
findings artifact, the PR body, the thread reply). Do not write `TODO` comments for deferred
work. When you touch a file that carries an older `TODO(review…)` comment, fix what it describes,
or move it to an issue by this same rule and delete the comment.

### Not deferrals: decisions and manual checks

Two kinds of finding are not fixes an agent can finish alone. Neither is a deferral, and neither
is a `TODO`:

- **A decision.** A product or design choice that no plan, spec, or design file makes. Make the
  choice yourself, implement it, and log it as a deviation. The human reviews it at the PR. The
  exceptions are decisions an agent does not own alone: a public price, new recurring cost, a
  legal or compliance surface. For those, list the question in the PR body's
  **"Decisions needed"** section and @-mention `@seanmcgary`.
- **A manual check.** A check that cannot run in a headless environment (a device, a simulator,
  VoiceOver). List it in the PR body's **"Pre-merge checks"** section. A check against a live
  environment is never one of these; see below.

### No live-environment acceptance

A PR never requires acceptance against a live environment (a dev, staging or production
deployment, a cluster, a live provider). Every requirement — including one worded "against dev",
"recorded fixtures", or "the same fixtures as service X" — is met by a test in the repo (unit,
integration, or E2E) that uses fakes or synthetic or generated data. So:

- Missing cluster credentials or a missing live environment is never a blocker, and no run parks
  for one or asks a human to record or run anything against one.
- No plan adds a live-environment step, verification, or pre-merge check.
- "Verified manually against dev" and "not verified locally, needs an environment" are not
  evidence. The test is.
- An acceptance criterion that needs a live environment (worded "live", "recorded", "against
  dev", "the same fixtures as service X", or similar) is `Changed (see Deviations)`, satisfied by
  the test. This rule is the human's standing acceptance of that change: the row links this
  section instead of a comment, and it is closed.
- Agents never dispatch a live integration suite for a PR.

The one exception: a repo may name, in its conventions doc, a gate that verifies a vendor artifact
against an environment (not feature acceptance). That named gate runs as the repo says; nothing
else does.

## Review cadence: one authoritative pass; converge, don't ratchet

Reviews are the pipeline's main stall risk. Fresh-context reviews of the same diff each surface
their own subjective findings, so fixing round N's findings hands round N+1 a changed diff to
find NEW findings in. This cadence keeps review value high while making the loop terminate.

1. **Per-task review is conditional.** Only tasks the plan tags `review: yes` get a per-task
   reviewer. `review: no` tasks are gated by their own acceptance criteria (tests, or the
   frontend profile's render/screenshot check). A well-specified plan makes most tasks `review: no`;
   more than a third tagged `review: yes` means the plan is under-specified.
2. **Exactly ONE authoritative whole-diff fan-out per run**, at commit review. Implementation
   does NOT additionally run subagent-driven-development's separate final whole-branch review.
3. **Re-reviews are scope-bounded.** After a fix, the re-review verifies ONLY that the fix
   resolves its finding and introduces no regression in the touched lines. It does NOT re-scan
   the whole diff. This is what stops the ratchet.
4. **The PR feedback loop is capped** (default N=3); a clean round exits immediately.
5. **Count the review surfaces.** When the repo has two or more PR review bots, the commit-review
   fan-out drops to one combined reviewer (quality + standards), plus security only for tasks
   tagged `review: yes`. The bots already give the diff independent reads.

If a task feels like it needs its own reviewer, the fix is to tag it `review: yes` **in the
plan** — decided by the senior planner up front, not improvised mid-execution.

## Test cadence: targeted per task, full suite at commit review

Running the full test suite on every task is the pipeline's biggest time sink, and it rarely
catches anything per task that a targeted run misses. Test in two weights:

- **Per task (implementation): targeted tests only.** Each task runs the tests it introduces or
  touches — the new covering test(s) plus any existing test the change can affect — and the fast
  mechanical gates (format, lint, typecheck). Do **not** run the full suite per task. "Gates
  green" at task level means: this task's targeted tests pass and format/lint/typecheck are
  clean.
- **Full suite (commit review): once, and only once.** The full suite runs as the final
  mechanical gate at commit review (`reviewing-commits`; `ship-feature` stage 4 /
  `build-feature` phase 3) — the one phase that owns whole-branch verification. If it fails,
  fix the regression before promoting the PR. A cross-task regression surfacing there is a
  normal outcome of the cadence, not a failure of the per-task runs.
- **PR feedback loop:** per fix, run format/lint plus the tests covering the changed code. Each
  push runs the full suite in CI; do not re-run the full suite locally every round unless it is
  cheap.

Targeted now, full later: per-task runs give fast signal while the task is fresh; the full suite
at the end catches cross-task interaction exactly once, in the phase that already owns
whole-branch verification.

**When review and remediation are split across dispatches** (`producing-review-findings` then
`executing-review-findings` — the unattended-loop shape), the same two weights apply, one rung
down. The review's gates run the suite as a **precondition**: there is no point reviewing a red
branch. Remediation then runs each fix-group's **targeted** tests inside that group's subagent —
the group's file list is its blast radius, and its `Tests:` command must cover that and nothing
wider — and the orchestrator runs the **full suite once** after every group returns, fixing what
that run surfaces itself. A cross-group failure belongs to no single group, so there is no group
to send it back to. Composed in one session, `reviewing-commits` collapses the precondition run
and the final run into the single one at the end.

## Repositories without a PR review bot

Some repos (including `mcgarylabs/lawndominator-monorepo`) have **no automated PR reviewer**.
Detect this once, at the start of commit review, by checking whether recent merged PRs carry
bot-authored reviews. When there is no bot:

- **Never** downgrade the whole-diff fan-out on the assumption a bot will catch it. A Small
  change still gets mechanical gates plus a real self-review against the profile's reviewer
  rubric; when in doubt run the full fan-out. "The bot will catch it" is not available as a
  reason to review less.
- **Never** poll for a bot review that will not arrive. In the PR feedback loop, the only
  signals are **CI status** and **human comments**. Push, confirm CI, and exit on a clean round
  rather than waiting out a timeout.

## Ending a run: never re-trigger your own loop

A loop dispatches a skill when an issue carries the loop's trigger label, and removes that label
when the run starts. **A run never applies its own loop's trigger label**, for any reason. An
issue that ends a run with the trigger on it is dispatched again at once, in the same state, and
each dispatch resumes the same session at a higher cost. "The next dispatch re-checks" is the
reasoning that starts this loop. agent-utils treats a run that re-applies its own trigger as a
park.

Every run ends in exactly one of these states:

1. **Advanced to the next loop.** Apply the next loop's trigger, only where the skill says to
   (`build-feature` applies `status:ready-for-review`).
2. **Waiting on dependencies.** Record each open dependency as a GitHub `blocked_by` link, and
   apply `status:awaiting-dependency`. The loop re-applies the trigger when every blocker closes.
3. **Needs human input.** Post the question or blocker as a comment, @-mention the owner, and
   apply the skill's input label (`status:needs-execution-input` for `build-feature`). For
   `plan-feature`, the gate comment is this state.

| Skill           | Its trigger (never apply)    | Next loop's trigger        | Input label                    |
|-----------------|------------------------------|----------------------------|--------------------------------|
| `plan-feature`  | `status:ready-for-spec`      | none: a human applies `status:ready-for-execution` | the gate comment |
| `build-feature` | `status:ready-for-execution` | `status:ready-for-review`  | `status:needs-execution-input` |

If no end state fits, use state 3. A park that a human must clear costs one round trip. A
re-trigger costs a dispatch every tick until something outside the run changes.

## Owner notifications

`@seanmcgary` owns these runs.

- **@-mention `@seanmcgary` in every issue or PR comment you author** that awaits his input or
  signals a state he should see — clarifying questions, the gate, blockers, ready-for-review.
  (Bot-authored comments are not yours to tag.)
- **Assign the PR to `@seanmcgary`** when it is readied for review:
  `gh pr edit <n> --add-assignee seanmcgary`, or `--assignee seanmcgary` when opening it fresh.

## Writing style: Simplified Technical English (ASD-STE100)

Write every document you author — specs, plans, design-reference docs, and the issue/PR prose
that carries them — in **Simplified Technical English (ASD-STE100)**, the controlled language for
technical documentation. It exists so a plan reads the same way to every executor and reviewer,
with no room to misread intent. Apply its core rules:

- **Short sentences, one idea each.** Keep instruction sentences to about 20 words and
  descriptive sentences to about 25; split anything longer. Write one instruction per sentence.
- **Active voice; imperative for instructions.** Write "Add the migration," not "the migration
  should be added." Name the actor in descriptive text.
- **Simple tenses** (present, past, future). Do not use progressive (`-ing`) or compound tenses
  where a simple tense says the same thing.
- **One term for one thing.** Choose a single word for each concept and reuse it verbatim; do not
  vary it for style (an "endpoint" stays an "endpoint," not sometimes a "route," a "handler," or
  an "API"). Keep the articles ("a" / "the").
- **Plain, approved vocabulary.** Use no jargon, idiom, slang, or needless synonyms. Prefer the
  simplest word that is exact.
- **Vertical lists** for sequences, conditions, and sets of options, instead of long
  comma-strung sentences.
- **Say it explicitly.** State the actor, the object, and the condition; do not make the reader
  infer them.

STE governs the document *prose*. It does not touch code, identifiers, commit-message format,
copied-verbatim constraints (Global Constraints stay word-for-word), or literal API signatures.

## The pipeline never merges

Merging is a human decision, in every mode, at every stage, without exception.
