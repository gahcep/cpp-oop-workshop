# stage-09-storage-policy Specification

## Purpose
Documents the ninth workshop stage: one value type over pluggable contiguous storage, with a concept standing in for a storage contract.

## Requirements

### Requirement: The storage concept checks the interface
The stage SHALL define `ContiguousStorage<Storage, T>` requiring `storage.data()` to yield `T*`, `immutable.data()` to yield `const T*`, and `immutable.size()` to convert to `std::size_t`.

#### Scenario: Storage without data is rejected
- **WHEN** a type without a `data()` member is substituted for `Storage`
- **THEN** the constraint is unsatisfied and compilation fails at the template boundary

### Requirement: BasicBuffer is constrained and forwards construction
`BasicBuffer<T, Storage>` SHALL be constrained by `ContiguousStorage<Storage, T>` and SHALL expose a constructor constrained by `std::constructible_from<Storage, Args...>` that forwards arguments and propagates `std::is_nothrow_constructible_v<Storage, Args...>` as its exception specification.

#### Scenario: Arguments reach the storage
- **WHEN** `BasicBuffer<std::byte, std::vector<std::byte>> dynamic(8u)` is constructed
- **THEN** the vector is created with 8 elements and `size()` returns 8

### Requirement: Accessors are constexpr on lvalues
`size()` and `operator[]` SHALL be `constexpr`, and `operator[]` SHALL be ref-qualified to lvalues and return `T&`.

#### Scenario: Elements are assignable through a compile-time buffer
- **WHEN** a buffer over `std::array<std::byte, 4>` is created in a `constexpr` function and its first byte is assigned
- **THEN** the assignment and the following reads are valid constant expressions

### Requirement: Fixed and dynamic storage share one interface
A buffer over `std::array<std::byte, 4>` SHALL have its size fixed by the type and be usable in constant evaluation, while a buffer over `std::vector<std::byte>` SHALL take its size at runtime.

#### Scenario: Compile-time size for array storage
- **WHEN** the stage evaluates its `constexpr bool fixed_buffer_works()` helper
- **THEN** `static_assert(fixed_buffer_works())` succeeds with size 4 and byte 42

### Requirement: The stage reports the shared interface
The stage SHALL print `same interface: fixed storage at compile time, vector at runtime`.

#### Scenario: Expected console output
- **WHEN** the stage runs to completion
- **THEN** the line above is printed exactly once

### Requirement: The stage ships a companion study document
The stage SHALL provide `docs/stages/stage09.md`, written in English, whose first section states the goal of the stage and which part of the `ByteBuffer` model it introduces.

#### Scenario: Companion file exists with a goal
- **WHEN** the repository is checked out
- **THEN** `docs/stages/stage09.md` exists and opens with a Goal section describing what the stage builds

### Requirement: The companion document follows the four-section structure
The document SHALL contain, in order, the sections Goal, Relevant C++ concepts, Questions to address, and References.

#### Scenario: Structure is present
- **WHEN** the document is read
- **THEN** all four headings are present in the stated order

### Requirement: The concepts section explains the stage's concepts
The concepts section SHALL explain at least: templates; concepts and requires-clauses; forwarding references; conditional noexcept; constexpr; storage policy. Each concept SHALL be tied to the requirement or code path that exercises it.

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
