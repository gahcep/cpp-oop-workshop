# stage-06-value-view Specification

## Purpose
Documents the sixth workshop stage: the value type backed by `std::vector`, with borrowed span views that exist only for lvalues.

## Requirements

### Requirement: Storage is a vector and follows the Rule of Zero
The stage SHALL store bytes in `std::vector<std::byte>`, SHALL declare no copy, move or destructor operations of its own, and SHALL report `size()` from the vector.

#### Scenario: A copy owns independent bytes
- **WHEN** a buffer holding 42 at index 0 is copied and the copy's byte is set to 7 through its view
- **THEN** the original keeps 42 and the copy holds 7

### Requirement: at enforces bounds and ref qualification
`at()` SHALL be bounds-checked through the vector, SHALL return `std::byte&` on lvalues and `const std::byte&` on const lvalues, and its `const &&` overload SHALL be deleted.

#### Scenario: Out-of-range access throws
- **WHEN** `at()` is called with an index equal to or greater than the size
- **THEN** `std::out_of_range` is thrown

### Requirement: Views are available only for lvalues
`bytes()` SHALL return `std::span<std::byte>` on lvalues and `std::span<const std::byte>` on const lvalues, its `const &&` overload SHALL be deleted, and a requires-expression building a view from a temporary `ByteBuffer` SHALL evaluate to false.

#### Scenario: A temporary cannot hand out a view
- **WHEN** the stage evaluates its `HasTemporaryView` concept for `ByteBuffer`
- **THEN** the concept is unsatisfied, which the stage asserts with `static_assert`

### Requirement: Equality compares byte sequences
The stage SHALL provide a defaulted `operator==`, so equal contents compare equal and a modified byte breaks equality.

#### Scenario: Different bytes compare unequal
- **WHEN** a copy differs from the original in one byte
- **THEN** `copy == original` is false

### Requirement: The stage reports the Rule of Zero outcome
The stage SHALL print `Rule of Zero: copy is independent; view borrows storage`.

#### Scenario: Expected console output
- **WHEN** the stage runs to completion
- **THEN** the line above is printed exactly once

### Requirement: The stage ships a companion study document
The stage SHALL provide `docs/stages/stage06.md`, written in English, whose first section states the goal of the stage and which part of the `ByteBuffer` model it introduces.

#### Scenario: Companion file exists with a goal
- **WHEN** the repository is checked out
- **THEN** `docs/stages/stage06.md` exists and opens with a Goal section describing what the stage builds

### Requirement: The companion document follows the four-section structure
The document SHALL contain, in order, the sections Goal, Relevant C++ concepts, Questions to address, and References.

#### Scenario: Structure is present
- **WHEN** the document is read
- **THEN** all four headings are present in the stated order

### Requirement: The concepts section explains the stage's concepts
The concepts section SHALL explain at least: the Rule of Zero; std::vector as sole owner; std::span as a non-owning view; ref-qualified member functions; dangling views. Each concept SHALL be tied to the requirement or code path that exercises it.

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
