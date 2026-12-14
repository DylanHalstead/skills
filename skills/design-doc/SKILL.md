---
name: design-doc
description: "Draft, revise, or review engineering design docs, RFCs, architecture options docs, ADRs, and project overviews. Use when framing a technical problem, comparing approaches, recording architectural decisions, or aligning project documentation across artifacts. Skip tracker tickets, PR descriptions, runbooks, READMEs, and implementation."
---

# Design documents

Write for decision-makers and future maintainers who were not part of the
discussion. Explain the problem, the evaluated approaches, and what was decided
and why.

## Ground the document

Read existing documents and their comment threads before rewriting so inline
decisions and context are not lost. Verify current behavior and constraints
against code, data, and downstream consumers when touching a shared contract.

When a decision changes, update linked artifacts that are in scope and flag
out-of-scope docs or tickets that now contradict it so contradictions do not
linger.

## Frame before specifying

Open with the problem and current behavior before introducing schemas, APIs, or
implementation details. A reader should understand why the current setup falls
short before seeing a proposed contract.

Keep the main narrative scannable. Move bulky lookup tables, payload dumps, and
historical details into appendices or collapsible sections when the platform
supports them.

## Compare options and record decisions

When comparing approaches, give each option a parallel concrete example showing
every moving part (for example, both producer and consumer, not only one). When
the document specifies an interface or data model, include the full proposed
contract or schema of the chosen option so the document stands on its own.

Separate settled decisions from open questions; never mix them in one list. For
each settled decision, state the rejected alternative and why it was not chosen.
A compact `Question | Chosen | Alternative | Why` table works well when there
are several related choices.

When selecting a subset by evaluating a bounded set of candidates (such as enum
values or upstream fields), record both included and excluded items with a brief
reason so future readers do not repeat the audit.
