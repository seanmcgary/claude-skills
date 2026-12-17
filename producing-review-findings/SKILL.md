---
name: producing-review-findings
description: Use when a feature branch or open pull request needs security, quality, and standards review and the fixes will be applied by a separate session — runs the mechanical gates, fans out fresh-context reviewers, triages, and produces the findings artifact. Stops there; it never fixes.
---

## Overview

The branch author cannot effectively review their own commits. Fresh-context subagents reviewing
along a single dimension each will catch defects that a single generalist pass rationalizes away
or buries in noise. The goal: round 1 of PR review should find nothing mechanical.

This skill runs mechanical gates first, then dispatches parallel reviewer subagents over the
branch diff, triages their findings, and writes the **findings artifact** defined in
`$SKILLS_ROOT/feature-pipeline/review-findings.md`. **It stops there.** It applies no fix beyond
the mechanical gates' own output, and it never fixes a reviewer finding.

`executing-review-findings` consumes the artifact and applies the fixes, one fresh-context
subagent per file group. `reviewing-commits` composes the two in a single session for the case
where the branch is small and fresh.

**Why the split exists.** Measured across eight real review runs: the reviewer fan-out cost 8% of
the total and the remediation that followed cost 92%, because remediation ran in the same session
as the review, in a context that grew from 66k to 321k tokens while it worked. Splitting gives
every fix a fresh context and lets the two halves run at different model tiers. The whole bet
rests on the artifact being **prescriptive** — read `review-findings.md` before you write a
single finding.

## Project conventions doc

This skill stays at the workflow level; every project-specific rule (coding style, auth model, schema conventions, commit format, gate commands) lives in repo-level files, NOT here. Resolve them once, up front:

