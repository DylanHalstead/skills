---
name: ruby-development
description: "Write, test, review, refactor, and debug Ruby code using version-aware idioms and explicit value and failure contracts. Use for Ruby implementation, code review, failing tests, and performance work, including Rails models, concerns, callbacks, components, authorization, feature flags, queries, jobs, and migrations. Skip non-Ruby work."
---

# Ruby development

Follow repository instructions and existing conventions for code organization,
tests, formatting, and dependencies.

## Establish the runtime

Read the project's Ruby version files, `Gemfile`, and `Gemfile.lock` before
using version-dependent syntax or APIs. Use the project's Bundler and binstubs;
the shell's default Ruby may differ from the project's runtime. Inspect the
owning code and its callers rather than inferring a framework from directory
names alone.

For Rails work, read the sections of [Rails mechanisms](references/rails.md)
that govern the change. Follow behavior across sections when it crosses a
boundary: a callback that enqueues a job after commit needs both callback timing
and job guidance. Skip the reference for code that does not use Rails.

## Values and failures

- Distinguish an absent key from a present `nil` or `false`. Use `key?` when
  presence matters and `fetch` when a missing key should fail or use a default.
- `value || default` replaces `false` too. Preserve explicit false values when
  they are meaningful input. Standard Ruby `compact` removes `nil`; Rails
  `compact_blank` also removes `false` and other blank values.
- Safe navigation handles a `nil` receiver, not invalid input or a missing
  method on a non-nil object. Do not convert a broken required relationship into
  an unexplained nil result.
- Rely on duck typing for objects your own code passes in; skip `is_a?`
  assertions and type or blank checks on internal arguments. Validate where
  untrusted data enters, such as user input, uploads, and external payloads. Do
  not re-check what Ruby enforces: required keywords raise when omitted, and
  `ENV.fetch` raises for a missing variable.
- Preserve the owning method's failure contract: a boolean result, a value, or
  an exception are different interfaces. Rescue errors you can handle at that
  boundary; do not turn a failed write or external operation into success.
- Distinguish a successful lookup with no match from a failed retrieval. Keep
  `nil` when it means absence under the single-record lookup's contract; return
  an empty collection when a collection query succeeds with no matches. Use an
  explicit result when callers need to branch on failure, or raise when they
  should stop or retry. Add a custom exception class only when a caller handles
  it differently.
- Check mutation and object ownership before using bang methods or sharing
  arrays/hashes. A method's `!` suffix signals a more dangerous counterpart, not
  one universal guarantee about mutation or exceptions.

## Objects and construction

Choose an object by its contract, not its directory. Use `Data.define` for a
fixed-member value with value equality and no member writers; use `Struct` or
another mutable object when changing members is part of the contract. A hash
fits genuinely variable keys. Use an ordinary class when construction,
invariants, behavior, or lifecycle need an explicit interface.

`Data` freezes the instance, not nested strings, arrays, or hashes, and does not
validate member types. Ruby code normally shares argument objects; copy or
freeze a nested value only when the object keeps one that callers are known to
mutate later. Translate external keys, units, and representations at the owning
boundary so callers work with the application's concepts.

## Verification

Use the repository's test framework and fixture conventions rather than adding a
new one. Assert observable results and failures, including omitted, nil, empty,
and false input when those distinctions affect the contract. Make required setup
and evaluation order visible.

Run focused tests and the configured formatter/linter using the project runtime.
Expand checks when shared behavior changes. Report checks that could not run and
their prerequisites; do not infer success from unexecuted tests.

### Readable tests

Keep each test's scenario, action, and expected result easy to see. Prefer a
little duplication over helpers, inherited setup, or parameter tables that force
readers to reconstruct the behavior elsewhere. Extract shared setup or
assertions only when the abstraction makes the tests easier to understand. Name
tests for the behavior they protect; parameterized failures should identify the
failing input as well as the expected outcome.

Keep examples independent and deterministic. Create only the data the scenario
needs, persist it only when exercising persistence, and isolate external I/O at
the boundary. Use fixed inputs for regression cases; randomized testing needs
reproducible failures rather than incidental random factory values.

### When using RSpec

- Use `describe` for the method or feature, `context "when ..."` (or `with` /
  `without`) for a meaningful condition, and `it` for the observable result.
  Keep nesting shallow enough that setup and expectations remain easy to trace.
- Prefer explicit contexts and examples for distinct scenarios. Parameterization
  fits uniform input variations when the cases, expectations, and failure output
  stay clear; avoid branches in the test body that select different behaviors.
- Consider `shared_examples` when multiple examples exercise a named, shared
  contract. Keep its dependencies and parameters small and visible. Explicit
  `it_behaves_like` calls can make the cases and documentation output clearer
  than a generated loop, but do not introduce shared examples just to remove a
  few repeated lines.
- Use locals for example-specific setup and inline constants that need no alias.
  Use `let` when memoized setup is shared or varies meaningfully by context, not
  for every value. Remember that `let` is lazy; use `let!` or an explicit setup
  step when state must exist before the action under test.
- Keep related assertions for one result together; `aggregate_failures` can
  report independent mismatches without hiding later checks behind the first
  failure. Split examples when they exercise different behaviors.

Further reading (optional): [RSpec Style Guide](https://rspec.rubystyle.guide/),
[RSpec shared examples](https://rspec.info/features/3-13/rspec-core/example-groups/shared-examples/),
and
[thoughtbot on testing trade-offs](https://thoughtbot.com/blog/a-journey-towards-better-testing-practices).
