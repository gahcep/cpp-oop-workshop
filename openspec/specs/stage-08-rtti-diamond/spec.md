# stage-08-rtti-diamond Specification

## Purpose
Documents the eighth workshop stage: a virtual diamond, cross-casting, and the ABI artifacts a student inspects rather than memorises.

## Requirements

### Requirement: BufferIdentity is a shared virtual base
`BufferIdentity` SHALL be polymorphic with a virtual destructor and pure virtual `identifier() const`; `Readable` and `Writable` SHALL derive from it virtually and declare `size() const` and `resize(std::size_t)` respectively.

#### Scenario: Both branches reach one identity
- **WHEN** a `ByteBuffer` is converted to `Readable*` and to `Writable*`
- **THEN** both convert to the same `BufferIdentity*` subobject

### Requirement: ByteBuffer implements both interfaces
`ByteBuffer` SHALL be `final`, implement `identifier()`, `size()` and `resize()`, and declare its destructor out of line so the ABI can be inspected.

#### Scenario: Resizing through one branch is visible through the other
- **WHEN** `resize(64)` is called through `Writable*` and `size()` is read through `Readable*`
- **THEN** `size()` returns 64

### Requirement: Cross-casts resolve to the same subobjects
`dynamic_cast<Writable*>(reader)` SHALL return the pointer already held as `Writable*`, and `dynamic_cast<void*>(writer)` SHALL return the address of the complete `ByteBuffer` object.

#### Scenario: Cross-cast and complete-object cast
- **WHEN** the stage casts a `Readable*` to `Writable*` and a `Writable*` to `void*`
- **THEN** the first equals the existing `Writable*` and the second equals the `ByteBuffer` address

### Requirement: Base and object addresses are observable
The stage SHALL print the addresses of the complete object, the `Readable`, `Writable` and `BufferIdentity` subobjects, and the result of `typeid(*reader).name()`; the base addresses MAY differ from the object address.

#### Scenario: Printed addresses expose the ABI
- **WHEN** the stage runs
- **THEN** it prints five lines labelled object, readable, writable, identity and RTTI, and the RTTI line names `ByteBuffer`

### Requirement: Dispatch stays type-erased
`dispatch(const Readable&)` SHALL call `size()` through the interface without naming `ByteBuffer`, so the call is virtual at `-O0`.

#### Scenario: Dispatch sees the resized value
- **WHEN** `dispatch(*reader)` is called after `resize(64)`
- **THEN** it returns 64

### Requirement: The stage ships a companion study document
The stage SHALL provide `docs/stages/stage08.md`, written in English, whose first section states the goal of the stage and which part of the `ByteBuffer` model it introduces.

#### Scenario: Companion file exists with a goal
- **WHEN** the repository is checked out
- **THEN** `docs/stages/stage08.md` exists and opens with a Goal section describing what the stage builds

### Requirement: The companion document follows the four-section structure
The document SHALL contain, in order, the sections Goal, Relevant C++ concepts, Questions to address, and References.

#### Scenario: Structure is present
- **WHEN** the document is read
- **THEN** all four headings are present in the stated order

### Requirement: The concepts section explains the stage's concepts
The concepts section SHALL explain at least: virtual inheritance and the diamond; dynamic_cast and cross-casts; RTTI; vtables, VTTs and thunks; this-pointer adjustment. Each concept SHALL be tied to the requirement or code path that exercises it.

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
