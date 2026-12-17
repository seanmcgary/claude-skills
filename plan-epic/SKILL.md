---
name: plan-epic
description: Use to break a large piece of work (a migration, a port, a new capability spanning several services) into a GitHub epic with sub-issues. Asks the user how to cut the work if they haven't said (one unit at a time, shared foundations first, iterative stories, or their own approach), explores the code, writes self-contained issue bodies, shows them on a reviewable HTML page with a dependency graph, and, once a human approves, files the epic with sub-issues and blocked-by links.
---

## Overview

`plan-epic` turns "we should do X across the codebase" into an epic a team can pick up: one parent
issue, its sub-issues, and a page that shows how they fit together.

It produces two things:

1. **The page.** `template.html` in this directory, filled in. One JSON block drives everything:
   the epic, a graph of what blocks what, a map of shared pieces, and one card per issue with
   Copy buttons. Each card shows exactly the text that gets filed.
2. **The filed issues.** The epic, its sub-issues and the blocked-by links, filed from that JSON
   with `gh api` (Phase 8). The issue numbers then go back into the page.

It **stops for human approval** before filing. It never implements the work.

Epics come in different shapes, and the user picks the approach. This file holds the rules every
epic follows and the phases. Each shape's ordering, issue sections and test plan are in
`shapes/`:

| Shape | In one line | File |
|---|---|---|
| sequential | One unit at a time, in order; later steps reuse what earlier ones built | `shapes/sequential.md` |
| foundations first | Shared pieces in parallel, then the features that use them | `shapes/foundations-first.md` |
| iterative | The simplest useful thing first, then stories that each add one capability | `shapes/iterative.md` |

A shape's file gives **defaults**. Mixing them is fine (an iterative epic whose first issue
imports a design, a sequential epic with one foundation issue), and so is an approach the user
describes that fits none of them. Whatever the approach, write its rules into the epic body under
`## How the work is cut`, so a reader of the epic knows how it was planned.

## Rules for every epic

These hold whatever the shape.

1. **Issues are self-contained.** A reader with only the issue and the repo can do the work.
   Never refer to the page, "the plan" or "the epic doc". Repeat the context each issue needs.
2. **Every issue has** context, scope, a test plan, a Done-when checklist, and references, plus
   Blocked by and Unblocks lines. Section names and order come from the shape.
3. **Sizes are S, M or L per PR**, plus clock-bound days (`soak_days`) for a wait after merge
   that no agent can speed up, such as "7 days in production before the next move". Agents
   write the code, so never estimate engineer-weeks or calendar dates.
4. **Done-when is checked by tests in the repo.** A wait on real traffic is an ordering rule
   for the humans running the rollout. It goes in the epic body and `soak_days`, never in
   Done-when, a test plan, or anything an agent must run or verify, unless the repo's
   conventions doc names such a gate.
5. **Facts carry `file:line`.** Anything you could not verify goes in the issue as **Open:**.
6. **The repo's conventions doc and testing guide bind every issue**, as defined in
   `$SKILLS_ROOT/feature-pipeline/conventions.md` ("Project standards docs"). That includes rules
   such as how many consumers shared code needs, where PR acceptance may run, and which tests
   earn their place. Read them before planning, and cite them where an issue depends on one.
7. **Cut the slop** (Phase 5) before showing anything.
8. **Nothing is filed before the user approves,** and nothing gets labels, assignees or
   milestones unless they ask.
9. **Plain language.** Short sentences, concrete nouns. Questions to the user are plain too.

## Phase 1: Ask how to cut the work

If the request already says how (names a shape, a mix, or describes an approach), use that and
skip this question. Otherwise ask before doing anything else, as one plain question with these
options:

- **Sequential:** one unit at a time, in order; later steps reuse what earlier ones built.
- **Foundations first:** shared pieces in parallel, then the features that use them.
- **Iterative:** the simplest useful thing first, then stories that each add one capability.
- **Recommend one:** you explore first, then recommend a shape and say why.

