# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

Launch coins on pump.fun, claim the creator fees they earn, and get funds out of a wallet whose key has leaked. Everything runs in the browser: keys are generated locally, encrypted with your passphrase, and never sent anywhere.

- Source: https://github.com/nirholas/pumpvault
- Primary language: JavaScript

## Repository layout

- `src/lib/`: the importable library (`keys`, `vault`, `jito`, `pump`, `fees`, `atomic`, `tx`, `constants`). Pure logic, no UI. Every export in `package.json` points here.
- `src/ui/`: the browser app (wallet, launch, claim and rescue pages, encrypted key store).
- `cli/pumpvault.mjs`: the command line (`balance`, `coins`, `fees`, `launch`, `claim`, `rescue`).
- `server/index.mjs`: the static file server and its three proxy routes (`/api/rpc`, `/api/pump/*`, `/api/ipfs`).
- `tests/`: vitest suites for keys, vault encryption, transaction and plan builders, Jito submission, fees, the store and the server allowlists. None touch the network.
- `docs/`: security model, library reference, deployment.
- `vendor/`: local replacements for `bigint-buffer` and `elliptic` that `package.json` points at with `file:`. Do not edit casually.
- `plugins/pumpvault/` and `.claude-plugin/`: a Claude Code plugin that documents the CLI.

Money-moving code is built as inert plans first (`planLaunch`, `planCollect`, ...) and only signed and sent by `executePlan`. Keep that split, never log or print secret keys, and never accept secrets as command-line arguments.

Tests live in `tests/`. Add or update a test next to the code you change.

## Setup

```bash
npm install
```

## Commands

| Task | Command |
|---|---|
| dev | `npm run dev` |
| start | `npm start` |
| build | `npm run build` |
| lint | `npm run lint` |
| test | `npm test` |

Run the lint, test and build commands above before you consider a change finished; CI (`.github/workflows/ci.yml`) runs all three on Node 22 and 24. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Conventions

- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/pumpvault/issues
- Questions and ideas: https://github.com/nirholas/pumpvault/discussions
- Security issues: report privately at https://github.com/nirholas/pumpvault/security/advisories/new, never in a public issue.
