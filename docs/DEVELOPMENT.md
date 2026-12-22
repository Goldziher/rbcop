# Development setup

This page describes the shared toolchain, the lint and format tooling, the AI-assistant configuration and the
commit conventions. The cop-level workflow is in [porting-cops.md](porting-cops.md).

## One pinned toolchain (mise)

`mise.toml` pins the tools that have no version file of their own: `poly` (polylint) and `ai-rulez`. `mise.lock`
records their checksums. Rust comes from `rust-toolchain.toml` and Ruby from `.ruby-version`, as before.
Contributors and CI then run the same tool versions, so a lint result does not depend on what happens to be
installed on a machine.

```sh
mise run setup    # mise install, then `poly hooks install`
poly trust        # once: allows the hooks that poly.toml declares to run programs
mise run lint     # poly lint --workspace never .
```

To change a pin, edit `mise.toml`, run `mise lock`, and update the version in `.github/workflows/poly.yml`.

## Lint and format with polylint

[polylint](https://github.com/polylint/polylint) is one binary, `poly`, configured by one `poly.toml`. Instead of
a toolchain per language, it runs the engines for each language it finds in the repository (ruff, shellcheck,
rumdl, taplo, rubyfmt and others) through one discovery pass, one cache, one report and one exit code. Engines are
signed components, pinned to the `poly` version, downloaded on first use and cached; `rustfmt` and `shellcheck` are
used from `PATH` when present. Pinning `poly` in `mise.toml` therefore pins the engines too.

- `poly lint .` reports findings. Exit `0` is clean, `1` means findings, `2` means the run could not verify
  everything it was asked to. `--workspace never` skips the whole-project phase (clippy, cargo-sort and similar);
  `cargo clippy` already runs in `scripts/ci.sh`.
- `poly fmt .` is a dry run that lists files that would change; `poly fmt --fix .` rewrites them. `poly lint --fix .`
  applies autofixes.
- `poly.toml` holds the configuration. `[discovery] exclude` keeps `vendor/`, the recorded fixtures under `tests/`
  and the generated `.ai-rulez/` files out of every run.
- `poly lock` writes `poly.lock`, which pins remote `extends` bases, Git hook sources and `latest` tools. This
  repository's `poly.toml` uses none of them, so there is no `poly.lock`; it would appear if one were added.

Two things are not enforced yet. `poly lint` reports warnings from its code-quality metrics (function length,
complexity) that this codebase does not meet, and they do not fail the run. `poly fmt` is not a gate:
the tree is formatted by `cargo fmt` (`rustfmt.toml`), and poly's own formatting would rewrite many files, so
`cargo fmt --check` stays the Rust formatting gate and `poly fmt --fix` should be run only on files you touch in
Markdown, TOML and YAML.

## Git hooks

`poly hooks install` writes `pre-commit` and `commit-msg` shims into `.git/hooks`; each one calls `poly hooks`,
which reads the `[hooks]` section of `poly.toml`. No `pre-commit`, `prek` or `lefthook` is needed.

- `pre-commit` runs `poly lint` on the staged files, and `ai-rulez validate` when `.ai-rulez/` is staged.
  Hooks check the staged snapshot, not the working tree: a fix that is not `git add`ed does not count.
- `commit-msg` runs `poly commit`, which rejects a message that is not `type(scope): subject`.

Run the hooks by hand over the whole tree with `poly hooks run pre-commit --all-files`. Skip them for one commit
with `git commit --no-verify`; CI runs the same lint.

## AI-assistant instructions (ai-rulez)

`.ai-rulez/` is the single source of truth for the instructions AI coding assistants read. `ai-rulez generate`
writes the tool-specific files from it: `CLAUDE.md`, `AGENTS.md`, `.codex/config.toml` and `.mcp.json`. They are
listed in `.gitignore` and not committed, so edit `.ai-rulez/` (context in `context/`, rules in `rules/`), then run
`mise run ai-rulez`. `.ai-rulez/ai-rulez.lock` pins the content and outputs. `ai-rulez generate --check` fails
when local generated files are out of date.

## Commit messages, issues and pull requests

Conventional Commits are recommended for commit messages and for issue and pull request titles (the history
already mostly follows them): `type(scope): summary`.

```text
feat(cops): add Style/ExampleCop
fix(autocorrect): keep the trailing comment when joining lines
fix(Rails/HttpStatus): use the status codes of the target's Rack
chore(deps): bump regex
docs: describe the fixtures job
```

Common types are `feat`, `fix`, `docs`, `test`, `refactor`, `perf` and `chore`; the scope is a cop name, a
subsystem (`cops`, `autocorrect`, `config`, `lsp`) or a dependency area. For an issue, a short
`type(scope): what is wrong` title (`fix(cops): Layout/FooBar differs from RuboCop on ...`) with the RuboCop
version and a minimal Ruby snippet in the body is enough. The `commit-msg` hook enforces the commit format locally.

## Optional: automated review

[CodeRabbit](https://www.coderabbit.ai) offers free pull request review for open-source repositories. If the
maintainer wants it, installing its GitHub app is enough to start. A `.coderabbit.yaml` is only needed to exclude
paths (for example `vendor/**` and recorded fixtures) from review.
