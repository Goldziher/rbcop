---
type: Decision
title: Cop Conventions
x-ai-rulez:
  kind: rule
  id: cop-conventions
  metadata:
    priority: high
---

# Cop conventions

- RuboCop 1.92.2 is the oracle. When unsure what a cop should do, run RuboCop and match it:
  same offenses, ranges, messages and `[Correctable]` flag.
- One file per cop: `src/cops/<dept>/<snake_name>.rs` (lowercase department directory). `build.rs`
  registers it. Follow `docs/porting-cops.md`.
- Parse with Prism through the vendored `rbcop-ruby-prism`. Change the vendored crate only through
  `vendor/ruby-prism.patches` (`scripts/prism-patch.sh` rebuilds it from the pristine crate).
- A cop or autocorrect change ships a test that fails without it. Recorded fixtures come from
  RuboCop's own output, never from rbcop.
- Checksums in `packaging/checksums/X.Y.Z.sha256` are committed before the release tag
  (`docs/releasing.md`).
