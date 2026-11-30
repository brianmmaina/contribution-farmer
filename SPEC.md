# contribution-farmer — Specification

## 1. Problem

People who want to make their first open-source contribution usually get stuck before writing any code, or they open a PR that gets ignored or closed. The common causes are:

- They can't tell which projects actually review outside contributions.
- They pick an issue that someone else is already working on.
- They skip the project's own setup steps and conventions (`CONTRIBUTING.md`, commit style, DCO, changesets, PR templates).
- They open a PR with no tests, debug leftovers or unrelated changes.

## 2. Goal

A command-line tool that anyone can install with one command. It takes a beginner from "I want to contribute" to a **high-quality pull request** on a real project:

1. Find a welcoming project and a free issue.
2. Set the project up locally the way its maintainers expect.
3. Guide the work, and check it the way a reviewer would.
4. Open a well-described PR that the contributor reviews before submitting.

### Non-goals

- Writing the code fix for the user. The contribution has to be the user's own work.
- Opening PRs, comments or forks in bulk, or doing anything automatically on GitHub without confirmation.
- Hosting a server, storing tokens or keeping a curated list of repositories.

## 3. Users

- **Primary:** students and new developers making their first few contributions.
- **Secondary:** experienced developers who want a quick setup and a pre-PR checklist for an unfamiliar repo.

## 4. Install and requirements

| Requirement | Why |
| --- | --- |
| Node.js ≥ 18.17 | Runtime. Pure ESM, no build step |
| git | Clone, branch and diff |
| GitHub CLI (`gh`), logged in | All GitHub access, using the **user's own** account |

Install: `npm install -g github:brianmmaina/contribution-farmer`, which provides the `contribution-farmer` command and the alias `cfarm`. To run without installing: `npx github:brianmmaina/contribution-farmer`.

On startup the tool checks for `git` and `gh`. If either is missing, it shows the install command for the user's OS. If the user isn't logged in, it offers to run `gh auth login`. It also prints which GitHub account it will act as.

## 5. Commands

| Command | Behavior |
| --- | --- |
| `cfarm [ref]` / `cfarm start [ref]` | Full guided flow (§6). `ref` can be `owner/repo`, `owner/repo#N`, a repo URL or an issue URL. With no `ref`, it offers to search. |
| `cfarm find` | Search for a project (§6.1), then continue into `start`. |
| `cfarm status` | Inside a clone: shows the repo, issue, branch, commits ahead, last check and the next step. |
| `cfarm check` | Pre-PR checklist (§6.6), plus the project's tests and linters. Exits with code 1 if any check fails. |
| `cfarm pr` | Pushes the branch and opens a pre-filled PR (§6.7). |

Flags: `--lang`, `--topic`, `--size small|medium|large|any`, `--issues`, `--dir`, `--no-run`, `-h`, `-v`.

## 6. Functional requirements

### 6.1 Find a project
- **Project mode (default):** GitHub repository search across all public repos, with these filters:
  - `good-first-issues:>=3`
  - a star range for the chosen size
  - `pushed:` within the last 30 days
  - not archived, not a fork
  - optional language and topic

  Results load 30 at a time with a "Load more" option, up to GitHub's 1,000-result cap.
- **Issue mode:** searches open, unassigned `good first issue` / `help wanted` issues and groups them by repo.
- Each candidate repo is scored 0–10 for newcomer-friendliness (§7). Repos scoring under 4 are hidden.

### 6.2 Pick an issue
- Detect the repo's beginner labels. List issues that are open, not assigned and have no open linked PR.
- Warn about:
  - a recent "can I work on this?" comment from a non-maintainer (within 45 days)
  - a very short description
  - an issue older than one year
  - a long discussion
  - templated busy-work issues
- Show the issue body and the latest comments before the user confirms.

### 6.3 Fork and clone
- If the user can't push to the repo, fork it with `gh`.
- Partial clone (`--filter=blob:none`) and add an `upstream` remote.
- Reuse an existing checkout if there is one.

### 6.4 Learn the project's rules
- Find `CONTRIBUTING.md` in the repo root, `.github/`, `docs/` or `doc/`. Extract its key rules and its shell commands.
- Detect:
  - commit style (from commitlint config, or the last 60 non-merge commits)
  - DCO sign-off, CLA, Changesets and changelog requirements
  - "open an issue first" rules
  - test expectations
  - PR templates
