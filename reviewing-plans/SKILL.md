---
name: reviewing-plans
description: Use when an implementation plan draft exists and needs review for security, quality, and standards compliance before execution begins or before presenting it for approval
---

## Overview

The plan's author cannot review their own plan effectively. Fresh-context subagents reviewing along a single dimension each will catch defects that a single generalist pass rationalizes away or buries in noise.

This skill dispatches four parallel reviewer subagents — security, quality, standards, and requirements & boundaries — each with a focused rubric. The fourth reviews the issue's own criteria and the plan's placement of code, because a plan that faithfully builds a badly shaped criterion passes the other three. Their findings are triaged, fixes applied inline to the plan, and a summary table produced.

## Project conventions doc

This skill stays at the workflow level; every project-specific rule (coding style, auth model, schema conventions, commit format) lives in repo-level files, NOT here. Resolve them once, up front:

- **Prose conventions — the "conventions doc" and the "testing guide":** resolve both per "Project standards docs" in `$SKILLS_ROOT/feature-pipeline/conventions.md` (root `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `CONVENTIONS.md`, `STANDARDS.md`, `STYLEGUIDE.md`/`STYLE.md`, `TESTING.md`, the docs they link to, and scoped docs for the directories the plan touches). "Read the conventions doc" below means this resolved set, and every reviewer gets the full list of paths.
- **Machine-enforced style — also consult:** `.editorconfig` and the project's linter/formatter configs. These are the source of truth for formatting/lint rules the plan must respect.

If no conventions doc exists, note that in the findings table and review against the universal rubric categories alone. To generate one from the codebase for future runs, use the `identify-standards` skill.

## Process

1. **Dispatch four reviewers in parallel** — send four Agent tool calls in a single message, one per dimension. Resolve the project's conventions doc as described in "Project conventions doc" above. Each subagent receives: the plan file path, the matching rubric below (verbatim), the paths of every file in the conventions doc and the testing guide's path (or "none"), the issue number, the spec (see "The spec" in `$SKILLS_ROOT/feature-pipeline/pipeline-state.md`: the issue's `Spec` artifact from `gh issue artifact list <issue> --json name,body`, or the spec comment on a comment-mode issue), and the issue body (the requirements & boundaries reviewer also reads every design section the issue cites), and the instruction: "Read the conventions doc first, and the testing guide if there is one. For every finding, quote the specific project rule by name that is violated (or cite the codebase precedent if the rule is architecture-derived rather than written down). Output findings as a structured list: `| task/step | defect description | severity | rule cited |`." If a reviewer returns garbage (no structured findings, off-topic, or fewer than 3 sentences), re-dispatch that single reviewer once with a more explicit prompt. If the re-dispatch also returns garbage or off-topic output, perform that dimension's review yourself inline in the current context using the same rubric, and note the fallback in the findings table.

2. **Collect findings** — gather all findings into a unified list with columns: `task/step`, `defect`, `dimension` (security/quality/standards/boundaries), `severity` (high/medium/low).

3. **Triage each finding** — for each finding, decide:
   - **Fix:** edit the plan inline to resolve the defect. State what was changed.
   - **Reject:** the finding is incorrect or not applicable. State why in one line.
   - **Ask:** the defect is in the issue's own text — an acceptance criterion, a "Done when" bullet, or a design decision the issue adopts — so editing the plan alone would override the contract. Plan the narrowest reading that avoids the defect, and add a **numbered yes/no sign-off question** to the gate (`plan-feature` Phase 6) that quotes the criterion, says what building it as written would cost, and proposes the rewording. Unanswered means not built, as for every sign-off item. Only requirements & boundaries findings take this disposition.
   - **Defer:** ONLY a major refactor, as "Implement, don't defer" in `$SKILLS_ROOT/feature-pipeline/conventions.md` defines it. File a GitHub issue with `gh issue create` and record its number in the findings table. A valid finding that is not a major refactor is Fix: add the task to the plan. Never defer to a `TODO` task or an unfiled "follow-up".

4. **Re-check interfaces after fixes** — if any fix changed a task's Interfaces (Produces/Consumes) section, re-dispatch ONLY the quality reviewer on the updated plan to verify the fix didn't create new interface mismatches.

5. **Output a findings-disposition table** — final output format:

   ```
   | # | Task/Step | Defect | Dimension | Severity | Disposition | Notes |
   |---|-----------|--------|-----------|----------|-------------|-------|
   ```

## Reviewer Rubrics

> **Adapting the rubrics to your project:** The categories below are universal, but the concrete rule for each category lives in the project's conventions doc and codebase. Before dispatching, skim the conventions doc and note the project's specifics (its routing/handler convention, auth mechanism, ORM/schema conventions, logging style, migration registration, doc-sync requirements, commit-message format). Feed those specifics to the reviewers alongside the category. Where a category does not apply to the project (e.g., no multi-tenancy, no CLI), the reviewer skips it. Examples in each bullet are illustrative — replace them with the project's actual rule.

> **Profile-driven dimensions (when invoked by the feature pipeline):** If a domain **profile** is active (`$SKILLS_ROOT/feature-pipeline/profiles/*.md` per the portability note in `conventions.md`), its reviewer slice is the source of truth for *which* dimensions to run. The four rubrics below are the `backend` profile. The `frontend` profile substitutes accessibility / responsive / design-fidelity / client-security for the Security rubric and keeps Quality + Standards + Requirements & Boundaries; full-stack runs both sets plus the seam's contract-consistency / error-propagation / validation-parity checks. Read the active profile and dispatch one fresh reviewer per dimension it names (group related dimensions where sensible — the "four parallel reviewers" count is a default, not a fixed set); keep each reviewer fresh-context and single-focus.

### Security Reviewer

You are reviewing an implementation plan for security defects. Read the project's conventions doc first. Check every task and step against these categories:

- **Authn/authz on every new route/endpoint:** Every externally- or internally-reachable route MUST specify its auth mechanism. If the project has more than one server surface (e.g., a public API and an internal service), each has its own auth requirement — check the conventions doc and codebase precedent for how routes are registered as protected. This is often an architecture-derived rule not written down explicitly; if so, cite the codebase precedent (the file where existing routes register their auth) rather than a doc quote. There are NO exceptions based on data sensitivity. If a task registers a route and does not mention auth configuration, that is a HIGH severity finding.
- **No secrets/keys/signatures in logs:** No step may log a full request or response object, because requests carry auth context (API keys, tokens, signatures). Logging must use specific named fields only. If a step logs a whole request/response object or similar full-object serialization, that is a HIGH finding regardless of what data the service "primarily" handles. The concern is the auth fields present on every request, not the domain data.
- **Tenant isolation on every query (if the project is multi-tenant):** Every data-access method that takes a resource ID must also scope by tenant (org/account/user). If a plan describes a query by resource ID without mentioning authorization that the caller owns that resource, flag it.
- **Fail-closed defaults:** If the plan is ambiguous about whether auth is required, the answer is yes. Never rationalize "this data isn't sensitive" as a reason to skip auth.
- **Input validation at trust boundaries:** Every field that crosses a trust boundary (a network request, a counterparty file, user input) must have validation specified (length limits, format regex, etc.). This does not apply to in-process library APIs called by our own code, test fakes, or generated code; a cap on a value our own producer writes is not a finding.

### Quality Reviewer

You are reviewing an implementation plan for quality defects. Read the project's conventions doc first. Check every task against these rules:

- **Interface consistency (Produces/Consumes):** For EVERY method/type listed in a task's "Consumes" section, verify that EXACTLY that name appears in another task's "Produces" section. If a consumer references a symbol from Task 2, then Task 2's Interfaces/Produces section must explicitly list that symbol. Implementation details in step bodies do NOT count — only the formal Interfaces section matters. A mismatch is a HIGH finding. Check EVERY consumer against EVERY producer systematically; do not skip any.
- **Test coverage per behaviour:** Every behaviour a task introduces must have a test step, at the outermost surface that exercises it (a public API or wire-level test). A behaviour with no test step is MEDIUM. A second, lower-level "dedicated unit test" for a behaviour a public-surface test already pins is a duplicate: prescribed fix, delete the lower one — never add a higher one on top. A function with no bug for a test to catch needs no test. When a testing guide exists, it overrides this rule: check every planned test step against the guide, flag a step that plans a test the guide bans as HIGH (cite the guide's section), and do not require a test the guide bans.
- **Error paths specified:** Every operation that can fail must describe what happens on failure (return error, retry, rollback, etc.).
- **Scope fidelity (both directions):** Open the issue body, not only the spec. (1) Every acceptance criterion and "Done when" bullet maps to a task; a missing one is HIGH. (2) Every task maps to an issue sentence or to a row in the spec's `### Taken from the design, not the issue` list; a task with neither is HIGH, prescribed fix: delete the task or file it as a new issue with `gh issue create`. (3) A task that maps to a sentence builds the narrowest reading of it: mechanism beyond what the sentence demands (an extra check, a stricter rule, a shared API "so others can use it") is HIGH, prescribed fix: cut the task to the narrowest reading. Anything the plan builds from the issue's "Out of scope" list is HIGH, whatever the justification.
- **No live environment:** A task, test step, or verification that needs a live environment, cluster credentials, or a manual recording is HIGH (`conventions.md` § No live-environment acceptance). Prescribed fix: the in-repo test, with fakes or synthetic data, that replaces it.
- **Simplicity:** Flag, with prescribed fix "delete": an exported symbol, option, or config field no task consumes; with prescribed fix "move into the consumer": an API placed in a shared package that exactly one task consumes; an interface with one implementation and no test double that needs it; validation that duplicates a library the code already calls; hardening for a dev-only path, or concurrency hardening for code with exactly one writer and no concurrent callers. A delete finding counts the same as an add finding.
- **Dependency ordering:** If Task B consumes from Task A, Task A must appear earlier in the dependency graph. Circular dependencies are HIGH.

### Requirements & Boundaries Reviewer

You are reviewing the requirements under an implementation plan, and where the plan puts code. Read the project's conventions doc first, then the issue body, the spec, and the design sections the issue cites, then the plan. The other reviewers check that the plan builds what the issue says. You check whether what the issue says is shaped right, and whether the plan keeps the code's dependencies narrow. For every finding, state whether the defect is in the **issue text** (disposition Ask) or in the **plan** (disposition Fix).

- **Implementation-shaped criteria:** A criterion or spec decision that prescribes a mechanism where the need is an outcome. The commonest form is a deployment rule — which endpoint, cluster, region, or DNS name a service uses — turned into a runtime check: a hostname regex, a boot-time refusal of a host's shape, an allow/deny list of infrastructure names. A deployment rule is met by deploy config. HIGH. Ask, with the outcome rewording; the plan builds no check.
- **Vendor or infrastructure specifics in shared layers and contracts:** A managed-service name, endpoint shape, cluster id, or orchestrator DNS suffix in a shared package, a generic criterion, a new schema column, event field or metric name, or a shared script or CI workflow. The generic capability (a database, an object store, a bus) is the dependency; the vendor is a deployment choice. HIGH when the conventions doc states such a rule, MEDIUM otherwise. Prescribed fix: the generic name, with the vendor detail moved to the service's deploy config.
- **Premature sharing:** A task that puts code — an API, a test helper, a script, a workflow step — in a shared package or file when the plan has one consumer, justified by consumers that do not exist yet ("other services will need it"). MEDIUM, HIGH when the conventions doc has a consumer-count rule. Prescribed fix: place it in the consumer's package; it moves when the second consumer arrives. A spec decision that mandates the sharing is Ask.
- **Escape hatches:** A step of the form "if X turns out to be true, add Y", where Y is a workaround — a mask, an exemption, a flag, a skip list. MEDIUM. Prescribed fix: decide now from the code, or turn it into a gate question; never pre-authorise a workaround.
- **Cross-boundary reach:** A task in which one service's or tool's code or tests import another service's internal packages, write to its tables, or read its deploy files. MEDIUM. Prescribed fix: the other side's API, or a fake of it.
- **Criteria the component cannot violate:** A criterion copied from a shared template that cannot apply to this component (a scan for protocol output the component never produces, a rule for a dependency it does not have). LOW. The plan writes no test for the inapplicable part; Ask to scope the criterion.

### Standards Reviewer

You are reviewing an implementation plan for violations of the project's documented conventions. Read the project's conventions doc first. For EVERY finding, you MUST quote the specific section title and rule text that is violated. The categories below are the ones project conventions most commonly govern — check each against what the conventions doc actually says, and skip any the project does not have a rule for:

- **Routing/handler convention:** Many projects mandate one way to define routes (e.g., protobuf/IDL-defined services, a specific router, a code-generation step) and forbid hand-written handlers that bypass it. If the conventions doc states such a rule and a task violates it, that is a HIGH finding.
- **Schema/enum conventions:** Projects often constrain how categorical values, status fields, and columns are modeled (e.g., lookup tables vs. raw enum columns, required column types). Flag migrations/models that deviate from the documented pattern.
- **ORM/model tag conventions:** If the conventions doc restricts which ORM/serialization struct tags are permitted, flag any tag outside the allowed set.
- **Migration registration:** If the project requires new migrations to be registered in a central list/registry, every migration task must include that step.
- **Doc-sync requirements:** If changing a CLI command, API, or public interface requires updating specific docs and/or running a generation command (and CI fails on drift), a task that changes those without the corresponding doc/generation steps is a HIGH finding. Enumerate ALL required targets from the conventions doc.
- **Logging convention:** Verify logging examples in the plan match the project's documented logger API and style.
- **Commit-message convention:** Check the plan's commit-message guidance matches the project's format (e.g., conventional commits, trailer restrictions).

## Common Mistakes

These are common failure modes in plan reviews — watch for them and do NOT repeat them:

1. **Severity rationalization based on data sensitivity:** "The data is just metadata/tags, so auth is lower priority." WRONG. Auth requirements are structural and apply regardless of what data a service handles. Every route needs auth; no exceptions.
2. **Interface-consistency blindness:** Reviewing tasks in isolation without cross-referencing Produces/Consumes declarations across the full plan. You MUST systematically check every Consumes entry against producer Interfaces sections.
3. **Diluting findings with noise:** Focus on real defects per the rubric. Do not flag stylistic preferences or speculative concerns that aren't backed by a specific project rule or rubric item.
4. **Conflating step-body implementation with formal interface contracts:** A method that appears in a task's code snippet but is NOT listed in the task's Interfaces/Produces section is NOT formally produced. Consumers that reference it have a dangling dependency.
5. **Reviewing the plan into a bigger plan:** A plan review may add a task only to close a gap against the issue, or a test the issue's acceptance criteria require. It does not propose new behaviour, options, validation, or hardening. Those are "not in the issue" — Reject, or a new issue.
6. **"The issue asks for it, so it is in scope."** Tracing a task to a sentence proves fidelity, not fit. A criterion can demand coupling the project does not want — a vendor check, a shared API for a hypothetical caller. Questioning it is the requirements & boundaries reviewer's job, and the answer goes to the human as an Ask, not into the code.
