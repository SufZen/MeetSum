# MeetSum: guide for coding agents

These rules apply to any coding agent (Claude Code, Codex, Cursor and others) working in this repository. Setup and features: `README.md` and `SETUP.md`. Current state of the parity plan: `docs/parity/STATUS.md`.

## Before you start
- Read `docs/parity/STATUS.md` and the latest commits, so you build on the current state.
- Work on a branch and open a draft pull request. Don't push to `main`.

## Checks before a pull request is ready
- `npm run lint`, `npm run typecheck` and `npm test` pass.
- UI changes: `npm run ds:check` and `npm run bundle:check` pass; `npm run test:e2e` where the change touches a flow.
- Database changes: `npm run db:schema:check` passes and a migration is included.

## Rules
- A merge to `main` runs CI and then deploys to production (`.github/workflows/deploy.yml`). Treat every merge as a release.
- Never commit keys, tokens, recordings, transcripts or other meeting data. Secrets live in the environment, not in files.
- Keep each change to what was asked. Don't reformat or refactor unrelated code.
- Review bar: a finding blocks only when you can say who does what and what goes wrong for a real user in normal use. Security, lost data, privacy leaks and money always block. Over-building is a finding too: say how it could be simpler.

## Keeping state
- When you finish a milestone or a notable change, update `docs/parity/STATUS.md` in the same pull request.
- End each commit message with a line naming the agent: `Agent: <tool> / <model>`.