- Detect the toolchain: Node (npm/pnpm/yarn/bun), Python (uv/poetry/pdm/pip), Rust, Go, Ruby, Gradle/Maven, PHP, Makefile, pre-commit and git submodules. Check runtime versions against `.nvmrc`, `engines`, `.python-version` and `go.mod`.

### 6.5 Set up and branch
- Show the merged setup, test and lint commands with sensible ones pre-selected. **Each command is confirmed before it runs.** On failure the user can retry, skip or stop.
- Optionally run the tests as a baseline.
- Create a branch from `upstream/<default>`, named `<type>/<issue>-<slug>`.
- List the files most relevant to the issue, using identifiers from the issue and `git grep`.
- Optionally post a claim comment. It must include the user's planned approach, and it posts only after confirmation.

### 6.6 Check
Compare the branch with `upstream/<default>`. Each item is pass, warn or fail:
- not on the default branch, no uncommitted work, not behind upstream
- commit messages: house style, not vague, subject ≤ 72 characters, DCO sign-off when required
- diff size; whitespace-only edits
- lockfile changes without a manifest change
- source changes without test changes
- debug leftovers (`console.log`, `debugger`, `breakpoint()` / `pdb.set_trace()`, `dbg!`, `binding.pry`); new TODO/FIXME
- a changeset, when the repo uses Changesets

Then run the selected test and lint commands, compare against the baseline, and save the result.

### 6.7 Open the PR
- Suggest a title from the commits or the issue.
- Fill in the repo's PR template. If there isn't one, generate a body. Always include `Closes #N`, and list the commands that passed as testing evidence. Leave checkboxes for the user to tick.
- Let the user edit the body in `$EDITOR`, then confirm the push.
- Default: open the PR pre-filled in the browser. The alternatives are a draft PR or a ready PR.

## 7. Newcomer-friendliness score (0–10)

| Signal | Points |
| --- | --- |
| Pushed within 30 days (fewer points if within 90) | up to 2 |
| Merged PRs from outside contributors among the last 30 | up to 3 |
| PRs merged in the last 30 days | up to 2 |
| Contributing guide | 1 |
| Code of conduct | 1 |
| License | 1 |

Grades: **great** ≥ 7, **ok** ≥ 4, **risky** < 4. In issue mode, repos where more than half the beginner issues share one title template ("issue mills") lose 5 points.

## 8. State

Progress is stored in `.git/contribution-farmer.json` inside the clone. It holds the repo, fork, issue, branch, chosen commands, baseline and last check. Because it lives in `.git/`, it can never be committed. The PR body draft is saved as `.git/contribution-farmer-pr.md`.

## 9. Safety and account protection

- All GitHub access goes through `gh`, using the user's own login. The tool never reads or stores a token.
- Every action other people can see (fork, comment, push, PR) happens once, for the repo and issue the user chose, after explicit confirmation.
- Searches stay well within GitHub's rate limits. If GitHub asks the tool to slow down, it shows a clear "wait a minute" message instead of retrying aggressively.
- It never runs a project command the user hasn't seen and approved.

## 10. Architecture

```
bin/cli.js            entry point
src/index.js          argument parsing, preflight/login, dispatch
src/exec.js           process helpers (capture, live, interactive)
src/github.js         gh api / GraphQL wrappers, rate-limit errors
src/state.js          .git/contribution-farmer.json
src/ui.js             prompts (@clack/prompts), formatting
src/commands/*.js     start, find, check, pr, status  (I/O + prompts)
src/lib/*.js          pure analysis: health, issues, search, contributing,
                      toolchain, conventions, hints, checks, prbody
```

Rule: `src/lib` modules are pure functions over plain data, with no network, prompts or process calls, so they can be unit-tested offline.

## 11. Testing and acceptance

- `npm test` runs `node --test` unit tests for every `src/lib` module.
- CI runs the tests on Ubuntu and macOS with Node 18, 20 and 22, and smoke-tests `--help`.
- Manual acceptance, on real repositories:
  1. `cfarm find --lang Python --size small` lists scored repos and "Load more" adds a page.
  2. `cfarm owner/repo` reaches the branch step with the correct setup commands for that ecosystem.
  3. `cfarm check` on a branch with a `console.log` and no tests reports those as warn or fail.
  4. `cfarm pr` produces a body that links the issue and follows the repo's template.
