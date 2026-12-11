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
