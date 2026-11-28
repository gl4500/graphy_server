# AGENTS.md: graphy_server

Shared instructions for any coding agent working in this repository (Claude Code, Codex or others).
`CLAUDE.md` imports this file. The operator's user-level rules also apply. If they conflict with this
file, stop and ask the operator.

## Project
A fork of an IBM Skills Network security lab: an Express/GraphQL server (`graphserver.js`) over `UScities.json`.

## Scope
- Work only inside this repository.
- Course or lab material: keep changes within the exercise; don't restructure the template.
- The code is intentionally incomplete lab material, and may not run as shipped. Don't "fix" the exercise unless the task asks.

## Toolchain (baseline 2026-11-28; recheck before relying on it)
| Item | Declared | Notes |
|---|---|---|
| Runtime | Node (Dockerfile `node:23.6.1-bookworm-slim`, port 4000) |  |
| Dependencies | `package.json` (dependencies only) | No lock file, no scripts |
| Tests | none |  |
| Lint / SAST | none |  |
| Hooks | none |  |
| CI | none |  |
Use the declared tools, not whatever is first on PATH. Anything not listed is unverified.

## Workflow
- Branch from `main`. Stage explicit paths; never `git add -A` or `-a`.
- Tests first for behavior changes where tests exist: watch the new test fail, then make it pass.
- Commit and push only within existing task authorization; report any unpublished changes. Open a PR. The agent that did not author it reviews the exact head SHA. Merge only under applicable explicit operator authorization, after exact-head peer review and required checks; otherwise hand the PR to the operator.
- Never skip hooks without operator authorization.

## Safety
- Check port 4000 is free before starting the server, and stop only your own process.
- Never commit `.env` files or credentials. Tool installs, settings or hook changes need the operator. Delete only by exact path.
- This repository is public. Put no local paths, machine names, credentials or private project details in tracked files.
- Exact paths and process identities are safeguards, not permission to delete data or stop processes. Act only within existing task authorization and preserve other agents' work.

## References
`README.md`.
