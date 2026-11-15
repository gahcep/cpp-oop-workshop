# Design

## Context

See `proposal.md - Why` for motivation. The kit has eleven self-contained stage
files, a `Makefile`, and a walkthrough, but no spec tree; this change starts one.
Constraints that shape the approach: every stage must stand alone, the repo's
prose is Russian while code and comments are English, and `AGENTS.md` gates
commits behind review, so specs must be reviewable as small, focused deltas.

## Goals / Non-Goals

**Goals:**
- One capability per stage 01–10, each independently evolvable as a delta.
- Enough contract detail that a reviewer can check a stage file against its
  capability without re-reading the walkthrough.
- Content that passes `openspec validate --strict` and stays under the
  description-length and scenario-format limits.
- A study document per stage whose questionnaire traces back to that stage's
  requirements, so the educational part is reviewable like the code.
- Plans only: no source or build edits in this change.

**Non-Goals:**
- Requirements for `stage11`; the closing assignment is deliberately deferred.
- Reproducing the walkthrough's teaching narrative or discussion questions.
- Pinning compiler-specific ABI details beyond what a 64-bit target observes.
- Grading students or defining assessment criteria; the questionnaire is a
  study aid, not an exam.
- Russian translations of the study documents, and a README index over them.

## Decisions

**One capability per stage, named `stage-NN-<topic>`.**
Alternatives: a single `workshop-stages` capability (fewer files, but every edit
touches one large file and deltas blur across stages) and a nested
`stages/NN-...` layout (equivalent granularity, extra domain level the project
does not otherwise use). Per-stage capabilities keep a stage's contract in one
place and let a future change modify exactly one of them.

**Requirements name C++ entities as well as behavior.**
The generic spec guidance discourages internal class and function names. Here the
named entity *is* the deliverable — the workshop teaches `BufferRecord`,
`IBuffer`, `ContiguousStorage` and the trait assertions — so the contract states
them explicitly, alongside behavioral scenarios for what the code prints and how
it reacts. Entity names are stable across the phases, so the drift risk is low.

**One behavior per requirement, examples in scenarios.**
Keeps each description short (the strict validator warns above 500 characters)
and makes every scenario a candidate test or manual check.

**Expected console output is part of the contract.**
Each stage prints a final line, and later stages echo earlier behavior; asserting
the exact strings gives deterministic acceptance checks. The trade-off is
brittleness: changing a message is a spec change, not a cosmetic edit.

**Printf-observable layout claims are scoped to the platform.**
`sizeof == 16` and `alignof == 8` hold where `std::size_t` is 8 bytes, so the
requirement names that condition instead of asserting a universal constant.

**C++23 features are specified with their fallback.**
Stage 10 may use an explicit object parameter or ref-qualified overloads,
depending on the compiler; the requirement treats either path as conforming and
pushes the choice to a reported output suffix, matching the code's `#if`.

**Artifacts in English.**
The specs must stay readable to agents and in diffs; user-facing documentation
(README, walkthrough) remains Russian, which `openspec/config.yaml` states as
project context.

**Study documents live under `docs/stages/`, one per stage, in English.**
Alternatives: beside the `.cpp` (mixes prose into the source folder) and a single
combined document (loses the per-stage boundary the capabilities establish). The
`docs/` tree already holds the walkthrough, so the study material sits next to it
and can later be indexed. English was chosen so the same document serves the code
and the specs; the README and walkthrough remain Russian, which is a deliberate
split rather than an oversight.

**Fixed four-section template: Goal, Relevant C++ concepts, Questions to address,
References.**
A predictable skeleton lets a reviewer diff any stage document against any other
and lets the questionnaire be parsed mechanically. Free-form notes were rejected:
they would make coverage of the requirements unverifiable.

**Questions name the requirement they check.**
Each questionnaire item carries the capability requirement it exercises, which is
the cheapest way to prove the "every requirement is covered" scenario and to make
drift visible in review: a renamed requirement leaves an orphaned question.
Coverage applies to the stage's behaviour requirements only; the document rules
(structure, IDs, difficulty, answers) are enforced by the format check, which
keeps the questionnaire free of meta-questions about itself.

**References: standard version, cppreference, and a WG21 paper or clause.**
The stage fixes the language level (C++20 for 01–09, C++23 for 10), so the
standard reference is exact; cppreference gives the practical summary; a paper or
clause provides the normative source. Blog posts are allowed as extras, never as
the only citation.

**The spec lists a floor, not the ceiling, of concepts.**
The concepts section must explain at least the concepts named in the requirement;
an author may add more, but removing one is a spec change.

**Question identifiers are immutable and append-only (`S01-Q01`).**
Sequential numbering per section (1.1, 1.2 …) was rejected because inserting a
question renumbers everything after it, which breaks any external reference and
hides real changes in a diff. With stage-scoped IDs, an edit keeps its ID, a new
question takes the next free number, and a deleted question leaves a gap that is
never reused — that gap is the versioning signal.

**Difficulty uses a three-value enumeration: `easy`, `medium`, `hard`.**
Numeric levels (1/2/3) were considered and rejected: they are compact but need a
legend on every read. The chosen words are self-describing, and the document opens
with a legend so the set stays a closed vocabulary rather than free text.

**Expected answers sit inline in a `<details>` block.**
A separate answers file keeps a cold self-test but adds a second artifact that can
drift. Inline answers keep question and answer in one diff, and `<details>` hides
them in GitHub and VS Code preview so the document still works as a self-test.

## Risks / Trade-offs

- [Spec drift when a stage file changes without updating its capability] →
  Each stage is one capability, so the blast radius is one file; `make check`
  plus `openspec validate` are the two gates before commit, and the review step
  in `AGENTS.md` compares the diff against the delta.
- [Exact output strings make specs brittle] → Accept it: wording changes are
  deliberate spec deltas, and the archive keeps the previous version.
- [Over-specifying implementation details] → Requirements describe observable
  behavior and required entities only; member order, private helpers and
  formatting stay out unless they are asserted by a `static_assert`.
- [A future compiler removes the explicit-object fallback] → Both branches are
  already conforming, so the delta only needs updating when the fallback code is
  deleted.
- [Study documents drift from the specs] → Questions name their requirement, so a
  renamed or removed requirement shows up as an unanswered question; `tasks.md`
  verifies coverage and the review gate compares the document against the delta.
- [References age or are mis-cited] → Prefer standard clauses over papers where
  both exist, and re-check paper numbers when a document is edited.
- [English study docs sit beside Russian README/walkthrough] → Accepted for now;
  a translation pass can follow once the content stabilises.
- [Expected answers are visible in the raw source] → Accepted: `<details>` hides
  them only when rendered, and these are study notes, not an exam.
- [Identifiers rot if a document is regenerated instead of edited] → The
  questionnaire is edited in place; `tasks.md` verifies uniqueness and that new
  questions append rather than renumber.
