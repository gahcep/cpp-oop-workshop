# stage-03-ownership Specification

## Purpose
Documents the third workshop stage: the first type that really owns memory, releasing it through RAII and refusing to be copied.

## Requirements

### Requirement: The buffer owns a byte array
The stage SHALL allocate `new std::byte[size]{}` for a non-zero size, SHALL store `nullptr` for size 0, and the destructor SHALL release the array with `delete[]`.

#### Scenario: A four-byte buffer owns four value-initialized bytes
- **WHEN** `ByteBuffer buffer{4}` is created
- **THEN** `size()` returns 4 and every byte is value-initialized

#### Scenario: An empty buffer allocates nothing
- **WHEN** `ByteBuffer empty{0}` is created
- **THEN** it owns no array, so there is nothing for the destructor to free

### Requirement: Copying is deleted
The stage SHALL delete the copy constructor and the copy assignment operator, and `std::is_copy_constructible_v<ByteBuffer>` SHALL be false.

#### Scenario: A copy is rejected at compile time
- **WHEN** the code attempts `ByteBuffer copy = buffer;`
- **THEN** compilation fails because the copy constructor is deleted, which the stage asserts with `static_assert`

### Requirement: Elements are addressable by index
`operator[](std::size_t)` SHALL return `std::byte&` for an index, with `index < size()` as a documented precondition.

#### Scenario: A written byte reads back
- **WHEN** `buffer[0]` is assigned `std::byte{42}` on a four-byte buffer
- **THEN** reading `buffer[0]` yields `std::byte{42}`

### Requirement: The stage reports the owned size
The stage SHALL print `owned bytes: <size>` for the non-empty buffer.

#### Scenario: Expected console output
- **WHEN** the stage runs to completion
- **THEN** it prints `owned bytes: 4`

### Requirement: The stage ships a companion study document
The stage SHALL provide `docs/stages/stage03.md`, written in English, whose first section states the goal of the stage and which part of the `ByteBuffer` model it introduces.

#### Scenario: Companion file exists with a goal
- **WHEN** the repository is checked out
- **THEN** `docs/stages/stage03.md` exists and opens with a Goal section describing what the stage builds

### Requirement: The companion document follows the four-section structure
The document SHALL contain, in order, the sections Goal, Relevant C++ concepts, Questions to address, and References.

#### Scenario: Structure is present
- **WHEN** the document is read
- **THEN** all four headings are present in the stated order

### Requirement: The concepts section explains the stage's concepts
The concepts section SHALL explain at least: RAII; new[] and delete[]; shallow versus deep copy; deleted special members; preconditions. Each concept SHALL be tied to the requirement or code path that exercises it.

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
