# Design

## Context

Translation only; see `proposal.md - Why`. The binding constraint is that the
documents carry executable content: shell commands, C++ listings and file paths.
A translation that silently changes a command or a listing is a regression, so the
approach is to translate prose and prove that code did not move.

## Goals / Non-Goals

**Goals:**
- English prose in both documents with identical structure, links and commands.
- Terminology consistent with `docs/stages/` and `openspec/specs/`.
- A mechanical check that every fenced code block is unchanged.

**Non-Goals:**
- Rewriting or improving the walkthrough's teaching content.
- Translating git history, commit messages, or the archived Russian artifacts.
- Adding new sections or examples.

## Decisions

**"Фаза" becomes "stage", not "phase".**
The file names (`stageNN.cpp`), the study documents (`docs/stages/stageNN.md`) and
the capability names (`stage-01-layout`) all use "stage"; keeping "phase" in the
walkthrough would reintroduce a second vocabulary.

**"Практикум" becomes "workshop".**
`AGENTS.md` already calls the repository a workshop, and the walkthrough's own
subtitle is a step-by-step build of `ByteBuffer`.

**Keep the prose structure exactly.**
Headings, bold lead-ins (`Goal.`, `What to add, step by step:`, `Run:`,
`Expected result.`, `For discussion.`, `Full example:`), and the
`<!-- source: ... -->` markers stay in place so the diff is a translation and
nothing else.

**Code blocks are copied, never retyped from scratch.**
The translation is checked by extracting fenced blocks from `HEAD` and from the
new file and comparing them; a mismatch fails the task.

## Risks / Trade-offs

- [A command or listing drifts while translating] → The code-block comparison
  fails the change; nothing is committed until it passes.
- [Terminology drifts from the specs] → Use "stage" everywhere and keep the
  existing `ByteBuffer` vocabulary; review the diff for stray "phase"/"lesson".
- [Meaning is lost in dense discussion paragraphs] → Those paragraphs are short;
  translate clause by clause and keep the rhetorical question form.
