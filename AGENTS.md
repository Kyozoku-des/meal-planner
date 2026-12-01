# AGENTS.md

Shared instructions for every coding agent (Claude Code, Codex, Copilot, Cursor, …) working in this repo. Personal preferences such as tone, verbosity and shell go in your own user-level config or CLAUDE.local.md, not here.

## Project

<!-- TODO -->

## Working rules

- Keep changes small and scoped to the task. No drive-by refactors, renames or reformatting of unrelated code.
- Follow the patterns already used in the surrounding code before introducing new ones.
- Ask before adding, removing or upgrading dependencies.
- Don't weaken, skip or delete tests to make them pass. If a test looks wrong, say so.
- When a coherent unit of work is verified, suggest committing it before starting the next one.

## Git

- `main` is the only long-lived branch and must always be releasable: every merge passes CI.
- Never commit to `main`. Branch from an up-to-date `main` as `feat/<desc>`, `fix/<desc>`, `chore/<desc>` or `docs/<desc>`.
- One purpose per commit. Each commit should build and pass tests where practical.
- Commit messages use Conventional Commits in the imperative mood, e.g. `fix: handle empty config file`.
- Allowed types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `style`, `build`, `ci`, `chore`, `revert`. These are enforced on PR titles by `.github/workflows/pr-title.yml`; update both together.
- Don't push, force-push or rewrite history unless the developer asks. When asked to update a pushed branch, use `git rebase origin/main` and then `git push --force-with-lease`, and only on your own branch.

## Pull requests

- Open a PR only when asked. Target `main`.
- PRs are squash-merged, so **the PR title becomes the commit on `main`**. It must be a Conventional Commit (`feat: …`, `fix(api): …`). CI checks this.
- Fill in `.github/pull_request_template.md`: what changed, why, and how it was verified.
- One concern per PR, ideally under about 400 changed lines. Propose splitting larger work.
- Link the issue (`Closes #123`) when there is one.

## Security

- Never read, print or commit `.env` files, keys or credentials. Document new variables in `.env.example`.
- Never put secrets in code, logs, tool calls, commit messages or PR descriptions.
- If you find a committed secret, stop and tell the developer. Don't try to rewrite history yourself.