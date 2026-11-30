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
Different layers should expose different abstractions.

Before extracting a module, compare it with keeping the operation and private
helpers together. Name what it hides and account for the navigation it adds. An
adapter that forwards calls can still protect callers from a provider's specific
types. Consider collapsing a boundary if it hides nothing, protects no
invariant, and serves no necessary substitution. File length alone does not
justify extraction.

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

For stateful behavior, make transitions and the order of effects easy to follow.
Keep updates that must happen together or in a particular order in the operation
that owns the invariant. For concurrent access, trace one competing read or
write to check whether it can observe or leave invalid state. Separate
computation from external effects when it clarifies the flow without splitting a
cohesive update.

## Comments as design documentation

Follow language and repository requirements for API documentation. Add other
comments when readers need information to use or change the code safely, or to
understand logic that clearer code cannot adequately express.

Interface comments describe the caller contract beyond the signature, including
units and edge cases. Lead with what the caller gets before input rules;
describe behavior without exposing internals. Implementation comments explain
rationale, invariants, assumptions, and non-obvious trade-offs. Do not restate
code. Check that each comment holds on every path it describes.

A review discussion or correction does not by itself justify a comment. State
the lasting reason directly, without task or review history. When choosing a
deliberate simplification with a known ceiling, state the ceiling and what would
force a more complex design.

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
Check how each option handles a plausible change and whether it is feasible to
implement. When you can foresee a change that would justify a more complex
design you decided to defer, name it. If only one design is viable, explain the
constraint that rules out the alternatives. For mechanical changes, follow the
established design.

Keep improvements inside the requested scope. Explain the current complexity,
how the design reduces it, and its main trade-off. Report a red flag only with
its concrete cost: coordinated edits, leaked knowledge, or work callers must
repeat.
