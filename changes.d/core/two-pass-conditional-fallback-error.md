---
links:
  '#1141': https://github.com/dahlia/optique/issues/1141
  '#1146': https://github.com/dahlia/optique/pull/1146
---
 -  Fixed two-pass parsing when `withDefault()` wraps a required repetition
    in a `conditional()` default branch.  If the fallback throws and no
    usable partial value is available, the runner reports the fallback
    error and skips the second context call, including when the repetition
    is wrapped in `group()`.  [[#1141], [#1146]]
