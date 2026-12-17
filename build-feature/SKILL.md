---
name: build-feature
description: Use to execute a feature that has already been planned and flagged `status:ready-for-execution` in a GitHub issue, autonomously through to a review-ready pull request — implementation, commit review, and PR feedback. The execution half of the feature pipeline; after the flag it only stops on a blocker it cannot resolve on its own.
---

## Overview

`build-feature` takes an approved plan from a GitHub issue to a review-ready pull request. It
runs standalone — it does not delegate to `ship-feature` — and it runs **hands-off**: the human
gate already happened in `plan-feature`, and the `status:ready-for-execution` label IS that
approval.

Shared reference — **read these at the paths below** (they are siblings of this skill, under
`$SKILLS_ROOT/feature-pipeline/`; see the portability section in `conventions.md`); do not
redefine their contents here:

- `$SKILLS_ROOT/feature-pipeline/conventions.md` — profiles, right-sizing, model tiering,
  review cadence, test cadence, no-bot repos, owner notifications
- `$SKILLS_ROOT/feature-pipeline/pipeline-state.md` — the handoff contract with
  `plan-feature`
- `$SKILLS_ROOT/feature-pipeline/profiles/{backend,frontend,seam}.md` — per-domain slices

**Model tiering:** orchestration and review triage at the `senior` tier (high effort); reviewer
subagents at `senior`; per-task implementer subagents at `mid`. Resolve each model per
`$SKILLS_ROOT/feature-pipeline/tiers.md` and pass it explicitly when dispatching — or omit it
to inherit the invoking session's model when resolution falls back to `inherit`.

## Preconditions

1. **The issue carries `status:ready-for-execution`** — or it carries `status:needs-execution-input`
   or `status:ready-for-review` and Pipeline State is at stage >= 3, which is a resume (see
   Phase 4). Decide the issue's mode before you read `stage` (rule 6 of "Issue artifacts" in
   `pipeline-state.md`). The label is your authorization to write code. Without one of these, REFUSE and
   direct the user to `plan-feature`. Never plan here, never
   re-open the gate, never apply the label to yourself.
2. **The issue has an approved plan and Pipeline State:** the `Plan` and `Pipeline State`
   artifacts, or the plan comment on a comment-mode issue (see "Issue artifacts" in
   `pipeline-state.md`). If either is missing, REFUSE — do not reconstruct it. The fields you would have to guess
   (`branch`, `design assets`) are precisely the ones that cause silent data loss when guessed
   wrong.
3. **Every issue under the plan's or issue's "Depends on" is closed**, or the plan names the merged
   PR that satisfies it. If not, first find the issue to link for each open dependency. A
   dependency that is an issue is its own link. A dependency that is an open PR is linked through
   the issue it closes. Then take exactly one of these paths:

   - **Every open dependency has an issue to link.** Park the issue on its dependencies:
     1. Record each one as a GitHub `blocked_by` link on this issue, if it is not one already.
        Prose in the issue body is not enough: the loop reads only the links.
        ```
        id=$(gh api repos/<owner>/<repo>/issues/<dep> --jq .id)
        gh api -X POST repos/<owner>/<repo>/issues/<this>/dependencies/blocked_by -F issue_id=$id
        ```
     2. Add `status:awaiting-dependency`. Do not put `status:ready-for-execution` back.
     3. Post one comment listing the open dependencies, and stop with a status report.
   - **Any open dependency is a PR that closes no issue.** There is nothing to link, and the loop
     cannot release the issue on its own. Do not add `status:awaiting-dependency` and do not record
     partial links. Park for input per the autonomy contract: post the blocker comment naming the
     PR, set `status:needs-execution-input`, and stop.

   The loop re-applies `status:ready-for-execution` when every blocker closes. See "Ending a
   run: never re-trigger your own loop" in `conventions.md`.

## Phase 0 — Load state and resolve the branch

