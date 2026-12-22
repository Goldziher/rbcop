---
type: Concept
title: rbcop
x-ai-rulez:
  kind: context
  id: rbcop
  metadata:
    priority: high
---

# rbcop

Rust reimplementation of RuboCop 1.92.2 on Prism. The target is byte-identical output to RuboCop
(offenses, ranges, messages, `[Correctable]`, autocorrect, formatters, exit status). `README.md`
covers install, usage, parity and speed.

## Build and gates

- `cargo build --release` (Rust 1.95+; `rust-toolchain.toml` pins the toolchain CI uses). The binary
  is `target/release/rbcop`.
- The build uses the patched `vendor/ruby-prism` (package `rbcop-ruby-prism`) and `vendor/rubydex`
  (package `rbcop-rubydex`), both workspace members.
- `scripts/ci.sh` is the gate: `cargo fmt --check`,
  `cargo clippy --release --all-targets --no-deps -- -D warnings`, `cargo build --release`,
  `cargo test --release`. With `RBCOP_CORPUS` and `RBCOP_ORACLE` set it also runs the corpus
  checks (`check-cops.sh all`, `check-cold.sh`, `check-plugins.sh`, `check-generated.sh`,
  `check-cache.sh`, `check-autocorrect-all.sh`). Run it before pushing.
- `.github/workflows/ci.yml` runs the fast tier of `scripts/ci.sh` on pull requests and pushes to
  master. `.github/workflows/release.yml` is `workflow_dispatch` only.
- `poly lint --workspace never .` runs the per-file lint tier (see `docs/DEVELOPMENT.md`).

## Tests and fixtures

- `cargo test` replays recorded RuboCop output (`tests/spec_corpus`, `tests/scenarios`,
  `tests/formatters`, `tests/show_cops`, `tests/autocorrect`). Recording scripts and the
  oracle gates need RuboCop 1.92.2 (scripts read `$RUBOCOP`).
- The `fixtures` CI job runs `scripts/check-fixtures.sh`: it re-records the fixtures under `tests/`
  with RuboCop 1.92.2 and fails when any file changes. Never hand-edit a recorded fixture.
- `docs/known-gaps.md` lists deliberate differences from RuboCop and why files are in
  `scripts/*-skip.txt`. Update it with the change that adds or closes a gap.

## Docs to read first

- `docs/porting-cops.md`: how a cop is ported and checked.
- `docs/rubocop-config-semantics.md`: the config rules `src/config/` follows.
- `docs/plugins.md`, `docs/migration.md`, `docs/releasing.md`, `docs/upgrading-rubocop.md`.
