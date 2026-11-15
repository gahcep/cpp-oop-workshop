# stage-10-cpp23-factory Specification

## Purpose
Documents the tenth workshop stage: the C++23 frame factory that turns a length-prefixed frame into an owning buffer and reports parse failures in the return type.

## Requirements

### Requirement: Parse reports failures in the return type
The stage SHALL declare `enum class ParseError { missing_length, length_mismatch }` and `ByteBuffer::parse(std::span<const std::byte>)` returning `std::expected<ByteBuffer, ParseError>`.

#### Scenario: A valid frame yields a value
- **WHEN** `parse` receives the frame `[2, 7, 9]`
- **THEN** it returns an engaged `expected` holding a two-byte buffer

### Requirement: A missing length is reported explicitly
An empty frame SHALL be rejected with `ParseError::missing_length`, and the declared length SHALL be read from the first byte with `std::to_integer`.

#### Scenario: Empty input
- **WHEN** `parse` is called with an empty span
- **THEN** the result holds `ParseError::missing_length`

### Requirement: The declared length must match the payload
The stage SHALL reject a frame whose declared length differs from the number of remaining bytes with `ParseError::length_mismatch`, and SHALL accept a frame `[0]` as a valid empty buffer.

#### Scenario: Short payload
- **WHEN** `parse` receives `[2, 7]`
- **THEN** the result holds `ParseError::length_mismatch`

#### Scenario: Empty payload
- **WHEN** `parse` receives `[0]`
- **THEN** the result holds an engaged buffer of size 0

### Requirement: The parsed buffer owns its bytes
`parse` SHALL copy the payload into the buffer's own storage, so mutating the input frame afterwards does not change the result.

#### Scenario: Later frame edits are invisible
- **WHEN** a byte of the input frame is changed after a successful parse
- **THEN** the parsed buffer still holds the original payload bytes

### Requirement: Views are lvalue-only on every compiler
The stage SHALL expose `bytes()` for lvalues only: through an explicit object parameter template when available, otherwise through ref-qualified overloads with the `const &&` overload deleted.

#### Scenario: Temporary buffers cannot hand out views
- **WHEN** the code tries to call `bytes()` on a temporary `ByteBuffer`
- **THEN** compilation fails on both the explicit-object and the fallback path

### Requirement: A single byte is readable in constant evaluation
The stage SHALL implement `constexpr unsigned first_byte(std::span<const std::byte, 1>)` using `if consteval`, and SHALL `static_assert` that it yields 42 for a compile-time array.

#### Scenario: Constant evaluation takes the consteval branch
- **WHEN** `first_byte` is evaluated in the `static_assert`
- **THEN** the result is 42

### Requirement: The stage reports its C++23 features
The stage SHALL print `C++23: std::expected, if consteval; ` followed by `explicit object parameter enabled` or `ref-qualified accessor fallback`, whichever the compiler selects.

#### Scenario: Expected console output
- **WHEN** the stage runs to completion
- **THEN** exactly one of the two suffixes is printed after the prefix

### Requirement: The stage ships a companion study document
The stage SHALL provide `docs/stages/stage10.md`, written in English, whose first section states the goal of the stage and which part of the `ByteBuffer` model it introduces.

#### Scenario: Companion file exists with a goal
- **WHEN** the repository is checked out
- **THEN** `docs/stages/stage10.md` exists and opens with a Goal section describing what the stage builds

### Requirement: The companion document follows the four-section structure
The document SHALL contain, in order, the sections Goal, Relevant C++ concepts, Questions to address, and References.

#### Scenario: Structure is present
- **WHEN** the document is read
- **THEN** all four headings are present in the stated order

### Requirement: The concepts section explains the stage's concepts
The concepts section SHALL explain at least: std::expected; explicit object parameters; if consteval; error handling without exceptions; lvalue-only views. Each concept SHALL be tied to the requirement or code path that exercises it.

#### Scenario: Each concept is explained and connected
- **WHEN** the concepts list is compared with the stage file
- **THEN** every listed concept has a short explanation and a pointer to where the stage exercises it

### Requirement: The questionnaire covers every requirement
Every requirement that describes stage behaviour SHALL have at least one question in Questions to address, and every question SHALL name the behaviour requirement it checks; the study-document requirements are verified by the format check instead.

#### Scenario: Traceability covers the behaviour contract
- **WHEN** the questionnaire is compared with the behaviour requirement headings of this spec
- **THEN** each behaviour requirement is covered by at least one question that names it

### Requirement: References cite authoritative sources
The References section SHALL cite the C++23 standard, the cppreference page for each listed concept, and at least one WG21 paper or standard clause that defines the feature.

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