Say they can also mix shapes or describe their own approach. Use the host's question tool if it
has one. Otherwise list the options in your reply and wait for the answer.

## Phase 2: Explore and settle the shape

- Fan out one subagent per unit of the work (per service, per package, per surface). Give each
  the paths and the question: what it does, what it talks to, what the change needs, and what is
  risky. Ask for `file:line` evidence.
- Read the conventions doc and testing guide yourself. Subagents get their paths, not a summary.
- If the user asked for a recommendation, recommend a shape from what you found, with one
  sentence on why, using each file's "When it fits", and wait for them to agree.
- If they chose a shape and what you found fits it badly by its "When it fits", say so once,
  name the shape that fits better, and let them decide.

Then read the chosen shape's file and follow its defaults, unless the user said otherwise.

## Phase 3: Order and size

- Order the issues following the shape. Each issue's `after` lists exactly what must merge
  before it starts, and nothing else. Ordering rules that aren't blockers (wait 7 days in
  production first) go in the epic body and `soak_days`.
- Shared code needs consumers. Each shared piece names who uses it, in this epic and in existing
  code, and meets the repo's rule on how many.
- Size every issue: its PR count, S/M/L for its main change, and its clock-bound days.

## Phase 4: Write the issues

Every issue body is **exactly what gets filed**. Write it once in the JSON; the page renders it,
and Copy puts it on the clipboard.

Use the shape's sections, and its title style. **References** between issues use tokens. The
page resolves them, and Phase 8 resolves them the same way when filing:

- `{{id}}` for an issue with `n`: `<kind> <n> (<short>)`, for example `step 3 (ops)`. Once filed:
  `step 3 (ops, #123)`.
- `{{id}}` for an issue without `n`: its `short`. Once filed: `<short> (#124)`.
- `{{issues}}` in the epic body: a checklist of every issue, titles before filing and `#n` after.

The **test plan** follows the shape and the testing guide: a black-box parity test when new code
must match old code exactly, and behavioural tests through the real surface otherwise.

## Phase 5: Cut the slop

Audit every issue, every shared piece and every Done-when line. For each ask: **if this were
missing, what would break, and who would notice?** If you can't answer with something concrete,
cut it. Typical cuts:

- Process docs nobody asked for ("porting guide", "migration playbook").
- Generators and scaffolding commands. Agents create new code from conventions and examples.
- Shared APIs with one caller, options and validation nothing calls, helpers for one use.
- Criteria that count work instead of checking outcomes ("all 40 tests ported").
- Checks the repo's rules don't allow as PR acceptance, such as a live-environment smoke test
  where the repo forbids one.
- Tests that catch no bug the testing guide would name.
- Fixes to adjacent problems you happened to notice. File those separately, or mention them.

Tell the user what you cut and why.

## Phase 6: Build the page

1. Copy `template.html` to a working directory. Edit **only** the JSON in
   `<script id="epic-data">`. Don't restyle it; the look is shared across the team's pages.
2. Fields:
   - `meta`: `brand`, `brand_sub`, `eyebrow`, `h1`, `lede`, `provenance`, `footer`, and
     optionally `start` (the decision the epic rests on, drawn as a bar at the top of the graph)
     and `figures` (`[[label, value, note], ...]`, to replace the computed header figures).
   - `epic`: `title`, `body` (markdown, with `{{issues}}` or `{{id}}` tokens).
   - `packages`: shared pieces built inside other issues, as
     `{id: {name, path, size, existing}}`. Add `"exists": true` for a piece that is already in
     the codebase. Leave it empty when a shape makes shared pieces issues of their own
     (foundations first).
   - `issues`: a list in reading order. Each has `id`, `kind` (`step`, `foundation`, `feature`,
     `story` or `standalone`), `short`, `title`, `body`, `size` and `after`. Optional: `n`,
     `prs` (default 1), `soak_days`, `optional`, `builds` and `uses` (package ids).
   - `github`: leave `{"repo": "", "epic": null, "numbers": {}}` until Phase 8 fills it.
   - Ids are lowercase letters, digits and hyphens. In every string, write `<` as `\u003c`, so
     a body that mentions `</script>` can't end the JSON block early.
