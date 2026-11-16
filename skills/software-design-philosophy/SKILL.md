---
name: software-design-philosophy
description: "Guides and evaluates software design using John Ousterhout's A Philosophy of Software Design (APOSD): complexity, deep modules, information hiding, interface design, error design, and design comments. Use when designing, changing, or reviewing APIs, module boundaries, abstractions, architecture, or structural refactors; when an interface feels complex; or when code seems over-engineered. Skip mechanical changes that preserve the existing design."
---

# Software design philosophy

Use these criteria to judge material design decisions. Prefer changes that
reduce the knowledge and coordination required for future work.

## Complexity

Judge a design by the complexity it imposes on future work:

- **Change amplification:** one decision forces edits in many places.
- **Cognitive load:** a developer must know too much to make a safe change.
- **Unknown unknowns:** it is unclear what a change can affect.

Dependencies and obscurity cause these symptoms. Move knowledge to one clear
owner and make dependencies visible.

## Deep modules

A module's interface is everything callers must know to use it correctly:
inputs, guarantees, effects, failures, ordering, configuration, and relevant
performance or resource constraints. Prefer substantial behavior behind a simple
interface. Judge the knowledge callers need, not method count or file length.

Pull complexity downward. Let the module that owns a concern handle its edge
cases, defaults, and invariants rather than making every caller repeat them.
Different layers should expose different abstractions. A layer that only
forwards calls has not earned its boundary.

Before extracting a module, compare it with keeping the operation and private
helpers together. Name what it hides and account for the navigation it adds. If
removing a boundary loses no information hiding or invariant protection,
consider collapsing it. File length alone does not justify extraction.

Red flags:

- shallow modules and pass-through methods
- information leakage across modules
- modules organized around successive processing steps that repeatedly expose
  the same implementation knowledge
- special and general behavior mixed together
- repeated decisions or assumptions
- interfaces that require long explanations
- vague abstractions such as `Manager`, `Helper`, or `Processor`
- queries named `get`, `build`, `parse`, or `render` that hide external writes

## Information hiding

Organize modules around difficult or likely-to-change decisions they hide. Give
each decision one owner. Shared knowledge of formats, protocols, configuration,
or storage that forces coordinated changes signals a misplaced boundary.

Design around the concept callers need. Prefer the simplest somewhat-general
interface that covers current uses. Avoid speculative generality and multiplying
special-case methods. Introduce an interface type or adapter only when it serves
a required substitution or hides meaningful complexity; define it around the
consumer's collaboration instead of mirroring the provider.

### Observable behavior

Hyrum's Law:

> With a sufficient number of users of an API, it does not matter what you
> promise in the contract: all observable behaviors of your system will be
> depended on by somebody.

Before changing established behavior, inspect consumers for dependencies on
ordering, error details, timing, or mutation, even when undocumented. Choose
compatibility or coordinated migration based on who must change. For unshipped
interfaces whose callers can change together, replace the old form directly.

## Errors and invariants

Design errors out of existence when a stronger interface, type, or default can
make an invalid state unrepresentable. Otherwise, handle an error at one clear
boundary with one policy. Do not spread the same guard or fallback across
callers.

Keep invariants close to the state they govern. Expose operations that preserve
the invariant rather than mutable parts callers must coordinate correctly.

For stateful behavior, make state transitions and the order of effects easy to
follow. Separate computation from external effects when that clarifies the flow.
Keep ordering-sensitive updates in the operation that owns the invariant, rather
than across helpers callers must invoke in a remembered sequence. Do not split a
cohesive operation merely to make each helper pure.

## Comments as design documentation

Write no comment by default. Add one only when a reader would otherwise misuse
the code, change it unsafely, or need to trace other code to understand it.

Interface comments tell callers what they cannot learn from the signature:
contracts, guarantees, side effects, units, ordering, limits, and edge cases.
Lead with the abstraction, what a caller gets, before input rules and edge
cases; describe behavior, not the implementation or guarantees it lacks.
Implementation comments explain why: rationale, invariants, assumptions, and
non-obvious trade-offs. Do not restate code. Check that each comment holds on
every path it describes.

A comment must make sense to a future reader with no task, review, or plan
context. Record the code-level reason itself. When choosing a deliberate
simplification with a known ceiling, state the ceiling and what would force a
more complex design.

## Design process

Scale design work to risk. For a material new or changed interface, exercise the
proposed contract from the caller's side before implementing it. Use existing
callers and tests where they establish the contract; otherwise sketch realistic
caller code. Include a failure or lifecycle case when it could change the
design. Check for repeated setup, branching, cleanup, or remembered call
sequences, and clarify completion and resource ownership when relevant.

Before refining a material design, identify the assumption most likely to
invalidate it. Check it with the smallest useful investigation: existing code, a
focused test or experiment, or authoritative documentation. State any unverified
assumption that affects the recommendation.

For a material boundary or abstraction, compare a second design built around a
different constraint when a viable alternative exists. Use enough interface and
caller detail to explain the difference in hidden knowledge and caller burden.
Check a plausible internal change and implementation feasibility where they
could distinguish the options. If only one design is viable, explain which
constraints eliminate the alternatives. Follow the established design for
mechanical changes without manufacturing alternatives.

Keep improvements inside the requested scope. Explain the current complexity,
how the design reduces it, and its main trade-off. Report a red flag only with
its concrete cost: coordinated edits, leaked knowledge, or work callers must
repeat.
