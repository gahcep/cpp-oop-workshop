# stage-02-constructors Specification

## Purpose
Documents the second workshop stage: constructors, explicit conversion, member initialization order, and what happens when construction fails.

## Requirements

### Requirement: The default constructor delegates to size zero
The stage SHALL provide `ByteBuffer()` that delegates to the size constructor with 0, so a default-constructed buffer reports a byte count of 0.

#### Scenario: Default construction yields an empty buffer
- **WHEN** a `ByteBuffer` is default constructed
- **THEN** `byte_count()` returns 0 and `identifier()` returns 0

### Requirement: The size constructor is explicit and validated
`explicit ByteBuffer(std::size_t)` SHALL reject a count above 4096 by throwing `std::invalid_argument` from a private `checked()` helper used in the member initializer; `std::is_constructible_v<ByteBuffer, std::size_t>` SHALL be true and `std::is_convertible_v<std::size_t, ByteBuffer>` SHALL be false.

#### Scenario: Direct initialization with a valid size
- **WHEN** `ByteBuffer sized{16}` is created
- **THEN** it is constructed and `byte_count()` returns 16

#### Scenario: Copy initialization is ill-formed
- **WHEN** the code tries `ByteBuffer b = 16;`
- **THEN** compilation fails because the constructor is `explicit`, which the stage asserts with `static_assert(!std::is_convertible_v<std::size_t, ByteBuffer>)`

#### Scenario: Oversized input throws
- **WHEN** `ByteBuffer invalid{4097}` is attempted inside a `try` block
- **THEN** `std::invalid_argument` is thrown and caught, and no buffer object exists

### Requirement: Members are constructed and destroyed in declaration order
The stage SHALL declare two `Trace` members before the value fields; each `Trace` SHALL print `+ <label>` when constructed and `- <label>` when destroyed, so construction follows declaration order and destruction its reverse, and the constructor body runs after every member is initialized.

#### Scenario: Message order for two successful constructions
- **WHEN** two valid buffers are created and destroyed inside a scope
- **THEN** the output shows `+ first member`, `+ second member`, `constructor body: <count>` for each buffer, then `- second member`, `- first member` in reverse

### Requirement: Failed construction destroys only constructed members
When the size check throws during initialization, the stage SHALL destroy the `Trace` members already constructed and SHALL NOT execute the constructor body.

#### Scenario: Failure unwinds the constructed members
- **WHEN** `ByteBuffer invalid{4097}` throws
- **THEN** both `Trace` destructors run, no `constructor body` line is printed for that attempt, and `caught: byte count > 4096` is reported

### Requirement: The stage reports each construction attempt
The stage SHALL print `constructor body: <count>` for every successful construction and `caught: byte count > 4096` after the rejected attempt.

#### Scenario: Expected console output
- **WHEN** the stage runs to completion
- **THEN** the output contains three `constructor body` lines (0, 16 and none for the failed attempt) and the single `caught:` line

### Requirement: The stage ships a companion study document
The stage SHALL provide `docs/stages/stage02.md`, written in English, whose first section states the goal of the stage and which part of the `ByteBuffer` model it introduces.

#### Scenario: Companion file exists with a goal
- **WHEN** the repository is checked out
- **THEN** `docs/stages/stage02.md` exists and opens with a Goal section describing what the stage builds

### Requirement: The companion document follows the four-section structure
The document SHALL contain, in order, the sections Goal, Relevant C++ concepts, Questions to address, and References.

#### Scenario: Structure is present
- **WHEN** the document is read
- **THEN** all four headings are present in the stated order

### Requirement: The concepts section explains the stage's concepts
The concepts section SHALL explain at least: constructor delegation; explicit constructors; member initialization order; exceptions thrown from a constructor; unwinding of already constructed members. Each concept SHALL be tied to the requirement or code path that exercises it.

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
