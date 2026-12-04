# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, …) working in this repository.

## Project

mano is a single bash script (`mano`) that projects download into their root, like Laravel's `artisan`. It wraps `docker compose` and passes other commands through to the app container.

- Keep it generic. Nothing project-specific belongs in the script; projects configure it with `.mano/config` and `.mano/commands/`.
- Keep it compatible with bash 3.2, the macOS default: no associative arrays, no `mapfile`, no `${var,,}`, and no empty arrays under `set -u`.
- It must pass ShellCheck, which CI runs on every push. Locally: `docker run --rm -v "$PWD:/mnt:ro" -w /mnt koalaman/shellcheck:stable mano`
- Projects download mano from `main`, so merging into `main` is a release. Bump `MANO_VERSION` in the script before that merge.
- Update README.md whenever commands or behavior change.

## Language

Everything in the repo is written in English: code, comments, README, help texts and commit messages.

## Git

### Branches

- `dev`: development. All work happens here.
- `main`: released version. Only updated by merging `dev`.

### Commit messages

- Start with a lowercase past-tense verb that says what happened: `added`, `removed`, `refactored`, `fixed`, `updated`, `renamed`, `moved`, …
- English, one short summary line. An optional body follows after a blank line.
- Examples:
  - `added mano script, readme, license and shellcheck workflow`
  - `fixed tty detection when stdout is redirected`
  - `refactored config parsing`

### Authorship

- The only author is manueo, the configured git user.
- No `Co-Authored-By` trailers, no "Generated with …" lines, no other attribution.
