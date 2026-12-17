# Pipeline State — the handoff contract

`plan-feature` and `build-feature` are two independent skills joined by one record: a
`## Pipeline State` block kept in the issue's **`Pipeline State` artifact**, edited in place.
`plan-feature` writes it; `build-feature` reads it, then keeps it current. The `status:*` labels
are a coarse public mirror of this block, never a replacement for it.

This file is the single definition of that block, and of where the spec and the plan live. Both
skills reference it; neither redefines it.

## Issue artifacts

The spec, the plan and the Pipeline State block are **issue artifacts** on the driving issue,
not comments. Each is one artifact with a fixed name:

| Name             | `--type`  | Edited by                                    | Read by                                   |
|------------------|-----------|----------------------------------------------|-------------------------------------------|
| `Spec`           | `generic` | `plan-feature`. Absent for a Small change.   | `plan-feature`, the plan reviewers, the scope & coupling reviewer |
| `Plan`           | `plan`    | `plan-feature` only, never after the gate    | `build-feature`, the plan and code reviewers |
| `Pipeline State` | `generic` | `plan-feature` creates it; `plan-feature`, `build-feature`, `producing-review-findings` and `executing-review-findings` edit it | every skill and loop |

`Pipeline State` holds this block and its `### Decisions` list. It is a separate artifact so that
frequent state edits do not bury the `Plan` versions, and so that `Plan` stays exactly the text
the owner approved. No field stores an artifact number: look each one up by name.

Commands (`gh` 2.103 or later):

```bash
# Find an artifact by name. Prints its number, or nothing if it does not exist.
gh issue artifact list <issue> --json number,name --jq '.[] | select(.name=="Plan") | .number'
gh issue artifact view <issue> <n> --json body --jq .body                 # read
gh issue artifact download <issue> <n> --output plan.md --clobber         # local working copy
gh issue artifact create <issue> --name Plan --type plan --body-file plan.md
gh issue artifact edit <issue> <n> --body-file plan.md                    # new version
```

Rules:

1. **One artifact per name.** GitHub does not make names unique, so look the name up before you
   create it. If a name has more than one artifact, PARK and name the duplicates: reading the
   wrong one is a silent error.
2. **Edit in place.** Never create a second artifact with the same name.
3. **`gh issue view` does not show artifacts**, not even with `--json`. Every step that reads the
   issue also runs `gh issue artifact list <issue> --json number,name,type,body`.
4. **Artifact edits are silent:** no timeline event, no notification, and the issue's
   `updated_at` does not change. Anything a person must see goes in a comment. Questions and
   answers, the gate, change requests and blockers stay comments.
5. **Pull requests have no artifacts.** The review's `findings comment` stays a pull request
   comment.
6. **Decide the mode first.** Before any check that reads `stage` or another field, list the
   artifacts and decide whether the issue is in artifact mode or comment mode (below). A refusal
   or resume decided from `gh issue view` alone can read the wrong record.
7. **GitHub is the source of truth, not a local copy.** Before every edit, download the plan or
   state over your working copy (`--clobber`), change it, and push it back. Never push a working
   copy you did not just download.

Writes have no `If-Match`, so the last write wins. The in-flight label already keeps one agent on
an issue at a time.

### Issues planned before artifacts: comment mode

An issue is in **comment mode** when it has no `Pipeline State` artifact and a comment holds a
`## Pipeline State` block. It was planned before artifacts, and it finishes the way it started:
the plan and the Pipeline State block stay in that **plan comment**, and the spec stays in its
**spec comment**. Read and edit them there, in place. Do not create artifacts on a comment-mode
issue and do not move anything into one; a half-finished move is worse than none.

Every other issue is in **artifact mode**. If an issue has both a `Pipeline State` artifact and a
block comment, the artifact wins.

Where a skill names the `Plan` or `Pipeline State` artifact, a comment-mode issue uses the plan
comment instead, and the gate links that comment. To edit it, re-read it, change it, and write it
back whole:

```bash
gh api repos/{owner}/{repo}/issues/comments/<id> --jq .body > plan.md     # read
gh api -X PATCH repos/{owner}/{repo}/issues/comments/<id> -F body=@plan.md  # write
```

### The spec

In artifact mode, the spec is the `Spec` artifact. If a spec already exists as an issue comment
when planning starts (for example, one a person posted), `plan-feature` copies it into the `Spec`
artifact before using it, so every reviewer finds it there. In comment mode, the spec is the spec
comment. A Small change has neither. Every skill and reviewer that reads "the spec" reads it from
here.

## Format