Read the plan and Pipeline State (the artifacts, or the plan comment in comment mode): `class`,
`profile`, `branch`, `pr`, `design assets`, `stage`. Load the profile file(s). Save a local,
UNCOMMITTED working copy of the plan for executor tooling (`task-brief` / `review-package`):
`gh issue artifact download`, or the comment body in comment mode.

Read the gate comment's numbered **sign-off items**, if any, and the human's replies. An item with
no explicit "yes" is dropped: do not build it. It gets a `Dropped (sign-off not given)` row in the
PR's Acceptance table (see Phase 4), linking the gate question.

**Resolve the branch — this is where work gets destroyed if you get it wrong:**

```
git fetch origin
```

- **If `branch` exists on origin: check it out.** It may already carry commits — `plan-feature`
  creates the branch during planning and commits design assets onto it. Re-creating it from the
  default branch silently discards them, and the build then has no design to match.
- **Only if it genuinely does not exist on origin**, create it from the default branch.
- Then rebase onto the default branch before new work. A conflict is ordinary work, not a
  blocker: **resolve it yourself when all three hold**, and STOP only when one does not.
  1. You can state what each side changes and why, citing the commit that introduced it.
  2. The two sides are independent — they touch different behavior, and keeping both is
     coherent (e.g. each adds a distinct call to the same function).
  3. After resolving, the tests both sides have over the conflicted files pass.

  Record the resolution and its reasoning in the PR. **STOP and report the conflicted files**
  when the two sides disagree about the *same* behavior, when you cannot tell what one side
  was for, or when you cannot get both sides' tests green — that is a decision for the human.
  Never force-push over a conflict, and never drop one side to make a conflict go away.

**Resolve the PR:** if `pr` names a draft, that PR is yours to finish — push to its branch and
promote it at stage 5. Do **not** open a second PR for the same branch. If `pr` is `n/a` or
missing, run `gh pr list --head <branch> --state open`: exactly one result is the PR — write it
into Pipeline State and continue. Zero results means you open the PR at stage 5. Park only when
there are several.

## Phase 1 — Design fidelity (before you write UI code)

Every design source this plan depends on is **already a committed file on your branch**, listed
in Pipeline State's `design assets` and cited by path in the plan. Read those files and
implement what they specify.

- **You do not fetch design.** No browser, no design tool, no design project. That sync happened
  during planning, deliberately, so it could be reviewed before the gate.
- **You do not reconstruct a design** from prose, screenshots, the issue title, or taste.
- **If `design assets` is `none`,** the planner has asserted this feature has no visual surface.
  Proceed.
- **If the plan says "match the design" and the cited file is missing — or no path is cited, or
  `design assets` is empty on a feature that plainly has UI — that is a BLOCKER.** Stop and ask
  (see Autonomy contract). Shipping an approximation is a defect, not a partial success: it
  costs a full rework round and reads to the reviewer as if the design was ignored.

## Phase 2 — Implementation

Execute the plan's checkbox tasks per the Right-Sizing class, applying the profile's **executor
slice** to verify each one:

- **Standard/Large:** `subagent-driven-development` — a fresh implementer subagent per task at
  the `mid` tier (batch only trivial tasks).
- **Small:** execute inline with `executing-plans`.

**Every implementer dispatch carries this override**, because the host's implementer prompt tells
the subagent to ask, to stop on anything the plan did not anticipate, and to leave code outside the
task alone. Append it verbatim to each implementer's prompt:

> You run headless, and no one will answer a question. The plan describes the outcome, not a
> boundary. When the plan did not anticipate something, decide it, do it, and list it under
> "Decisions" in your report with what the plan said, what you did, and why. Fix real defects
> you see on the feature's path, pre-existing or not, and list each under "Decisions". Do not add
> exported API, options, or validation that nothing in this plan calls. Do not write `TODO`
> comments, and do not report work as deferred. Return BLOCKED only for build-feature's
> blockers: the plan is impossible, or a design file is missing.
>
> Before you write or change a test, read the testing guide: <path, or "none">. Every test you
> write obeys it; where it conflicts with the plan or with the rules below, the guide wins, and you report that under
> "Decisions". Every test carries a one-line comment naming the production change that makes it
> fail. Before you commit, delete any test whose comment you cannot write, any table row that
> proves nothing another row does not (keep boundary rows), and any test that pins a behaviour a public-surface
> test in this package already pins. One behaviour, one test, at the outermost surface that
> exercises it.

