# Shape: iterative

Ship the simplest useful thing first, then evolve it. Each issue is a story: something a user,
an operator or another system can do end to end once it merges. Each later story adds one
capability on top of the last.

## When it fits

- The epic delivers a new capability, and part of it is useful on its own.
- Feedback from the first version should shape the later ones.
- Existing pieces move onto the new capability over time, one family at a time.

It fits badly when nothing is usable until everything is done, or when the work is converting
many similar units. Use `sequential` for that.

## Ordering

- **The simplest thing first.** The first story is the smallest version that works end to end,
  even if it is rough. Each later story adds one capability: richer data, a better editor, an
  automated sender, history.
- **Nothing lands before the story that first uses it.** Code, tables, APIs, components, metrics
  and docs arrive with the story that needs them. No groundwork issues.
- **Moving an existing piece is one story.** It converts the piece, switches its callers to the
  new path, and deletes the old code, all together. Group pieces into families that move at
  once.
- **Design first, if there is a design.** Importing the design into the repo can be its own first
  issue, and every story that changes a screen is blocked by it.
- **Ordering rules that aren't blockers** go in the epic body, not in `after`. For example,
  "starts once the earlier moves have run in production for 7 days with this metric flat".
  Put the days in `soak_days` too.
- The last story usually removes the old path entirely.

## Issues

Title: the outcome, in the user's words, such as "Edit the welcome email in the admin, and new
sign-ups get the published version". Use `kind: "story"`. Leave out `n` unless the order really
matters to readers.

Default sections:

1. `## User story`: "As a <who>, I want <what>, so that <why>."
2. `## Context`: what exists after the earlier stories, and what this story changes, with links
   to any design sections.
3. `## Acceptance criteria`: checkboxes, each concrete and checkable. Write out types, error
   codes, user-facing messages and limits. Include "Metrics: none new" or the new metric names.
4. `## What exists already`: verified facts with `file:line`, then "Provided by earlier
   stories", naming each one.
5. `## Decisions already made`: choices the implementer should not reopen, each with its reason.
6. `## Scope`: a table of files and changes, and code contracts where the shape matters.
7. Test plan: tests through the real surface, such as HTTP handlers in-process, the database for
   real, and screen tests. If the repo allows a check in staging, say where it is recorded.
8. `## Not in this story`: what a reader might expect that is left out, and where it goes.

## The epic body

1. One paragraph on today's state and one on where the epic ends up.
2. `## How the work is cut`: the story rule, the order and the capability each story adds, the
   rule for moving existing pieces, and anything decided for the whole epic.
3. `## Stories`: a table of issue, story and Blocked by, then any ordering rules that aren't
   blockers. Use `{{issues}}` for the checklist, or one `{{id}}` token per row.
4. A map table when existing pieces move: each piece, where it lives today, and the story that
   moves it.
5. `## Not in this epic`.
6. `## Done when`: every story closed, the old path gone, and the end state checked.
