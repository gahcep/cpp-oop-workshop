# Proposal

## Why

Two user-facing documents — `README.md` and `docs/cpp-oop-workshop.md` — are
written in Russian, while the code, comments, OpenSpec specs, study documents and
`AGENTS.md` are English. The kit now speaks one language to tools and another to
readers, which splits the audience and makes the cross-references between
`docs/stages/` and the walkthrough inconsistent.

## What Changes

- Translate `README.md` to English, keeping every command, path, link and table row
  intact.
- Translate `docs/cpp-oop-workshop.md` to English, keeping every fenced code block
  byte-identical and preserving section order plus the `<!-- source: ... -->`
  markers.
- Update the language policy in `AGENTS.md` and `openspec/config.yaml` so that
  documentation is English.
- No source, build, spec or study-document changes: this is documentation only,
  and `.openspec.yaml` declares `skip_specs: true`.

## Capabilities

None. The change alters no behaviour, so no spec delta exists and the change
opts out with `skip_specs: true`.

## Impact

- `README.md` and `docs/cpp-oop-workshop.md` are rewritten in English.
- The language rule in `AGENTS.md` and the context line in `openspec/config.yaml`
  change.
- No `stageNN.cpp`, `Makefile`, `docs/stages/` or `openspec/specs/` edits, so
  `make CXX=clang++ check` and its output are unaffected.
