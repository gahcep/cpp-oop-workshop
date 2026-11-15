# Tasks

## 1. Translate the user-facing documents

- [x] 1.1 Translate `README.md` to English; verify no Cyrillic remains and that every fenced command block is byte-identical to `HEAD`.
- [x] 1.2 Translate the prose of `docs/cpp-oop-workshop.md` to English; verify all fenced code blocks are byte-identical to `HEAD` and the section order and `<!-- source: ... -->` markers are unchanged.
- [x] 1.3 Confirm the translated headings use "stage" and match the terminology of `docs/stages/` and `openspec/specs/`; grep for leftover "phase"/"lesson" in prose.

## 2. Update the language policy

- [x] 2.1 Update the language line in `AGENTS.md` and the context line in `openspec/config.yaml` so documentation is English, and verify both files mention English only.

## 3. Verification

- [x] 3.1 Run a repo-wide Cyrillic scan (`grep -rl "[А-Яа-яЁё]"` excluding `.git` and `build/`) and confirm it returns no files.
- [x] 3.2 Run the code-block comparison script over both documents against `HEAD` and confirm zero differences.
- [x] 3.3 Run `openspec validate translate-docs-to-english --strict`, and confirm `git status --short` lists only `README.md`, `docs/cpp-oop-workshop.md`, `AGENTS.md`, `openspec/config.yaml` and the change directory.

## Workflow follow-up

- Present the diff for review; commit only after approval, per `AGENTS.md`.
- Archive the change once the documentation is English and the checks are clean.