3. Open the page. The graph puts each issue in a wave after everything it waits for, so a chain,
   parallel foundations and branching stories all draw. A red **Data problems** banner lists
   unknown ids, cycles in `after`, missing fields, unresolved tokens, packages built twice or
   never, an epic body without `{{issues}}`, and bodies that mention the page. Fix every problem until the banner is gone.
4. If a browser is available, screenshot it at desktop and phone widths. Look for overlapping
   labels, names that overflow, and edges through boxes.
5. Publish it where the host shows pages (an artifact, private to the user, when the host has
   them), or hand over the file path. Give the user the link.

## Phase 7: The human gate

Present the page: the shape and why, the order, the shared pieces, the cuts, the open questions.
Iterate until the user says to file it. A correction the user makes becomes a rule for the rest
of the epic: re-check every issue against it, not only the one they pointed at.

## Phase 8: File it

Only after explicit approval, and in the repo the user names. Check first that the page shows no
Data problems banner. Below, `O=owner/name` and `R=repos/$O`.

Issue bodies contain quotes, backticks, `$` and newlines, so never put one inside a shell string.
Write it to a file and build the request with `jq`:

```sh
jq -n --arg title "$TITLE" --rawfile body body.md '{title: $title, body: $body}' \
  | gh api $R/issues --input - --jq '{number, id}'
```

1. **Create the epic, then every issue in list order.** Resolve each body's tokens **without**
   numbers (Phase 4). Keep both fields of each response: `number`, and `id`, the internal id
   that steps 3 and 4 need. After each one, record `numbers[id] = number`, `github.epic` and
   `github.repo` (`owner/name`, the form the page's links use) in the page's JSON, so an
   interrupted run can see what already exists.
2. **Rewrite the bodies that contain tokens,** now with numbers:
   `jq -n --rawfile body body.md '{body: $body}' | gh api $R/issues/<n> -X PATCH --input -`.
3. **Attach every issue to the epic:**
   `gh api $R/issues/<epic>/sub_issues -X POST -F sub_issue_id=<internal id>`.
   Pass the internal `id`, not the issue number. A number attaches the wrong issue or fails.
4. **Add a blocked-by link for each id in an issue's `after`:**
   `gh api $R/issues/<n>/dependencies/blocked_by -X POST -F issue_id=<internal id of the blocker>`.
   If the repo doesn't support issue dependencies, say so. The Blocked by lines in the issue
   text still carry the order.
5. **Verify:** `gh api --paginate $R/issues/<epic>/sub_issues --jq '.[].number' | wc -l` equals
   the issue count, and `gh api --paginate $R/issues/<n>/dependencies/blocked_by --jq '.[].number'`
   matches each `after`. Both lists are paged, so keep `--paginate`.

**If a run stops partway,** never create an issue twice. Before going on:

- Create only the issues missing from `github.numbers`.
- Get the internal id of each recorded issue with `gh api $R/issues/<n> --jq .id`. The numbers
  in `github.numbers` are not internal ids.
- List what is already linked (the two calls in step 5) and skip those POSTs in steps 3 and 4.

Then republish the page so its cards link to the issues, and report the epic number, a table of
the issues with what blocks each, and any link that failed.

## Red flags

1. An issue body says "see the plan", "as described above" or names the page.
2. A shared piece with no named consumer, or "future services".
3. A size in weeks, or a date nobody gave you.
4. A Done-when line nobody could check from the outside, or one that needs a live environment.
5. An `after` that isn't a real blocker, or a real blocker missing from `after`.
6. A fact without `file:line` that isn't marked Open.
7. Exploring or writing issues before the user has chosen an approach, when the request didn't say.
8. Filing before the user said to, or adding labels they didn't ask for.
