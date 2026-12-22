---
type: Decision
title: Commits And Secrets
x-ai-rulez:
  kind: rule
  id: commits-and-secrets
  metadata:
    priority: high
---

# Commits, issues and secrets

- Use Conventional Commits for commit messages and for issue and pull request titles:
  `type(scope): summary`, for example `feat(cops): ...`, `fix(autocorrect): ...`,
  `chore(deps): ...`. Types in use: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `chore`.
- A cop fix is scoped by cop name, as in `fix(Rails/HttpStatus): ...`. Match `git log`.
- Never commit secrets, tokens or credentials, and never write them into scripts or workflow
  files. CI uses a read-only token and pins actions to commit SHAs.
