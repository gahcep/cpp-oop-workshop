# stage-07-interface Specification

## Purpose
Documents the seventh workshop stage: a runtime-polymorphic interface that separates an owning buffer from a borrowed view, and the owning-snapshot clone contract.

## Requirements

### Requirement: IBuffer is an abstract cloning interface
`IBuffer` SHALL declare a public virtual destructor, the pure virtual `bytes() const noexcept` returning `std::span<const std::byte>`, and the pure virtual `clone() const` returning `std::unique_ptr<IBuffer>`; its copy operations SHALL be deleted and its default constructor protected.

#### Scenario: Deleting through the interface destroys the concrete object
- **WHEN** a `std::unique_ptr<IBuffer>` owning a `MemoryBuffer` goes out of scope
- **THEN** `~MemoryBuffer` runs, which the virtual destructor makes well-defined

### Requirement: Two implementations cover owning and borrowed storage
`MemoryBuffer` SHALL copy an input span into a vector, `BorrowedBuffer` SHALL store the span, and both SHALL be `final` and mark `bytes()` and `clone()` with `override`.

#### Scenario: A borrowed buffer observes its source
- **WHEN** a `BorrowedBuffer` is constructed over an external one-byte array and `bytes()` is called
- **THEN** the returned span refers to that external array, not a copy

### Requirement: clone always returns an owning snapshot
`clone()` SHALL return a buffer that owns a copy of the bytes, whatever the concrete type of the original, so later changes to borrowed external memory do not affect the clone.

#### Scenario: Snapshot keeps the value seen at clone time
- **WHEN** a borrowed buffer over a byte holding 42 is cloned and the external byte is then set to 7
- **THEN** the borrowed buffer reports 7 while the clone still reports 42

### Requirement: The stage reports the dispatch outcome
The stage SHALL print `virtual dispatch: borrowed view and owning snapshot`.

#### Scenario: Expected console output
- **WHEN** the stage runs to completion
- **THEN** the line above is printed exactly once

### Requirement: The stage ships a companion study document
The stage SHALL provide `docs/stages/stage07.md`, written in English, whose first section states the goal of the stage and which part of the `ByteBuffer` model it introduces.

#### Scenario: Companion file exists with a goal
- **WHEN** the repository is checked out
- **THEN** `docs/stages/stage07.md` exists and opens with a Goal section describing what the stage builds

### Requirement: The companion document follows the four-section structure
The document SHALL contain, in order, the sections Goal, Relevant C++ concepts, Questions to address, and References.

#### Scenario: Structure is present
- **WHEN** the document is read
- **THEN** all four headings are present in the stated order

### Requirement: The concepts section explains the stage's concepts
The concepts section SHALL explain at least: abstract interfaces; virtual destructors; override and final; owning versus borrowed storage; the clone idiom. Each concept SHALL be tied to the requirement or code path that exercises it.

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
