# Tasks

## 1. Verify the specs against the reference code

- [x] 1.1 Build and run every stage with `make CXX=clang++ check`, then confirm each stage's final printed line matches the output requirement in its capability spec.
- [x] 1.2 For each stage file, list the declared types, members and `static_assert`s and compare them with the entity requirements in the matching spec; fix the spec, not the code, where they disagree.
- [x] 1.3 Check the platform claims (`sizeof(ByteBuffer) == 16`, `alignof == 8`, `count_` offset 8) by running `stage01` and record the observed values.

## 2. Author the ten companion study documents

- [x] 2.1 Write `docs/stages/stage01.md`; verify the four sections, `S01-Q01`-style IDs, an `easy | medium | hard` legend, one `<details>` answer per question, and that the questionnaire names every requirement of `stage-01-layout`.
- [x] 2.2 Write `docs/stages/stage02.md`; verify the same format and that the questionnaire names every requirement of `stage-02-constructors`.
- [x] 2.3 Write `docs/stages/stage03.md`; verify the same format and that the questionnaire names every requirement of `stage-03-ownership`.
- [x] 2.4 Write `docs/stages/stage04.md`; verify the same format and that the questionnaire names every requirement of `stage-04-deep-copy`.
- [x] 2.5 Write `docs/stages/stage05.md`; verify the same format and that the questionnaire names every requirement of `stage-05-move-semantics`.
- [x] 2.6 Write `docs/stages/stage06.md`; verify the same format and that the questionnaire names every requirement of `stage-06-value-view`.
- [x] 2.7 Write `docs/stages/stage07.md`; verify the same format and that the questionnaire names every requirement of `stage-07-interface`.
- [x] 2.8 Write `docs/stages/stage08.md`; verify the same format and that the questionnaire names every requirement of `stage-08-rtti-diamond`.
- [x] 2.9 Write `docs/stages/stage09.md`; verify the same format and that the questionnaire names every requirement of `stage-09-storage-policy`.
- [x] 2.10 Write `docs/stages/stage10.md`; verify the same format and that the questionnaire names every requirement of `stage-10-cpp23-factory`, including the C++23 fallback path.

## 3. Verify traceability, question format and validation

- [x] 3.1 For each spec, extract the requirement headings and confirm every one appears in the matching document's questionnaire; fix the document where a requirement is uncovered.
- [x] 3.2 Script the format check: every question ID matches `S\d{2}-Q\d{2}`, IDs are unique per document, each difficulty is `easy`, `medium` or `hard`, and each question has exactly one `<details>` answer.
- [x] 3.3 Spot-check references in three documents: the standard version must be C++20 for stages 01–09 and C++23 for stage 10, and each listed concept needs cppreference plus a paper or clause.
- [x] 3.4 Run `openspec validate add-stage-requirements --strict` and resolve every warning, including description-length and scenario-shape findings.

## 4. Integration checks

- [x] 4.1 Confirm `docs/stages/` contains exactly `stage01.md` … `stage10.md` and no other file.
- [x] 4.2 Confirm `git status --short` shows changes only under `openspec/` and `docs/stages/`, with no `stageNN.cpp`, `Makefile` or README edits.
- [x] 4.3 Confirm `AGENTS.md` still points at the propose → review → apply → review → commit → archive loop and `openspec/config.yaml` still carries the project context.

## Workflow follow-up

- Present the delta and the documents for review; commit only after approval, per `AGENTS.md`.
- Archive the change once the specs are merged into `openspec/specs/` and `openspec validate --strict` is clean.
- Decide separately whether `stage11` gets a capability and a study document later.
