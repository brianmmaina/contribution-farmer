# AGENTS.md

Instructions for AI coding agents (and humans) working on this repo. Read [SPEC.md](SPEC.md) first. It defines what the tool must and must not do.

## Project in one line

A Node CLI (`cfarm`) that guides a beginner from finding an open-source project to opening a high-quality first pull request, using the user's own `gh` login.

## Setup and commands

```bash
npm install
npm test                    # node --test test/*.test.js — must pass before every commit
node bin/cli.js --help      # smoke test
node bin/cli.js find        # manual run (needs gh logged in)
```

There is no build step. Node ≥ 18.17, ES modules only.

## Layout

- `bin/cli.js` is the entry point. `src/index.js` handles args, preflight and dispatch.
- `src/commands/` holds one file per command (`start`, `find`, `check`, `pr`, `status`). These do the I/O and prompts.
- `src/lib/` holds **pure** analysis functions: no network, no prompts, no child processes. Pass data in, get data out.
- `src/github.js` contains the only code that talks to GitHub, always through the `gh` CLI.
- `test/lib.test.js` has the unit tests for `src/lib`.

## Rules

1. **All GitHub access goes through `gh`** (`gh api`, `gh api graphql`, `gh repo`, `gh pr`). Never read, store or ask for a token, and never call the GitHub REST API with `fetch`.
2. **Confirm every side effect.** Forks, comments, pushes, PRs and project setup commands must be shown to the user and confirmed with a prompt first. Never add bulk or automatic actions on GitHub.
3. **Keep `src/lib` pure** and add a unit test for any new logic there. Tests must not hit the network.
4. **Dependencies:** keep them minimal and pin exact versions (currently `@clack/prompts` and `picocolors`). Ask before adding one.
5. **User-facing text:** short, plain and friendly, written for a beginner. When a command fails, say what to do next.
6. **Rate limits:** convert GitHub rate-limit errors into `RateLimitError`. Don't add retry loops that hammer the API.
7. **State** lives only in `.git/contribution-farmer.json` inside the user's clone. Never write files into the user's working tree.
8. **Hints to the user** about re-running the tool use the `CLI` constant from `src/ui.js`, not a hardcoded command name.

## Commits

- Small, focused commits, one feature or section each, with an imperative subject (e.g. "Add pre-PR checklist").
- No AI attribution or `Co-Authored-By` trailers.
- Run `npm test` before committing. CI runs on Ubuntu and macOS with Node 18, 20 and 22.

## Verifying a change

Unit tests cover the analysis. For anything touching a command, run it against a real public repo (e.g. `node bin/cli.js pallets/click`) and stop before any fork, comment or PR step unless the user has said it's fine to create one.
