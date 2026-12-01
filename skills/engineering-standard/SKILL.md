---
name: engineering-standard
description: "Applies the house engineering standard to software work: repository conventions, scope control, local patterns, readability, idiomatic code, performance, scalability, and evidence-based findings. Use for any request to plan, implement, review, evaluate, or refactor code."
---

# Engineering standard

Scale investigation and verification to the task's uncertainty and risk.

## Conventions

When guidance conflicts, follow this order:

1. Explicit project instructions in `AGENTS.md`, `CLAUDE.md`, project skills,
   lint, formatter, and compiler configuration.
2. Patterns established in the codebase for names, modules, errors, logs, tests,
   and dependencies.
3. Idioms of the language, framework, and standard library in use.
4. General best practices.

Safety rules and explicit user authorization remain global constraints.

For a material change, read two or three comparable implementations. For a small
change, inspect enough nearby code to establish the convention. Check that the
existing pattern fits the new contract and cite it when it supports the choice.
Surface conflicting guidance instead of copying a retired pattern.

## Use the repository's skills

Read the full guidance for each relevant skill. Report overlapping findings
once, and name specialized guidance only when it affected the decision.

Use these companions as applicable:

- **`software-design-philosophy`**: structural refactors or material decisions
  about APIs, module boundaries, abstractions, or architecture, including when
  reviewing those decisions. Fallback path:
  `../software-design-philosophy/SKILL.md`.
- **`domain-driven-design`**: designing, changing, or reviewing business rules,
  invariants, model boundaries, or service boundaries. Skip scripts,
  infrastructure glue, and CRUD with no meaningful domain invariant. Fallback
  path: `../domain-driven-design/SKILL.md`.

Use the advertised `SKILL.md`, or resolve the fallback relative to this skill.
If neither is available, ask for its location and continue independent work.

## Scope and design

Every changed line must trace to the request. Fix the root cause and inspect
other callers of the shared behavior before patching one symptom. Do not mix
unrelated cleanup into the change. Remove imports, variables, and functions that
your change makes dead; report pre-existing dead code instead of expanding the
diff.

For a fix, identify the observable behavior that should change. For a refactor,
identify the behavior that must stay the same. Preserve callers' existing
contracts outside the requested change, including writes, enqueue timing,
errors, and responses. Explain a deliberate deviation before expanding scope.

Prefer familiar code with explicit data flow and visible side effects. Add an
abstraction when it protects an invariant, hides complexity, or removes
knowledge callers would otherwise have to repeat. Name values for their
concepts; distinguish representations when they coexist.

Check the supported contract beyond the example that motivated the change. Test
what the code owns rather than guarantees of the language or framework. Keep
regression cases, operational instructions, and non-obvious rationale at their
owning boundary; leave investigation history out of the result.

## Performance and delivery

Check what changes as data volume and concurrency grow: repeated scans or
queries, unbounded buffers, missing pagination or backpressure, and shared
state. Support performance claims with a round trip, allocation, scan, lock, or
measurement. Do not trade clarity for an unmeasured speedup. Trace the complete
operation, including work before batching, queue payloads, concurrency across
workers, and downstream completion. A local limit or successful enqueue does not
establish a system-wide guarantee.

When adding concurrency, define who owns the work, what bounds in-flight
operations and resources, and who handles completion and failures.

When changing delivery or integration tooling, trace changed inputs through the
trigger, checked-out revision, dependency build, runtime artifact, and terminal
success or failure. Verify that the deployed artifact comes from the intended
revision and includes its runtime dependencies; a passing build alone is not
that evidence.

## Review findings

Trace each defect or material risk from a concrete input or state to a reachable
failure, violated requirement, or regression. At a contract boundary, name what
one side supplies, what the other side expects, and where the mismatch becomes
observable. Label maintainability suggestions separately and describe the
ambiguity or work they remove. A preference or an unrun check is not evidence of
a defect. Report checks you could not run and what would resolve material
uncertainty.

Combine findings when they share a cause and one fix addresses them. In a broad
audit, call a pattern systemic only if at least two concrete instances support
it and grouping changes the fix. Cite representative locations and explain the
shared cost. Order findings by merge impact, then blast radius.
