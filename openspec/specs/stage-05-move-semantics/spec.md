# stage-05-move-semantics Specification

## Purpose
Documents the fifth workshop stage: moving ownership without allocating, completing the Rule of Five with `noexcept` operations.

## Requirements

### Requirement: Move construction transfers the allocation
The move constructor SHALL take the size and the data pointer through `std::exchange`, SHALL be `noexcept`, and SHALL leave the source with size 0 and a null pointer.

#### Scenario: The new owner keeps the original address
- **WHEN** an eight-byte buffer is moved into a new object
- **THEN** the new object reports the original data address and size 8, while the source reports size 0 and a null pointer

### Requirement: Move assignment is noexcept and self-safe
Move assignment SHALL be `noexcept`, SHALL move the source into a temporary and swap it into the target, and SHALL leave the source empty; assigning an object to itself SHALL be a no-op.

#### Scenario: Assigning a moved-from object back
- **WHEN** an eight-byte buffer is moved into another object and the empty source is then assigned from the new owner
- **THEN** the source regains the allocation and the other object becomes empty

### Requirement: Move operations are asserted nothrow
The stage SHALL `static_assert` `std::is_nothrow_move_constructible_v<ByteBuffer>` and `std::is_nothrow_move_assignable_v<ByteBuffer>`.

#### Scenario: A throwing move fails the build
- **WHEN** the move constructor or move assignment loses its `noexcept`
- **THEN** the corresponding `static_assert` stops the build

### Requirement: Vector reallocation preserves contents
The stage SHALL store moved buffers in a `std::vector<ByteBuffer>` and, after growing its capacity, still report the original element contents.

#### Scenario: Growing the vector keeps the bytes
- **WHEN** a moved eight-byte buffer is pushed into a vector and the vector reserves one more element
- **THEN** the first element still reports size 8 and its original contents

### Requirement: The stage reports the move outcome
The stage SHALL print `moves preserve the allocation; moved-from buffer is empty`.

#### Scenario: Expected console output
- **WHEN** the stage runs to completion
- **THEN** the line above is printed exactly once

### Requirement: The stage ships a companion study document
The stage SHALL provide `docs/stages/stage05.md`, written in English, whose first section states the goal of the stage and which part of the `ByteBuffer` model it introduces.

#### Scenario: Companion file exists with a goal
- **WHEN** the repository is checked out
- **THEN** `docs/stages/stage05.md` exists and opens with a Goal section describing what the stage builds

### Requirement: The companion document follows the four-section structure
The document SHALL contain, in order, the sections Goal, Relevant C++ concepts, Questions to address, and References.

#### Scenario: Structure is present
- **WHEN** the document is read
- **THEN** all four headings are present in the stated order

### Requirement: The concepts section explains the stage's concepts
The concepts section SHALL explain at least: move semantics; std::exchange; the Rule of Five; noexcept and container reallocation; moved-from state. Each concept SHALL be tied to the requirement or code path that exercises it.

#### Scenario: Each concept is explained and connected
- **WHEN** the concepts list is compared with the stage file
- **THEN** every listed concept has a short explanation and a pointer to where the stage exercises it

### Requirement: The questionnaire covers every requirement
Every requirement that describes stage behaviour SHALL have at least one question in Questions to address, and every question SHALL name the behaviour requirement it checks; the study-document requirements are verified by the format check instead.

#### Scenario: Traceability covers the behaviour contract
- **WHEN** the questionnaire is compared with the behaviour requirement headings of this spec
- **THEN** each behaviour requirement is covered by at least one question that names it

### Requirement: References cite authoritative sources
The References section SHALL cite the C++20 standard, the cppreference page for each listed concept, and at least one WG21 paper or standard clause that defines the feature.

#### Scenario: Sources are authoritative
- **WHEN** the references are reviewed
- **THEN** the standard version, cppreference, and a paper or clause appear for every listed concept

### Requirement: Questions carry stable identifiers
Every question SHALL have an identifier of the form `S<NN>-Q<NN>`, unique within the document; identifiers SHALL never be renumbered or reused, and a new question SHALL take the next free number.

#### Scenario: Identifiers are unique and well formed
- **WHEN** the questionnaire is parsed
- **THEN** every identifier matches `S\d{2}-Q\d{2}` and no number repeats

#### Scenario: Adding a question does not renumber others
- **WHEN** a question is added to an existing document
- **THEN** existing identifiers are unchanged and the new one follows the last used number

### Requirement: Questions declare difficulty from a fixed enumeration
Every question SHALL declare exactly one difficulty from `easy`, `medium`, and `hard`, written in lowercase, and the questionnaire SHALL open with a legend defining those three levels.

#### Scenario: Difficulty is one of the enumerated values
- **WHEN** the questionnaire is parsed
- **THEN** every question's difficulty is `easy`, `medium`, or `hard`, and the legend names all three

### Requirement: Each question includes a collapsible expected answer
Every question SHALL be followed by one `<details>` block holding the expected answer, which SHALL explain the reasoning and name the concept or requirement it demonstrates.

#### Scenario: Answers are present and collapsed
- **WHEN** the document is rendered
- **THEN** each question has exactly one `<details>` answer, hidden by default, and every answer names its concept
