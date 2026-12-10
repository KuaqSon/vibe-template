# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@docs/base/rules.md

## State of the repo

This is a workspace template (`vibe-template`), not an application. There is no build system, package manifest, linter, or test suite yet — so there are no build/lint/test commands. When a domain is added under `apps/`, update this file with its real commands.

## Layout

- `apps/` — the actual project source code, split into one subdirectory per domain (e.g. `apps/frontend/`, `apps/backend/`, `apps/worker/`). Run each domain's commands from inside its own directory.
- `docs/base/` — stable reference docs. `rules.md` is the AI-agent rulebook (imported above).
- `docs/decisions/` — architecture decision records (why A over B). Committed; add one when a significant technical choice is made.
- `docs/running/` — in-progress working docs: plans, specs, per-task notes, and progress tracking while an agent runs. Write your plans and progress here.
- `docs/.private/` — private notes (accounts, personal notes, API keys). Agents may read it for reference.
- `tools/` — helper scripts and tooling.
- `assets/` — design sources only (mockups, original design files). Assets the app actually ships or serves (icons, images, fonts) belong inside their domain in `apps/`, never here.
- `var/` — scratch data and generated output (Unix `/var` style).

## Hard rules

- **NEVER mention `docs/running/` or `docs/.private/` anywhere in code or implementation.** This means no paths, no imports, no comments, no config entries, no test fixtures, no commit messages, and no content copied from them. Code in `apps/` must work and read correctly as if these folders did not exist. Never copy a secret from `docs/.private/` into code or config; use env vars instead.
- **Never commit files in `docs/running/`, `docs/.private/`, or `var/`.** `.gitignore` enforces this (only their `.keep` files are tracked); don't force-add (`git add -f`) anything there.
