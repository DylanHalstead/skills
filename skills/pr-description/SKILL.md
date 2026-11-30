---
name: pr-description
description: Use when drafting, revising, or reviewing a pull request title or description, including when opening or publishing a PR.
---

# Pull request descriptions

Write for the reviewer. Explain what changed, why, and what the diff cannot
show.

## Gather context

Read the repository's instructions and PR template. Keep required headings,
order, markers, and checklists. Reuse what you know from the current work. Check
Git or GitHub to fill gaps or verify claims. For a full draft or refresh, read
the current branch diff in full if the context is unclear or stale, the branch
has changed materially, or the user asks for it. For a title or wording edit,
check only the evidence needed for that edit. Ask if you cannot establish why
the change was made.

## Title and body

Write a concise title that describes the change. Follow the repository's PR
title rules; commit-message rules apply only if the repository says so.

When there is no template, use this order:

```markdown
## What

<Describe the changed behavior or contract and where it applies.>

## Why

<Explain the problem and why this approach makes sense.>

## Notes

<Include only context that affects how to review, deploy, or use the change.>
```

Use short paragraphs, or bullets for independent changes. For a small mechanical
change, What and Why can share a paragraph. Omit Notes unless a risk, trade-off,
rollout constraint, deliberate omission, or open decision matters to the
reviewer. Include an issue or design link when it supplies useful context,
validation when it changes confidence in risky behavior, and a visual when it
shows a change the prose and diff cannot. Put the visual beside the point it
explains.

## Edit the draft

Describe the current branch and verify links, behavior claims, and reported
results. Use plain verbs and cut anything the reviewer can see in the diff or
CI: file inventories, commit history, routine checks, and empty placeholders
unless the template requires them. Keep details that explain a decision or help
the reviewer assess the change.
