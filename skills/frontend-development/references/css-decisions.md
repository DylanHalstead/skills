# CSS decisions and review

Use these checks when the cascade, browser support, responsive layout, or
stylesheet modernization affects the requested behavior. Follow the project's
styling architecture; these checks do not authorize a migration.

## Choose a compatible mechanism

- Resolve browser support from the brief and project configuration before
  choosing a native feature. Prefer the native feature when it serves the
  required behavior across supported browsers. For progressive enhancement,
  start from usable content and controls; an unsupported effect must not leave
  them hidden or inoperable. If support is unspecified, preserve the project's
  working baseline and treat uncertain features as enhancements. If a feature is
  required for core behavior, surface the support assumption rather than
  silently raising the minimum browser requirements.
- Base a query on what actually changes. Use a container query for a reusable
  component that responds to its own available width, and a media query for
  viewport-driven behavior such as switching the page shell's navigation. Use
  ordinary flow or intrinsic sizing when no breakpoint is needed.
- Check the cascade at its owners: entry stylesheet, vendor styles, shared
  tokens, and component rules. Follow the existing layer order. Within the same
  origin and context, normal unlayered declarations beat normal layered ones;
  later layers beat earlier layers. For `!important`, both comparisons reverse.
  Trace competing rules before changing layer membership: moving a declaration
  can change the winner without changing its selector or value.

## Modernize within scope

For an explicit modernization that should preserve behavior, identify the
rendering and interactions that must stay the same across relevant widths, input
states, themes, and supported browsers. Compare before and after where
precedence, sizing, or fallbacks could change. For example, replacing stepped
breakpoints with `clamp()` changes intermediate values even if the endpoints
match. Treat such changes as behavior changes and flag them separately unless
they are in scope. Do not report browser or rendering parity from source
inspection alone.
