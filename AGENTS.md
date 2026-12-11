# AGENTS.md

Instructions for AI coding agents (any vendor) working in this repository.
`CLAUDE.md` is a symlink to this file; edit `AGENTS.md` only.

## What this repo is

`wow-theme`: a World of Warcraft–inspired theme. It is the owner's own project, not a fork of any upstream.
The repository is public and licensed under GPL-3.0 (`LICENSE`).

Current state: only `README.md` and `LICENSE` exist. There is no source code,
build system, package manifest, test suite or CI yet. The target platform for
the theme is not recorded in the repo yet; ask the owner instead of guessing.

## Build / test / verify

None yet. Do not invent or document commands that don't exist. When you add a toolchain, add its real build and test commands here
in the same change.

## Gotchas

- **No Blizzard assets.** World of Warcraft art, logos, icons, fonts, music
  and other game files are Blizzard Entertainment's copyrighted and trademarked
  property. Do not commit them, and do not trace or recreate them closely: they
  are incompatible with this repo's GPL-3.0 license and with a public repo.
  Use original artwork, or assets whose licence permits redistribution, and
  record the source and licence of every third-party asset you add.
- Code you add must be GPL-3.0-compatible.

## Git / GitHub flow

- Default branch: `main`.
- Work on a topic branch and open a pull request against `main`. Don't push
  directly to `main` unless the owner says so.
- Don't create tags or releases; the owner does that.
- Keep commits focused, with clear imperative-mood messages.

## Security and privacy (public repo)

- Never commit secrets, tokens, passwords, API keys, `.env` files or
  credentials.
- Don't put personal data, internal hostnames, IP addresses or private
  infrastructure details in any file, commit message or PR text.

## Offloading work to a local-model CLI agent (maintainer's workstation only)

On the maintainer's main workstation, `opencode` is set up with two
self-hosted models (a Qwen4 model on a home server and a smaller local Qwen
model), so a session there can hand small jobs to a separate CLI agent instead
of spending its own context and vendor usage on them. Both models are
self-hosted, so work given to them stays on the maintainer's own
infrastructure. This applies on that workstation only; anywhere else, check
what is installed first.

- **What to offload:** light admin work, simple coding tasks, online lookups
  and other small, self-contained jobs. Give the agent one clear task and the
  paths it needs. You stay responsible for the result: read it and check it
  before you rely on it. Commits and pushes stay with you.
- **How to start one:** `o4 "<task>"` runs one job on the server model,
  `o9 "<task>"` runs one job on the local model, and `oc` is the same wrapper
  for anything else. Always go through these wrappers: they supply the
  credentials. The agent works in the directory it is started in. Put
  `OPENCODE_ENABLE_EXA=1` in front of the command when the task needs web
  search; the search queries are the one part that goes to an external
  service, so keep private data out of a task that has it turned on.
- **Exit watcher, required.** Whoever starts a CLI agent (opencode or any
  other) must hold a watcher that notifies that same session, inside its own
  terminal interface, when the agent exits. Use your harness's own mechanism:
  in Claude Code, start the agent with Bash `run_in_background` (the session
  is notified when it exits) or watch it with Monitor; in other CLIs, their
  equivalent tracked background task. If yours has none, run the agent in the
  foreground within the tool's time limit, so that the call returning is the
  notice. A log file, a marker file, mail or any other place nobody is
  watching is not a watcher, and neither is a detached process (`nohup`, `&`,
  `setsid`, a detached tmux) that reports nothing back to your session. The
  agent's output may go to a file; the exit notice may not. If the agent has
  exited and no notification appeared in your session, the wrong watcher is
  configured: fix it before you start another agent. Start agents
  non-interactively (`o4`, `o9`, `oc run`), not in the interactive `oc`
  screen.
