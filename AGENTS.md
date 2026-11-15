# AGENTS.md — working rules for this repository

Applies to any agent (or human) working in `cpp-oop-workshop/`.

## Git and GitHub

- Everything is local by default: edits, builds, tests, local commits.
- **Never** run `git push`, create or update a pull request, or create a branch
  on `origin` unless the user explicitly asks for it in that same request.
- **Never** commit without confirmation: show the diff first, commit after the OK.
- Feature work goes on a local branch; merge into `main` only after approval.
- Do not rewrite published history (`rebase`, `amend`, force-push) on `main`.

## Build and checks

- `make CXX=clang++ check` builds and runs every stage; `make CXX=clang++ run-NN`
  runs one.
- Never add `-DNDEBUG`: the tests are `assert`s and must stay live.
- Stages 01–09 build with C++20, stages 10–11 with C++23 (`CXX23_STAGES` in the
  `Makefile`).
- Keep the build warning-free under `-Wall -Wextra -Wpedantic`.

## Layout

- `stageNN.cpp` — self-contained examples, one per phase; every file has `main()`.
- `Makefile` — per-stage targets plus `check` and `clean`.
- `README.md` — setup, running, phases table.
- `docs/cpp-oop-workshop.md` — the walkthrough; the only copy, edit it there.

## Style

- Code, identifiers and code comments in English; all documentation in English.
- Minimal diffs; no third-party libraries.

## Spec workflow (OpenSpec)

- Every non-trivial change starts as an OpenSpec change folder:
  `openspec/changes/<change-id>/` with `proposal.md`, `specs/` deltas,
  `design.md`, and `tasks.md`.
- Loop: propose -> the user reviews the artifacts -> apply -> the user reviews
  the diff -> commit -> archive. Never run apply before the proposal is approved.
- `openspec/specs/` is the current truth; archived changes stay under
  `openspec/changes/archive/`.
- Skills live in `.agents/skills/openspec-*`; run `openspec update` after
  upgrading the CLI.

## Review

- Keep changes focused and small; the PR/MR description states what changed, how
  to verify, a checklist, and the risk.
- Review happens locally first; approval is the gate for committing or merging.