- **Prose conventions — the "conventions doc" and the "testing guide":** resolve both per "Project standards docs" in `$SKILLS_ROOT/feature-pipeline/conventions.md` (root `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `CONVENTIONS.md`, `STANDARDS.md`, `STYLEGUIDE.md`/`STYLE.md`, `TESTING.md`, the docs they link to, and scoped docs for the touched directories). "Read the conventions doc" below means this resolved set, and every reviewer gets the full list of paths.
- **Machine-enforced style — always also consult:** `.editorconfig` and the project's linter/formatter configs (`.eslintrc`/`.prettierrc`, `.golangci.yml`, `rustfmt.toml`, `ruff.toml`/`pyproject.toml`, etc.). These are the source of truth for formatting/lint rules; the mechanical gates run them.
- **Gate commands** are discovered as described in Mechanical Gates below.

If no conventions doc exists, note that in the findings artifact and review against the universal rubric categories alone (plus whatever the linter/formatter configs enforce). To generate one from the codebase for future runs, use the `identify-standards` skill.

## Mechanical Gates (run first, in order)

These gates run BEFORE dispatching reviewers. A red gate blocks reviewer dispatch -- there is no point reviewing a broken branch.

**These are the only fixes this skill makes.** A gate's own output — a formatter's rewrite, a lint
fix, a failing test — is mechanical, cheap, and blocks the reviewers from running at all, so it is
fixed and committed here. Everything a *reviewer* finds goes in the artifact instead.

Discover the project's format, lint, and test commands from its conventions doc (see "Project conventions doc" above), its `Makefile`, or its package manifest (`package.json` scripts, `Cargo.toml`, `pyproject.toml`, etc.). Typical shapes: `make fmt`/`make lint`/`make test`, `npm run format`/`npm run lint`/`npm test`, `cargo fmt`/`cargo clippy`/`cargo test`. Run them in this order:

1. **Format** -- run the formatter; if any files change, commit them (`fix: format code`).
2. **Lint** -- run the linter; must produce 0 issues. If there are findings, fix them and commit (`fix: resolve lint findings`). Re-run until clean.
3. **Test** -- run the full test suite. This is the **precondition** full-suite run: it proves the
   branch is worth reviewing. If tests fail, fix and commit. Re-run until green.
   (`executing-review-findings` runs the suite once more, after its fixes land — see "Test
   cadence" in `conventions.md`.)

Only proceed to the reviewer dispatch once all three gates are green.

## Process

### 1. Compute the diff

Determine the repo's default branch, then diff against the merge-base:

```bash
BASE=$(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/@@')
BASE=${BASE:-origin/main}   # fall back to origin/main, or origin/master on older repos
git diff $(git merge-base "$BASE" HEAD)...HEAD
```

This is the scope the reviewers examine. If the diff exceeds 3000 lines, chunk it by directory/package for each reviewer so they can review in focused passes rather than rationalizing "the diff is too large to review fully."

### 2. Dispatch the reviewers in parallel

Send the Agent tool calls in a single message (one per dimension). **Two or more PR review bots** on the repo (Review Cadence rule 5 in `conventions.md`): dispatch one combined quality + standards reviewer, plus the security reviewer over the files of `review: yes` tasks only. **The scope & coupling reviewer always runs as its own subagent**, bots or not: PR review bots read the diff, not the plan, so nothing else checks the diff against it. **They must go in one message.**
Under an unattended loop, background tasks are disabled and a subagent is an ordinary blocking tool
call, so several dispatched in one turn still run concurrently — but one dispatched per turn runs
strictly serially. Resolve the project's conventions doc as described in "Project conventions doc"
above. Each subagent receives:

- The diff scope (the command above, or the chunked file list)
- The paths of every file in the conventions doc, and the testing guide's path (or "none")
- Its dimension-specific rubric (below, verbatim)
- For the scope & coupling reviewer only: the issue number, the approved spec and plan (the plan and the spec as `$SKILLS_ROOT/feature-pipeline/pipeline-state.md` locates them: the `Plan` and `Spec` artifacts from `gh issue artifact list <issue> --json name,body`, or the plan and spec comments on a comment-mode issue; or committed docs), the pull request body's Deviations section, and the IDs of earlier rounds' findings artifacts, if any
- The instruction: "Read the conventions doc first. Run the diff command above to see the full
  diff. **Do not modify any files.** For every finding, cite the specific rule violated
  (conventions-doc section title or codebase precedent). Output findings as a structured list:
  `| # | File:Line | Finding | Severity | Prescribed fix | Rule Cited |`.
  **The `Prescribed fix` column is the point of your review.** Write it so a fresh subagent that
  has never seen this diff can apply it after reading only the named file: name the symbol, the
  line, and the concrete change. `consider`, `improve`, `ensure`, `handle properly` and `review`
  are banned — each pushes the derivation you were dispatched to do back onto whoever fixes it.
  If the fix spans layers or needs design work (a migration, a proto field, several files), write
  the goal and the acceptance criteria instead and mark the cell `cross-cutting`. Report real
  defects in code the diff touches or depends on even when they are pre-existing: the pipeline
  leaves code better than it found it."

If a reviewer returns garbage (no structured findings, off-topic, or fewer than 3 sentences), re-dispatch that single reviewer once with a more explicit prompt. If the re-dispatch also returns garbage or off-topic output, perform that dimension's review yourself inline in the current context using the same rubric, and note the fallback in the artifact.

### 3. Triage findings

Apply "Implement, don't defer" in `$SKILLS_ROOT/feature-pipeline/conventions.md` to every finding.
The issue and the approved plan describe the outcome. They do not fence off what may be fixed.

Before you triage, collect the existing debt on the branch's path: `git grep -n "TODO(review"` over
the files the diff touches, and `gh issue list --search "<symbol>"` for the symbols a finding names.
Each old `TODO(review…)` in a touched file is a finding of its own. A finding that matches an
earlier deferral is Fix, whatever its size.

For each finding from every reviewer, decide:

- **Fix:** the finding is real. This is the default, whatever the severity, and whether the defect
  is pre-existing, outside the diff, or absent from the plan. It goes in the artifact's `### Fix`
  section. **You do not implement it.** If the reviewer's prescribed fix is vague or wrong, write
  the correct one here — you have the whole picture and the executor will not. If the fix spans
  layers or needs design work, it goes in `### Fix — cross-cutting` with a goal and acceptance
  criteria. A product or design choice that nothing specifies is also Fix: pick the option, and
  start the finding with `Decision:` and the reason.
- **Reject:** the finding is incorrect, not applicable, or asks for behaviour the issue did not request ("not in the issue") — same concept pr-feedback-loop calls "push back": disagree with reasoning, don't apply. State why in one line.
- **Defer:** ONLY a major refactor, as `conventions.md` defines it. File the issue now with
  `gh issue create`, and put its number in the Defer row. You do not write a `TODO` comment, and
  neither does the executor.

Two more sections take what is neither a fix nor a deferral: `### Decisions needed` for a question
an agent does not own alone (a public price, new recurring cost, legal or compliance), and
`### Pre-merge checks` for a check that cannot run headless (never a live-environment check).

Deduplicate across reviewers: two dimensions reporting the same line are one finding with both
dimensions named.

Reject and Defer are decisions you make and justify, not questions for the human. Before you post,
read your Defer table once more. Each row must be a major refactor with an issue number. Move any
other row to Fix.

### 4. Write the findings artifact

Group every `Fix` finding **by file**, put each cross-cutting finding under its own heading, and write the artifact exactly as
`$SKILLS_ROOT/feature-pipeline/review-findings.md` specifies — including the `Tests:` line per
group (the narrowest command covering that file, never the full suite) and the overflow rule.

Grouping is done **here**, not by the executor: you have already read the diff and you know which
files a fix touches. Doing it here is free; doing it there costs a second pass over the same code.

Post the artifact as a pull request comment, record its comment ID in the `findings comment`
field of the issue's Pipeline State (the artifact, or the plan comment on a comment-mode issue;
re-read it, edit, write it back), and stop. When there is no pull request — the composed
`reviewing-commits` path — hand the artifact to the caller in the session instead.

### 5. Hand off

Your last action. There is nothing after it: you do not fix, you do not re-gate, and you do not
push a fix commit.

## Reviewer Rubrics

> **Adapting the rubrics to your project:** The categories below are universal, but the concrete rule for each lives in the project's conventions doc and codebase. Before dispatching, skim the conventions doc and note the project's specifics (auth mechanism and where routes register it, whether it is multi-tenant, its data-access/ORM layer, logging API, doc-sync/codegen requirements, commit-message format). Feed those specifics to the reviewers alongside the category, and cite codebase precedent (the file/function where the existing pattern lives) when the rule is architecture-derived rather than written down. Skip any category the project does not have (e.g., no multi-tenancy, no CLI, no encryption-at-rest). Examples in each bullet are illustrative — replace them with the project's actual API names, paths, and file references.

> **Profile-driven dimensions (when invoked by the feature pipeline):** If a domain **profile** is active (`$SKILLS_ROOT/feature-pipeline/profiles/*.md` per the portability note in `conventions.md`), its reviewer slice is the source of truth for *which* dimensions to run. The four rubrics below are the `backend` profile. The `frontend` profile substitutes accessibility / responsive / design-fidelity / client-security for the Security rubric and keeps Quality + Standards + Scope & Coupling; full-stack runs both sets plus the seam's contract-consistency / error-propagation / validation-parity checks. Read the active profile and dispatch one fresh reviewer per dimension it names (group related dimensions into a single reviewer where sensible — the "four parallel reviewers" count is a default, not a fixed set); keep each reviewer fresh-context and single-focus.

### Security Reviewer

You are reviewing a branch diff for security defects. Read the project's conventions doc first. Examine every new/changed file in the diff against these categories:

- **Auth on every new route/endpoint:** Every route must specify its auth mechanism. If the project has more than one server surface (e.g., a public API and an internal service), each has its own auth requirement — find where routes register their auth (an interceptor/middleware allowlist, a decorator, a route guard) and confirm the new route is covered. This is often architecture-derived: cite the codebase precedent (the file where existing routes register auth) rather than a doc quote. If a new route is added without auth configuration, that is HIGH.
- **Auth TEST coverage for new routes:** It is not enough that a route has auth configured — there must be a TEST that proves unauthenticated/wrong-credential requests are rejected. A generic interceptor/middleware unit test proves the mechanism works, but there must ALSO be a test proving the specific new route is actually protected. If no such test exists, that is HIGH.
- **Tenant/owner isolation on every query + cross-tenant TEST (if multi-tenant):** Every data-access method that takes a resource ID must scope by tenant (org/account/user). Additionally, there MUST be a test that attempts cross-tenant access and verifies it is rejected for EVERY endpoint (not just some). If the tests cover create/list/delete cross-tenant but NOT get, that is a gap. Check every method individually. If any endpoint scopes by tenant but has no cross-tenant rejection test, that is HIGH.
- **Injection (no raw queries/commands from user input):** Examine every raw query or command construction in the diff. Query/command text must NEVER be built by string concatenation or interpolation with user-supplied values — use parameterized/placeholder binding for every dynamic value. Any deviation where a user-controllable value reaches query/command text is HIGH. Identifiers (table/column/path names) built from variables are also HIGH unless validated against a hardcoded allowlist.
- **Unvalidated request fields:** Every field of a new/changed request message that crosses a trust boundary must be validated before use: required-field presence (non-empty IDs), format/length checks, and enum/range checks for numeric or enum fields. A handler that passes request fields straight to service/data-layer/exec calls without validation is a finding. Severity by sink: HIGH if the unvalidated field reaches a query, crypto operation, or filesystem/exec path; MEDIUM otherwise.
- **No secrets/keys in logs:** No code may log a full request/response object (they carry auth context). Logging must use specific named fields only. If code logs a whole request/response object or similar full-object serialization, that is HIGH.
- **Race conditions in concurrent paths:** Any read-then-write pattern (read then insert/update) on a path that can run concurrently — concurrent requests, goroutines, or replicas — without proper locking or conflict handling is HIGH. Specifically examine every "upsert" or "get-or-create" function: if it reads first and then inserts on not-found, two concurrent calls for the same key BOTH see "not found", BOTH attempt insert, and one hits the unique constraint. If the duplicate-key error is not caught and retried (or an atomic upsert / ON CONFLICT is not used), this is an unhandled error in production. Also look for: shared map/state access without synchronization across concurrent tasks. Every method that does read-then-insert must be checked for this pattern.
- **Encryption/crypto hygiene (if the diff handles encryption):** Ciphertext output MUST include a version/algorithm identifier so encryption can be rotated without breaking existing data. Hardcoded dev/test keys MUST always produce a visible warning (not gated behind a verbose/debug flag). If either is missing, that is HIGH.
- **Input validation + size caps:** All input that crosses a trust boundary (a network request, a counterparty file, user-supplied stdin or files) must have size limits. Unbounded reads of such input are MEDIUM. Missing client-side validation that forces a round-trip to the server for rejection is MEDIUM. These rules do **not** apply to in-process library APIs called by our own code, test fakes, or generated code; a cap on a value our own producer writes is not a finding.
- **Metadata-only reads (check the FULL data path, not just the wire):** User-facing list/get endpoints for sensitive resources (secrets, keys, credentials) should return metadata only (names, timestamps, IDs) — not the actual sensitive values. The full value should require a separate explicit retrieval path or be internal-only. If a user-facing endpoint returns sensitive values in its standard response, that is HIGH. CRITICALLY: it is NOT enough that the response type omits the value — trace the query all the way to the data store. If the handler's service/data-layer call loads the sensitive column/field (e.g., loading the full record including the encrypted value) on a path that only needs metadata, that is a least-privilege violation: the value transits the connection, driver buffers, and process memory for no reason. Metadata endpoints must use metadata-only queries (explicit field selection omitting the sensitive column). Flag as HIGH.

### Quality Reviewer

You are reviewing a branch diff for quality defects. Read the project's conventions doc first, and the testing guide if there is one. Examine every new/changed file against these rules:

- **Every new or changed test obeys the testing guide (if one exists):** Check each test the diff adds or changes against every rule in the guide, one test at a time. A test the guide bans (for example a tautology, a table or constant mirror, reflection on internal fields, a duplicate) is HIGH. Cite the guide's section. Prescribed fix: delete the test; if the behaviour it claimed to cover has no real test, name the behavioural test to add instead. Also flag a PR body or acceptance criterion that cites a banned test as evidence. Two kinds catch nothing whatever the guide says, HIGH: a test whose name claims a criterion or behaviour its assertions do not check (name it for what it checks, or add the missing assertion); and an assertion that cannot fail against this code, such as a scan for output the component never produces (delete the assertion).
- **Acceptance table (pipeline PRs, once the PR body carries one):** Skip this check when no "## Acceptance" table exists yet (commit review runs before `build-feature` Phase 4 writes it). Otherwise check the PR's "## Acceptance" table against the issue body, using the statuses `build-feature` Phase 4 defines. HIGH: `Closes #<issue>` while any row is open (`Not met`; `Changed (see Deviations)` linking neither a human comment accepting it nor `conventions.md` § No live-environment acceptance for a live-environment criterion; `Dropped (sign-off not given)` without a link to an unanswered or declined numbered gate question, or for an item a human approved); an issue criterion or "Done when" bullet with no row; a row whose text differs from the issue's, or a reworded criterion marked `Met`; an item built despite a `Dropped (sign-off not given)` row. Prescribed fix: correct the row or finish the work — never remove `Closes`. For an open Dropped row, link its gate question; build the item only if a human answered "yes". A `Dropped (sign-off not given)` row that links an unanswered or declined numbered gate question is closed and is not a finding.
- **Evidence is a test, never an environment:** "Verified manually against dev", "NOT VERIFIED LOCALLY, needs env", a live recording, or a pre-merge check against a live environment is not evidence for a behaviour or an acceptance row (`conventions.md` § No live-environment acceptance). HIGH. Prescribed fix: the in-repo test, with fakes or synthetic data, that proves it.
- **Test coverage per behaviour:** Every new behaviour must have one test, at the outermost surface that exercises it. A behaviour with no test is MEDIUM. A second, lower-level test for a behaviour a public-surface test already pins is a duplicate: prescribed fix, delete the lower one — never add a higher one on top. A function with no bug for a test to catch is not a finding. When a testing guide exists, it overrides this rule: never prescribe a test the guide bans, and a function with no bug for a test to catch is not a finding.
- **Cross-tenant rejection test (if multi-tenant):** If the diff adds data-access methods scoped by tenant, there must be a test that specifically attempts access with a different tenant's credentials and asserts rejection. Missing cross-tenant tests are HIGH.
- **Error path completeness:** Every operation that can fail must handle the error explicitly. Silent drops (ignoring/swallowing an error) or missing error returns are HIGH.
- **Non-deterministic behavior:** Code that iterates an unordered collection (e.g., a hash map) and produces user-visible output (error messages, logs, API responses) has non-deterministic ordering. If bulk operations process items from such a collection and report partial failures, the messages will be non-reproducible. Flag non-deterministic user-facing output as MEDIUM.
- **Log noise from handled errors:** If code catches and retries an error (e.g., a duplicate-key conflict in an upsert), it should NOT also log the error at ERROR/WARN level — that creates confusing noise for operators who see errors that were actually handled. Check every error log in upsert/retry paths. Flag as LOW.
- **Simplicity (a delete finding counts the same as an add finding):** Flag as MEDIUM, with prescribed fix "delete": an exported symbol, option, config field, interface, or helper with no caller in the diff or on the default branch (`git grep` it); an interface with one implementation and no test double that needs it; validation that duplicates a library the code already calls; concurrency hardening for code with exactly one writer and no concurrent callers (for example a single scheduled job); a `Clone`, lock, or cap added "for safety" with no named failure. If the issue or design asks for the thing, quote that sentence and check that the code builds its narrowest reading — anything past it is a finding; otherwise flag it. (Where code is placed — shared package versus its one consumer — is the scope & coupling reviewer's.)
- **Client-side validation:** If the server validates input (name format, value length, etc.), a client (CLI/SDK/UI) should perform the same validation locally before the round-trip, for immediate user feedback. Missing client-side validation is MEDIUM.

### Scope & Coupling Reviewer

You are reviewing a branch diff against what was asked for, and for dependencies it should not have. Read the project's conventions doc first, then the issue body, the approved spec and plan, and the PR body's Deviations section, then the diff. For every finding, cite the plan task, acceptance criterion, design decision, or conventions rule it breaks — or write "no requirement found".

- **Plan conformance:** For every task, compare what the plan says it produces with what the diff adds. HIGH: a deviation the Deviations section does not list; a listed deviation whose stated reason is false in the diff (for example, "shared because X adopts it" where X does not); a planned item missing with no row. Prescribed fix: conform to the plan, or — when the code is right — the exact Deviations line to add.
- **Not asked for:** A new exported API, config field, health check, metric, background job, sweep, lock, CI step, or validation that no criterion, plan task, or design decision the issue adopts calls for; and mechanism beyond the narrowest reading of the criterion it traces to. MEDIUM; HIGH for a new exported API in a shared package. Prescribed fix: delete, or cut to the narrowest reading. This includes **what earlier review rounds added**: read the earlier findings artifacts, and a past Fix that added behaviour the issue did not ask for is a finding now, with the fix "revert to the plan".
- **Vendor and infrastructure coupling:** A managed-service name, endpoint shape, cluster id, hostname pattern, or orchestrator DNS suffix outside the service's deploy config — in a shared package, a boot-time check, a test fixture, a new schema column, event field or metric name, or a shared script. HIGH when the conventions doc states such a rule. Prescribed fix: depend on the generic capability; the detail moves to deploy config.
- **Premature sharing:** An exported symbol added to a shared package (or a shared test-helper package, script, or CI workflow) that has exactly one consumer on the branch and on the default branch (`git grep` it). MEDIUM; HIGH when the conventions doc has a consumer-count rule. Prescribed fix: move it into the consumer's package and unexport what the consumer does not need. A shared CI workflow or script that names one service is the same finding; the fix is a glob or matrix.
- **Cross-boundary reach:** Code or tests in one service or tool that import another service's internal packages, write to its tables, or read deploy files (chart values, manifests) to drive code. MEDIUM. Prescribed fix: the other side's API or a fake of it; pass values in directly.
- **Coupling the issue forced:** When a finding above exists because an acceptance criterion or adopted design decision demands it, still prescribe the narrowest code fix, and also add a `Decisions needed` row that quotes the criterion and proposes the rewording, so the human fixes the requirement and sibling issues do not rebuild it.

### Standards Reviewer

You are reviewing a branch diff for violations of the project's documented conventions. Read the project's conventions doc first. For every finding, quote the specific section title and rule text that is violated. The categories below are the ones project conventions most commonly govern — check each against what the conventions doc actually says, and skip any the project has no rule for:

- **Routing/handler convention:** If the project mandates one way to define routes (e.g., IDL/protobuf-defined services, a specific router, a codegen step) and forbids hand-written handlers that bypass it, flag any diff that adds a bypassing handler. HIGH when the doc states such a rule.
- **Schema/enum conventions:** If the project constrains how categorical/status values and columns are modeled (e.g., lookup tables vs. raw enum columns, permitted column types), flag migrations/models that deviate.
- **ORM/model tag conventions:** If the conventions doc restricts which ORM/serialization struct tags are permitted, flag any tag outside the allowed set.
- **Migration registration:** If new migrations must be registered in a central list/registry, flag any migration not registered there.
- **Doc-sync / codegen drift:** If changing a CLI command, API, or public interface requires updating specific docs AND/OR running a generation command (with CI failing on drift), flag a diff that changes those without updating ALL required targets and regenerating. Enumerate every target from the conventions doc; a partial update is HIGH.
- **Logging convention:** If the diff uses a logging API/style other than the project's documented one, flag it (severity per the doc's emphasis; typically MEDIUM).
- **Commit-message convention:** Check the branch's commit messages against the project's format (e.g., conventional commits; trailer restrictions such as no `Co-Authored-By`). Flag violations.
- **Linter clean:** Run the project's linter against the diff scope. Any findings (unused variables, ineffectual assignments, shadowing, etc.) are MEDIUM. The linter is the first mechanical gate and MUST pass before push.

## Red Flags (from baseline failure modes)

These are rationalization patterns observed in baseline reviews. If you catch yourself thinking any of these, STOP and re-examine:

1. **"The implementation looks correct, so no test is needed."** WRONG when a behaviour has no test at all: a behaviour needs one test, at the outermost surface that exercises it. It is not a finding when a public-surface test already pins the behaviour, or when the testing guide bans the only test that could be written.
2. **"Tenant isolation is implemented correctly, so cross-tenant access is fine."** WRONG. Implementation correctness and test coverage are independent concerns. A cross-tenant rejection test MUST exist even if the implementation looks solid.
3. **"The diff is too large to review fully."** WRONG. Chunk by directory/package and review each chunk. Never skip files due to diff size.
4. **"This data isn't sensitive, so auth/security is lower priority."** WRONG. Auth requirements are structural and apply regardless of data sensitivity. Every route needs auth; no exceptions.
5. **"Tests pass, so the code is fine."** WRONG. Tests passing proves the happy path works. It does not prove security boundaries hold, error paths are handled, or conventions are followed.
6. **"The values are encrypted, so returning them to users is safe."** WRONG. User-facing list/get endpoints should return metadata only. Even encrypted values should not be exposed in standard responses if the design can separate metadata reads from value retrieval.
7. **"The response type omits the value, so the metadata-only requirement is satisfied."** WRONG. Check what the query LOADS, not just what the response SENDS. A handler that maps to a metadata-only response type but whose service call fetches full records (including the sensitive column) from the data store still violates least-privilege data fetch. Trace the full path: handler -> service -> data layer -> query.
8. **"A test exists, so coverage is fine."** WRONG. A test the testing guide bans is a defect, not coverage. A test that restates a table, constant or config in literals catches nothing: whoever edits the source edits the mirror with it.
9. **"The reviewer found it, so it must be Fix."** WRONG. A finding that adds an option, a rule, or a hardening path the issue did not ask for is Reject ("not in the issue"). Review that only ever adds is a ratchet.
10. **"An earlier review round asked for it, so it belongs."** WRONG. Reviewing the branch into a bigger branch is the PR-level form of reviewing the plan into a bigger plan. Behaviour a past round added without an issue sentence behind it is a finding in this round.
11. **"It traces to an acceptance criterion, so it is in scope."** WRONG when it builds more than the criterion's narrowest reading, or when the criterion itself demands coupling the conventions forbid. Build the narrowest reading and raise the criterion in `Decisions needed`.