```markdown
## Pipeline State

| Field         | Value                                            |
|---------------|--------------------------------------------------|
| stage         | 3 (implementation)                               |
| class         | standard (adds a public route, contained)        |
| profile       | frontend                                         |
| issue         | #69                                              |
| branch        | feat/hardiness-zone-tool                         |
| pr            | #76 (draft)                                      |
| findings comment | 5495839830                                    |
| design assets | docs/design/hardinessZone.dc.html                |
| round         | 0                                                |
| decisions     | 2 (see Decisions below)                          |
```

When `decisions` is non-zero, a `### Decisions` list follows the table in the same artifact:

```markdown
### Decisions

- **Task 3 — checkout request invalidation.** Plan: `clearCurrentCheckout()` clears state and
  nothing else. Did: added a request-generation counter that invalidates in-flight checkout
  requests. Why: an earlier `createCheckout` could settle after the clear and restore
  `paymentClientSecret`, leaking a payment credential across sessions.
```

## Fields

- **`stage`** — current phase, number + name. `plan-feature` owns `1 (spec + plan)` and
  `2 (plan review)`; `build-feature` owns `3 (implementation)`, `4 (commit review)`,
  `5 (pr feedback loop)`. Both RESUME from this value rather than starting over.
- **`class`** — the Right-Sizing class (`small` / `standard` / `large`) plus a one-line reason.
  Set by `plan-feature` at the start of planning; consumed by `build-feature` to weight
  implementation and commit review. See `conventions.md`.
- **`profile`** — active domain profile(s): `backend` (default), `frontend`, or
  `frontend+backend+seam`. Set by `plan-feature`; both skills load the matching slices from
  `profiles/`.
- **`issue`** — the GitHub issue driving the run. Always present: both skills are issue-mode
  only.
- **`branch`** — the feature branch. **Created by `plan-feature` at the start of planning, and
  it may already carry commits** (design assets). `build-feature` CHECKS IT OUT; it does not
  create it unless the branch genuinely does not exist on origin.
- **`pr`** — the pull request. `#<n> (draft)` when `plan-feature` opened one to carry design
  assets — `build-feature` PROMOTES that PR (`gh pr ready`) rather than opening a second one.
  `n/a` when no design assets were synced, in which case `build-feature` opens the PR itself at
  stage 5. A missing or stale `pr` is not a blocker: any skill resolves it with
  `gh pr list --head <branch> --state open` (exactly one result) and writes it back.
- **`findings comment`** — the numeric ID of the review's **findings comment** (see
  [`review-findings.md`](review-findings.md)), or `n/a` before a review has run. Written by
  `producing-review-findings`; read by `executing-review-findings`, which fetches exactly that one
  comment via `gh api repos/{owner}/{repo}/issues/comments/<id>`. **The ID is the field's whole
  purpose.** A pull request under review carries bot reviews, human comments, and earlier rounds,
  so an executor that lists and searches instead of fetching by ID will eventually fix the wrong
  round — silently, because every round looks alike. When a round overflows the comment size cap
  and is split into parts, this names the **manifest**, never a part.
- **`design assets`** — newline- or comma-separated repo paths of every design source committed
  for this feature, or the literal `none`. **`none` is a positive assertion by the planner that
  this feature has no visual surface** — it is what lets `build-feature` distinguish "nothing to
  match" from "someone forgot to sync the design." An empty or missing value is neither, and
  `build-feature` treats it as a blocker on any feature with UI.
- **`round`** — current feedback round within stage 5 (`0` before stage 5).
- **`decisions`** — how many entries the `### Decisions` list holds (`0` when there are none).
  Every deviation `build-feature` makes from the approved plan is logged there rather than
  parked — see build-feature's Autonomy contract. Each entry names the task, what the plan
  said, what was done instead, and why, in that order. The list is the source the PR body's
  "Deviations from the approved plan" section is written from, so it must be complete before
  the PR is readied: the human reviews these decisions at the PR, not at the moment they are
  made. This list is the one record. The PR section must match it entry for entry; a PR
  deviation absent from this list is a defect the commit review flags.

## Resume

On invocation, decide the mode (rule 6 above), read Pipeline State, and resume from `stage`. `plan-feature`
refuses anything at stage >= 3 (that run belongs to `build-feature`); `build-feature` refuses
anything below stage 3 with no gate label (that run belongs to `plan-feature`).

If the issue has no Pipeline State in either mode, `plan-feature` creates the artifact. `build-feature` does **not**
reconstruct a missing block — it refuses and directs the user to `plan-feature`, because the
fields it would have to guess (`branch`, `design assets`) are exactly the ones that cause
silent data loss when guessed wrong.
