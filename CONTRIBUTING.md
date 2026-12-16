# Contributing

Thank you for considering contributing to this project!

## Report a Bug

Open an issue describing the expected vs. actual behavior, steps to reproduce,
and the environment (language version, platform, relevant dependencies).

## Request a Feature

Open an issue with the use case and why it belongs in this project. Discuss
before opening a pull request.

## Pull Request Workflow

1. Open an issue, then create a branch from `test` named `<type>/<issue>-<slug>`
   (for example `fix/42-balance-refresh`). Allowed types:
   `feat fix chore docs test refactor perf ci build style security sync` (`sync/*` is used by the back-merge automation).
2. Make your change. Keep commits scoped to a single concern.
3. Commit with conventional commits (e.g. `docs: ...`, `feat: ...`, `fix: ...`).
4. Open the pull request into `test` with `Closes #<issue>`. Changes are promoted
   `test` → `preview` → `main` with merge commits; never push directly to these branches.
5. Delete the feature branch after it is merged.

## Coding Standards

- Follow the project's existing code style and patterns.
- Run static analysis/linting tools before pushing (if configured).
- Keep changes focused; avoid committing commented-out code or dead weight.
- Update documentation when changing user-facing behavior.

## Testing

- Run `npm run lint`, `npx tsc --noEmit`, `npm run test:run` and `npm run build` locally before submitting a PR.
- Add tests for new functionality.
- Ensure all existing tests pass.

## Commit Authorship

No AI attribution in commits. Do not add `Co-Authored-By` or `Claude-Session`
trailers.