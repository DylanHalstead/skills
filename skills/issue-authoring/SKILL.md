---
name: issue-authoring
description: "Draft or refine tracker issues for bugs, features, and engineering tasks. Use when turning findings into tickets, defining ticket acceptance criteria, or splitting work into independently deliverable issues and milestones in Linear, GitHub, or other trackers. Not for implementing the work or writing PR descriptions."
---

# Issue authoring

Write for the person picking up the work. Explain what needs to change, why, and
anything they cannot safely infer. Apply these preferences across trackers
unless the user requests otherwise or a project requires a specific format.

## Establish the work

Start from the supplied context. Investigate gaps that affect scope, expected
behavior, dependencies, or how completion can be verified. Use relevant code,
documentation, existing issues, or external sources as needed; stop when the
work is clear enough to describe.

For bugs, establish observed behavior, expected behavior, and reproduction
details where available. Keep suspected causes separate from verified facts.

Define what would demonstrate completion. Ask about decisions that materially
change the work; leave routine implementation choices to the implementer.

## Write the issue

Use an action-oriented title. For a change to existing behavior, name the
workflow and explain what happens now, what should change, and why. For a new
capability, start with who needs it and what they need to do. For operational
work, name the affected population and intended outcome.

Put essential context before implementation details or links. A short paragraph
is often enough. Use headings or bullets when they help separate distinct
requirements, and an example when it makes the expected behavior clearer.

Keep necessary contracts, existing behavior to preserve, and concrete risks or
rollout constraints. Keep each constraint scoped to the operation it applies to.
Express completion conditions where they clarify the requested behavior without
repeating requirements in a separate checklist. Distinguish open questions and
recommendations from agreed requirements. Brevity must not hide a material risk.

Use plain language and active verbs. Avoid decorative formatting and sentences
that merely introduce or summarize the surrounding text.

Use established context and read existing material before changing it. Preserve
useful decisions and links. Link shared context rather than copying it into
every ticket, while keeping each ticket's requested change understandable.

## Split and link the work

Use the smallest useful set of tickets. Keep work together when it can ship as
one change; separate implementation steps alone do not justify a split. Split at
independent deliverables or necessary deployment boundaries, and preserve those
prerequisites in the blocking relations.

Prefer standalone tickets over subtasks or umbrella parents. Use blocking
relations for real dependencies and related links for context. State additional
conditions, such as deployment or verification, when a relation alone is
unclear.

Group tickets when they share a meaningful outcome. Describe that outcome
briefly; leave task details in the tickets.
