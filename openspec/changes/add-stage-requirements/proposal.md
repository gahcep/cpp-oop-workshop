# Proposal

## Why

The ten workshop stages exist only as prose in `docs/cpp-oop-workshop.md` plus the
`stageNN.cpp` files. Nothing states, in a reviewable form, which C++ entities a
stage must contain or how it must behave, so a change to the kit can only be
judged by re-reading the walkthrough, and an agent cannot verify a stage against
explicit acceptance criteria.

## What Changes

- Add ten capabilities under `openspec/specs/`, one per workshop phase 01–10.
- Each capability records the reference implementation's contract: the required
  types, members and signatures, the compile-time properties asserted by the
  stage, the observable behaviour, and the expected console output.
- Each capability also requires an English companion study document at
  `docs/stages/stageNN.md` with four sections: Goal, Relevant C++ concepts,
  Questions to address, and References. Every requirement must be covered by at
  least one question, and references must cite the standard, cppreference, and a
  WG21 paper or clause.
- Questionnaire entries are version-safe: each question carries a stable
  `S<NN>-Q<NN>` identifier that is never renumbered, a difficulty from the
  `easy | medium | hard` enumeration, and an expected answer inside a collapsible
  `<details>` block.
- Stages stay self-contained: no requirement may depend on entities introduced by
  a later stage, and phase 07–08 polymorphic experiments remain separate from the
  value-type model of phase 06.
- No source or build file changes in this change; the only non-`openspec/` files
  are the ten new study documents.

## Capabilities

### New Capabilities

Every capability below also governs the companion study document for its stage.

- `stage-01-layout`: `BufferRecord` aggregate, `ByteBuffer` with private state, the 4096 invariant, `identifier()` / `byte_count()` accessors, and the asserted layout traits.
- `stage-02-constructors`: delegating default constructor, `explicit` size constructor that rejects oversized input by throwing, and the member construction/destruction order traced by `Trace`.
- `stage-03-ownership`: RAII ownership of a `std::byte[]` allocation, `nullptr` for zero size, and intentionally deleted copy operations.
- `stage-04-deep-copy`: independent deep copies, copy-and-swap assignment, and the strong guarantee against an injected `std::bad_alloc`.
- `stage-05-move-semantics`: `noexcept` move construction and assignment that preserve the allocation and leave the source empty.
- `stage-06-value-view`: Rule of Zero on `std::vector<std::byte>`, checked `at()`, equality, and lvalue-only span access that rejects temporaries.
- `stage-07-interface`: the `IBuffer` abstract interface, `MemoryBuffer` and `BorrowedBuffer` implementations, and the owning-snapshot `clone()` contract.
- `stage-08-rtti-diamond`: virtual diamond inheritance from `BufferIdentity`, cross-casting, full-object addresses and RTTI as an ABI observation exercise.
- `stage-09-storage-policy`: the `ContiguousStorage` concept and `BasicBuffer<T, Storage>` with a constrained forwarding constructor and compile-time-capable accessors.
- `stage-10-cpp23-factory`: the `std::expected` frame parser with `ParseError`, lvalue-only views, and the `if consteval` byte reader.

### Modified Capabilities

None: `openspec/specs/` is empty, so every capability above is new.

## Impact

- `openspec/specs/` gains ten capability specs; the delta lives in
  `openspec/changes/add-stage-requirements/specs/`.
- `docs/stages/` gains ten companion study documents; the existing walkthrough
  stays as the narrative source and is not rewritten.
- No code, `Makefile` or README changes, so `make CXX=clang++ check` and its
  output are unaffected.
- Later work on a stage starts from its spec, which makes the boundary of that
  stage reviewable before code is touched.
