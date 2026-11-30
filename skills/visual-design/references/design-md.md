# Read, write, and review DESIGN.md

`DESIGN.md` records decisions that should survive across surfaces and sessions.
Its job is to help someone make the next design decision, not reproduce a
screenshot or list every style in the codebase.

## Read and apply an existing document

Identify the product and surface the document governs. Read applicable shared
and scoped guidance, follow relevant links to tokens, primitives, and examples,
and distinguish product-wide rules from exceptions for a particular surface. For
the task at hand, identify what must stay, what is a default, and what the brief
leaves open. Do not turn an example into a rule or an unspecified detail into an
invitation to redesign. An existing document does not need conversion to another
format to be useful.

Treat documented intent as the design authority and the running product as
evidence of what shipped. Where they disagree and it affects the task, name the
mismatch. Do not silently choose a new design, revise the document, or reconcile
unrelated implementation drift.

## Write or update an authorized document

For an existing product, start with approved guidance. Trace values to the
active theme and shared components, then check representative screens or states
where available. Repetition is evidence of a pattern, not proof of intent; don't
promote obsolete tokens, a one-off exception, or a local override into a
product-wide rule. A screenshot or reference site can show an observable
treatment, not the designer's rationale or internal token names. Label a
reconstruction as a draft and omit unverified values.

For new or changed direction, document decisions the user has agreed to. Keep
proposals and unresolved conflicts separate from governing rules. When editing
an existing file, preserve its scope, format, and unaffected decisions. A
request to write or review the document does not authorize changing product
code.

Include only guidance that will change a decision on another surface:

- **Purpose and character.** Say who uses the product, what they come to do, and
  what that means for the design. Use a concrete reference when it helps; name
  the quality to borrow and what should not carry over.
- **Roles and boundaries.** Say what each relevant color, type, spacing, or
  elevation role is for, which roles can be paired, and when the default
  changes. Distinguish, for example, a dense working surface from a public
  landing page rather than imposing one layout and density across both.
- **Components and states.** Point to a canonical component or rendered example
  and explain when to use its variants. Include relevant narrow, focus, error,
  or loading behavior when it changes the design. Record recurring motion and
  copy decisions only where they are part of the product's language.
- **Values and ownership.** Link to the active theme or token source instead of
  maintaining a second inventory. Record exact values when the document owns
  them or a named consumer needs a portable export. Make the owning source
  clear; don't keep parallel copies that can drift unnoticed.

For example, “Use the accent for the next action; keep table selection distinct
with a neutral fill and a visible selection marker” helps an agent decide how to
design a results view it has never seen. “Use a clean, premium palette” does
not. A useful exception would explain when a domain-specific color encodes data
and how a user can distinguish it without relying on color alone.

## Review the document

- Trace exact values and component references to their owning sources. Check
  that links resolve and that prose, tokens, and examples do not contradict one
  another. Flag unsupported claims and irrelevant inventories.
- Walk through one realistic new surface and one relevant exception or narrow
  state. Can a reader choose the hierarchy, color roles, and component variants
  without guessing or copying a reference layout wholesale? If two plausible
  readings lead to different results, identify the missing usage rule or scope.
- Separate document checks from rendered checks. Token contrast checks do not
  establish legibility on an actual gradient or image, and a static walkthrough
  does not prove that an agent will consistently follow the document. When
  comparing versions for agent use, try the same brief in clean sessions and
  judge the resulting decisions against the agreed rules.

## Format and optional tooling

Use the project's format. Plain Markdown works for a human- and agent-readable
project contract. When a consumer expects Google's structured `DESIGN.md`
format, check the
[format specification](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md)
for the version the project uses. It supports YAML tokens in front matter or
fenced blocks, and Markdown prose for application guidance. Use the project's
validator or Google's
[CLI](https://github.com/google-labs-code/design.md#cli-reference) for format
compatibility; inspect an export only if a downstream consumer needs it. Lint is
not a substitute for reviewing prose. No Stitch integration is required to read
or write a repo-local document.