Before the first dispatch, resolve the conventions doc and the testing guide per "Project
standards docs" in `conventions.md`, and fill the testing-guide path into the override.

Copy each reported decision into the `### Decisions` list. A task reviewer's Minor findings are
fixed in the same fix round as the task's other findings. They are not recorded as deferred.

Apply the **Review Cadence** from `conventions.md`: dispatch a per-task reviewer ONLY for tasks
the plan tagged `review: yes` (at the `senior` tier); `review: no` tasks are gated by their own
acceptance criteria. Do **not** run subagent-driven-development's separate final whole-branch
review — the single authoritative fan-out is phase 3.

Verification is domain-specific, and per task it runs **targeted tests only** — the new and
affected tests plus format/lint/typecheck; the full suite runs once at phase 3 (see the "Test
cadence" section in `conventions.md`). Backend: TDD + targeted tests green; frontend
additionally requires
**observing the rendered result** — run the app, drive the real flow, screenshot at every
breakpoint the plan named, check against the task's acceptance criteria, and tab through for
keyboard reachability and visible focus. A visual task is never done on unit tests alone; if the
environment cannot render the UI at all, that is a blocker to surface.

Update Pipeline State on completion — including any `### Decisions` entries for plan deviations
made during the tasks.

## Phase 3 — Commit review

This is the **one authoritative whole-diff fan-out**.

- **Standard/Large:** invoke `reviewing-commits` on the feature branch — format, lint and
  typecheck, then four parallel **profile-aware** reviewers over the branch diff at the
  `senior` tier, triage into a findings artifact, then one fresh subagent per file group
  applying it. The **full** test suite runs once at the end of that (the run's one full-suite
  pass; per-task runs were targeted). Fold the fixes in as commits. Re-reviews are
  scope-bounded to each fix, never a fresh whole-diff pass.
- **Small:** mechanical gates plus a real self-review against the profile's reviewer rubric.

**Check for a PR review bot before deciding the weight** (see `conventions.md` → repositories
without a PR review bot). If the repo has none, "the bot will catch it" is not available as a
reason to review less: run the fan-out, or at absolute minimum gates + a genuine self-review.
Never leave a diff with no review at all. If the repo has **two or more** review bots, apply
rule 5 of the Review Cadence instead: one combined reviewer, plus security for `review: yes`
tasks.

The triage applies "Implement, don't defer" from `conventions.md`: a real finding is Fix, whether it
is pre-existing, outside the diff, or absent from the plan, and only a major refactor is deferred,
as a filed GitHub issue. If phase 2 recorded any concern or Minor finding it did not fix, give that
list to the triage as findings.

Update Pipeline State on completion. A triaged finding whose fix departs from the approved plan
is a `### Decisions` entry, not a park — this phase is where most of them are made.

## Phase 4 — PR + feedback loop

**Ready the PR:**

- **If Pipeline State names a draft `pr`:** push the branch, update the PR body to the full
  description (format: `$SKILLS_ROOT/../commands/generate-pr-description.md`, the host's
  PR-description generator), and promote it —
  `gh pr ready <n>`.
- **If `pr` is `n/a`:** push and open it now — `gh pr create --assignee seanmcgary` with the full
  description, linking the issue via `Closes #<issue>`.

The PR always says `Closes #<issue>`: the review loops find the issue through that link. Merging
closes the issue, so the **"## Acceptance"** table must be honest. It has one row per acceptance
criterion and per "Done when" bullet, each **copied word for word from the issue**. Never reword a
criterion to make it Met (for example, "decodes" is not "compiles"). Each row has one status:

- `Met`.
- `Not met` — open.
- `Changed (see Deviations)` — closed only when the row links a human comment accepting the
  change, or, for a live-environment criterion met by an in-repo test, links
  `conventions.md` § No live-environment acceptance; otherwise open.
- `Dropped (sign-off not given)` — closed only when it links a numbered gate question that was
  unanswered or declined; the item is not built and is not a finding. A Dropped row for an item a
  human approved, or with no such link, is open.

**The PR is not ready while any row is open.** Do not set `status:ready-for-review` with an open
row. Work this PR cannot do moves to a new issue (`gh issue create`), linked from the row. For an
open `Changed` row or a split, push the PR (it stays reviewable with the diff), then park: list
each open row in the blocker comment and ask the human to accept it. Their reply resumes the run.

Either way: if the `### Decisions` list has entries, the PR body carries a **"Deviations from
the approved plan"** section built from it — one bullet per entry, each naming what the plan
said, what you did, and why. This is the whole payoff of deciding rather than asking: the human
sees every judgment call in one place, next to the diff that implements it. A run with
deviations and no such section has hidden them.

The PR body carries three more sections when they have entries, and no others for unfinished work:

- **"Decisions needed"** — only questions an agent does not own alone (a public price, new
  recurring cost, a legal or compliance surface), each with your recommendation.
- **"Pre-merge checks"** — checks that cannot run headless (a device, a simulator, VoiceOver).
  Never a check against a live environment.
- **"Deferred refactors"** — one bullet per major refactor, each linking the GitHub issue you
  filed for it.

Any test the PR body cites as evidence (an Acceptance table, a "Testing" section) must be a
behavioural test that the testing guide permits. Never cite a test the guide bans.

There is no "Deferred", "Follow-ups", "Known gaps", or "Out of scope" section for anything else.
A gap the feature advertises or depends on (the UI says "kept for 30 days" and no job purges) is
unfinished work: finish it before you ready the PR.

Then: assign `@seanmcgary`, @-mention him in the ready-for-review comment, and flip the
issue's labels — remove `status:ready-for-execution`, add `status:ready-for-review`.

**Run the feedback loop** (`pr-feedback-loop`, N=3 default). Triage findings, apply fixes, reply
to threads, repeat until a clean round or the cap.

**The run owns the PR until it is clean.** `ready-for-review` does not end ownership while the PR
has an unresolved bot thread, a bot review in CHANGES_REQUESTED, or an unanswered human comment.
A later `build-feature` invocation on an issue at `status:ready-for-review` or
`status:needs-execution-input` resumes from those: a human reply on the issue or PR **is** the
input, and the run does not wait for a label change.

**In a repo with no review bot, the only signals are CI status and human comments** — do not
poll for a bot review that will never arrive. And in every repo, **do not block on slow CI for a
clean-round exit**: wait for what actually drives the loop and for any check required for the
exit decision; report completion with CI noted as in-progress rather than sitting in a blocking
poll on multi-minute jobs.

Update Pipeline State after each round, and end with a status report.

## Autonomy contract

After the gate, proceed **without asking permission**. Do NOT ask whether to run tests, push,
open the PR, or address a finding — triage and proceed. Stop only for a blocker you cannot
resolve on your own:

1. **An implementation blocker you cannot fix** — the plan is wrong or impossible, or a task
   cannot be completed as specified. "The plan did not anticipate this" is not that; see
   *Deviating from the plan* below.
2. **An ambiguous or contentious human comment** on the PR or the issue.
3. **The round cap reached** with actionable findings still open.
4. **A missing or uncited design artifact** — the plan requires matching a design and the file
   isn't there (see phase 1).

Missing credentials or a missing live environment is **never** a blocker. Write the in-repo test
with fakes or synthetic data, and never ask a human to record or run anything against an
environment (see "No live-environment acceptance" in `conventions.md`).

### Deviating from the plan — decide, log, surface

**A deviation from the approved plan is NOT a blocker. Decide it yourself.** Approving the plan
authorized the outcome, not a literal transcript: no plan specifies everything, so a review
finding whose fix the plan does not describe is the normal case, not an exception. Adding
middleware the plan omitted, changing a bootstrap order, introducing a request-invalidation
scheme to close a defect review found — all of these you resolve on your own, however structural
they are.

For each one, **log it and keep going**:

1. Append an entry to the `### Decisions` list under Pipeline State — the task, what the plan
   said, what you did instead, and why (see `pipeline-state.md`). Write it when you make the
   decision, not from memory at the end.
2. Bump the `decisions` count in the Pipeline State table.
3. At phase 4, render the whole list as a **"Deviations from the approved plan"** section in the
   PR body. The issue's `### Decisions` list is the record; the PR section is rendered from it
   and must match it entry for entry.

The human reviews these **at the PR**, with the diff in front of them — which is a better review
than the same question answered blind in an issue comment, and it does not cost a full dispatch
of latency. Surface the decision; do not ask for it.

The plan describes the outcome, not a boundary. Widening the work to fix defects is expected;
widening it with behaviour the issue did not ask for is not: fix the pre-existing defect on the feature's path, the shared primitive the feature
exposes, the backend half of a bug whose frontend half you fixed. What a deviation may never do
is go UNLOGGED. Log every one in the same entry format and it reaches the PR body. Nothing is
deferred except a major refactor, filed as a GitHub issue — see "Implement, don't defer" in
`conventions.md`.

When you hit one: commit and **push** your work first, then post the blocker as an issue comment
@-mentioning `@seanmcgary`, set `status:needs-execution-input` (removing
`status:ready-for-execution`), and STOP with a status report. The run resumes when a human
replies to the blocker comment or re-applies `status:ready-for-execution`, whichever comes first.

**Never merge.** That stays a human decision.

**Never edit the plan.** It is the text the human approved. A deviation goes in the
`### Decisions` list in `Pipeline State`, not in the plan. In comment mode the plan and Pipeline
State share one comment: re-read it, change only the `## Pipeline State` block and its
`### Decisions` list, and write it back. Never write an artifact on a comment-mode issue.

## Red flags

1. **"The branch doesn't matter, I'll just make it from master."** This deletes the design
   assets `plan-feature` committed. Check out the remote branch.
2. **"There's no design file, but I can tell what it should look like."** You cannot. That is
   the exact failure mode this pipeline was restructured to prevent. Park and ask.
3. **"I'll open a PR."** Check `pr` first — if a draft exists, promote it. Two PRs for one branch
   is a mess someone else has to clean up.
4. **"The tests pass so the code is fine."** Passing tests prove the happy path. Commit review
   exists to catch what tests miss: security boundaries, convention violations, missing error
   paths, a11y gaps, contract drift.
5. **"I'll wait for the bot review."** Check whether this repo has one. If it doesn't, you will
   wait forever.
6. **"PR is open, my job is done."** Opening the PR starts the feedback loop; it does not end
   the run.
7. **"The plan doesn't cover this, so I should park and ask."** Almost always wrong. Parking
   costs a full human round-trip to answer a question the reviewer could have answered from the
   diff. Decide it, log it under `### Decisions`, surface it in the PR body. Park only for the
   four blockers above.
8. **"It's pre-existing / out of scope / a follow-up."** None of these is a reason to leave a real
   defect. Fix it and log it. Only a major refactor is deferred, and only as a filed GitHub issue,
   never a `TODO` comment or a "Known gaps" bullet.
9. **"I made the call, so it doesn't need writing down."** An undocumented deviation is worse
   than parking: the human never learns the plan was departed from, and reviews the diff
   believing it matches what they approved.
10. **"I can't proceed yet, so I'll put `status:ready-for-execution` back and the next dispatch
    will re-check."** This starts a dispatch loop with no limit: each re-dispatch makes the same
    check, finds the same state, and costs more than the last. Never apply your own loop's
    trigger. End the run advanced (`status:ready-for-review`), waiting on dependencies
    (precondition 3), or parked for input (`status:needs-execution-input`). See "Ending a run"
    in `conventions.md`.
