# stage-01-layout Specification

## Purpose
Documents the first workshop stage: the raw value fields, the 4096-byte invariant, and the object layout a reader must predict and verify.

## Requirements

### Requirement: BufferRecord exposes the raw fields as an aggregate
The stage SHALL declare `struct BufferRecord` with public `std::uint8_t id` and `std::size_t count` members, initializable as `BufferRecord{7, 100}`, and `std::is_aggregate_v<BufferRecord>` SHALL be true.

#### Scenario: Aggregate initialization sets both fields
- **WHEN** a `BufferRecord` is created as `BufferRecord{7, 100}`
- **THEN** `id` is 7 and `count` is 100, with no constructor involved

### Requirement: ByteBuffer keeps its state private
The stage SHALL declare `class ByteBuffer` with a private `std::uint8_t id_` and `std::size_t count_`, exposing `byte_count() const`, `set_byte_count(std::size_t)`, and `identifier()` overloads for ordinary and const objects.

#### Scenario: Default state is zero
- **WHEN** a default-constructed `ByteBuffer` is inspected
- **THEN** `byte_count()` returns 0 and `identifier()` returns 0

### Requirement: set_byte_count enforces the 4096 limit
`set_byte_count` SHALL accept any count up to and including `static constexpr std::size_t limit = 4096` and return true, and SHALL reject a larger count by returning false without changing the stored value.

#### Scenario: A value within the limit is accepted
- **WHEN** `set_byte_count(100)` is called on a default-constructed buffer
- **THEN** it returns true and `byte_count()` is 100

#### Scenario: A value above the limit leaves the previous value
- **WHEN** `set_byte_count(4097)` follows the accepted 100
- **THEN** it returns false and `byte_count()` is still 100

### Requirement: identifier is writable only through a non-const object
The stage SHALL provide `std::uint8_t& identifier()` and `const std::uint8_t& identifier() const` overloads, so a value written through the non-const overload is visible through a const reference to the same object.

#### Scenario: Written value is observable through a const reference
- **WHEN** `identifier()` is assigned 7 and the object is observed through `const ByteBuffer&`
- **THEN** the const overload returns 7

### Requirement: Layout is observable through printed addresses
The stage SHALL print `sizeof` and `alignof` for `ByteBuffer`, and the addresses of the object, `id_` and `count_`, through `print_addresses() const`.

#### Scenario: Reported size and alignment on a 64-bit target
- **WHEN** the stage runs where `std::size_t` is 8 bytes
- **THEN** it reports `size=16 alignment=8` and `count_` appears 8 bytes past the object address

### Requirement: Layout and special-member traits are asserted at compile time
The stage SHALL `static_assert` `std::is_aggregate_v<BufferRecord>`, `!std::is_aggregate_v<ByteBuffer>`, `std::is_standard_layout_v<ByteBuffer>`, `std::is_trivially_copyable_v<ByteBuffer>` and `!std::is_trivially_default_constructible_v<ByteBuffer>`.

#### Scenario: A trait regression fails the build
- **WHEN** a member or special member is changed so one of those traits stops holding
- **THEN** compilation fails at the corresponding `static_assert`

### Requirement: byte_count has one out-of-line definition
`byte_count()` SHALL be defined outside the class body, so the built binary exports a single `ByteBuffer::byte_count() const` symbol that can be inspected.

#### Scenario: Symbol is present in the built binary
- **WHEN** the stage binary is inspected with `nm -C`
- **THEN** exactly one `ByteBuffer::byte_count() const` definition is listed

### Requirement: The stage ships a companion study document
The stage SHALL provide `docs/stages/stage01.md`, written in English, whose first section states the goal of the stage and which part of the `ByteBuffer` model it introduces.

#### Scenario: Companion file exists with a goal
- **WHEN** the repository is checked out
- **THEN** `docs/stages/stage01.md` exists and opens with a Goal section describing what the stage builds

### Requirement: The companion document follows the four-section structure
The document SHALL contain, in order, the sections Goal, Relevant C++ concepts, Questions to address, and References.

#### Scenario: Structure is present
- **WHEN** the document is read
- **THEN** all four headings are present in the stated order

### Requirement: The concepts section explains the stage's concepts
The concepts section SHALL explain at least: aggregate initialization; standard-layout and trivially copyable types; alignment and padding; const overloading; the class invariant; out-of-line definitions and the ODR. Each concept SHALL be tied to the requirement or code path that exercises it.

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
