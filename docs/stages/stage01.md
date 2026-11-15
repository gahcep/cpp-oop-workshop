# Stage 01 — Representation, invariant and layout

## Goal

Build the first version of the type: two metadata fields, one invariant (the
4096-byte ceiling), const-correct accessors, and a layout you predict before you
print it. Nothing owns memory yet — the point is to see how C++ lays out members
and which type traits follow from the class definition.

## Relevant C++ concepts

### Aggregate initialization
An aggregate has no user-declared constructors, no private or protected
non-static data members, no virtual functions and no virtual bases.
`BufferRecord{7, 100}` initializes its members in declaration order, and a
narrowing conversion inside the braces is ill-formed.
*In the code:* `struct BufferRecord` is the aggregate; `static_assert(std::is_aggregate_v<BufferRecord>)`
pins it.

### Standard-layout
A class is standard-layout when all non-static data members share one access
level, there are no virtual functions or virtual bases, and base/member ordering
rules hold. It is what makes the object's byte layout predictable across
compilers.
*In the code:* `ByteBuffer` has only private data and no virtuals, so
`std::is_standard_layout_v` holds.

### Trivially copyable
Trivial copy constructor, trivial copy assignment and trivial destructor make a
type trivially copyable: its bytes can be copied with `memcpy` and the result is
a valid object. Member functions do not affect this.
*In the code:* `std::is_trivially_copyable_v<ByteBuffer>` is asserted, while
`std::is_trivially_default_constructible_v` is asserted false because of the
default member initializers.

### Alignment and padding
Each member starts at an offset that is a multiple of its alignment, so a
`std::uint8_t` followed by a `std::size_t` on a 64-bit target leaves seven padding
bytes. `sizeof` must be a multiple of `alignof`.
*In the code:* `print_addresses()` exposes the offsets instead of trusting them.

### const overloading
Two `identifier()` overloads differ only in the constness of `*this`. Overload
resolution calls the mutable one on a non-const object and the const one on a
const object or reference, which is how const-correctness reaches callers.
*In the code:* `std::uint8_t& identifier()` and `const std::uint8_t& identifier() const`.

### Class invariant
An invariant is a property every public operation preserves. Here the count never
exceeds 4096; keeping the field private and mutating it only through a validating
setter is what makes the invariant enforceable.
*In the code:* `set_byte_count()` checks `limit` before assigning `count_`.

### Out-of-line definitions and the ODR
A function defined inside the class is implicitly `inline`, so it may be inlined
away or emitted as a weak symbol. Defining it outside the class gives one strong
definition for the whole program and a symbol tools such as `nm` can find.
*In the code:* `std::size_t ByteBuffer::byte_count() const { return count_; }`.

## Questions to address

Legend: `easy` — definition-level recall; `medium` — needs reading `stage01.cpp`;
`hard` — needs reasoning about layout, traits or ABI.

**S01-Q01** — difficulty: `easy` — requirement: BufferRecord exposes the raw fields as an aggregate
Why can `BufferRecord{7, 100}` be constructed directly, while `ByteBuffer` cannot
be initialized that way?
<details><summary>Expected answer</summary>
`BufferRecord` is an aggregate: it has no user-declared constructors, no private
or protected non-static data members, no virtual functions and no virtual bases,
so braced initialization writes the members in order. `ByteBuffer` has private
data members, which disqualifies it from being an aggregate, and its default
member initializers make it non-trivially default constructible.
</details>

**S01-Q02** — difficulty: `easy` — requirement: ByteBuffer keeps its state private
What exactly would be lost if `id_` and `count_` were public, as in
`BufferRecord`?
<details><summary>Expected answer</summary>
The 4096-byte invariant. Any caller could write `count_ = 100000` without going
through `set_byte_count()`, so the class could no longer guarantee that the stored
count is valid. Private data plus a validating setter is what turns the rule into
an invariant rather than a convention.
</details>

**S01-Q03** — difficulty: `medium` — requirement: set_byte_count enforces the 4096 limit
After a successful `set_byte_count(100)`, what changes in the object when
`set_byte_count(4097)` is called?
<details><summary>Expected answer</summary>
Nothing. The function compares against `limit` first and returns `false` before
touching `count_`, so the previous value stays 100. Because the check precedes the
mutation, no rollback and no try/catch are needed.
</details>

**S01-Q04** — difficulty: `medium` — requirement: identifier is writable only through a non-const object
Why does `identifier()` need both a non-const and a const overload, and what goes
wrong if only the non-const one exists?
<details><summary>Expected answer</summary>
A const object or a `const ByteBuffer&` can only call const member functions, so
without the const overload `observer.identifier()` would not compile. Adding a
non-const `identifier()` alone would force callers to cast away constness to read
the value, which defeats const-correctness.
</details>

**S01-Q05** — difficulty: `hard` — requirement: Layout is observable through printed addresses
Predict all three addresses printed by `print_addresses()` on a 64-bit target
before running the program.
<details><summary>Expected answer</summary>
`object` and `id` are equal, because `id_` is the first member at offset 0.
`count` equals `object + 8`: `id_` occupies one byte, then seven padding bytes
align `count_` to its 8-byte boundary. The total size is 16 and the alignment 8.
</details>

**S01-Q06** — difficulty: `hard` — requirement: Layout and special-member traits are asserted at compile time
Which `static_assert` fails first if `ByteBuffer` gains a virtual destructor, and
why?
<details><summary>Expected answer</summary>
`std::is_standard_layout_v<ByteBuffer>` fails: a virtual function adds a vtable
pointer and makes the class non-standard-layout. The trivially-copyable assertion
fails too, because a user-declared destructor is not trivial. The aggregate
assertion is unaffected — it is about `BufferRecord`.
</details>

**S01-Q07** — difficulty: `medium` — requirement: Layout and special-member traits are asserted at compile time
Why is `ByteBuffer` trivially copyable even though it has member functions,
private data and default member initializers?
<details><summary>Expected answer</summary>
Trivial copyability depends only on the copy constructor, copy assignment and
destructor being trivial, and here all three are implicitly defined. Member
functions and access specifiers do not matter; default member initializers change
default construction, not copying.
</details>

**S01-Q08** — difficulty: `medium` — requirement: byte_count has one out-of-line definition
Why is `byte_count()` defined outside the class while `identifier()` is defined
inline, and how does `nm -C` show the difference?
<details><summary>Expected answer</summary>
An in-class definition is implicitly `inline`, so the compiler may inline it or
emit a weak symbol that can vanish. The out-of-line definition produces one strong
symbol, `ByteBuffer::byte_count() const`, which `nm -C build/stage01` lists. The
ODR allows exactly one definition in the program, which is what a non-inline
out-of-class definition provides.
</details>

## References

- C++20 [dcl.init.aggr] — aggregate initialization; [class.prop] — standard-layout
  and trivially copyable; [basic.align] — alignment and padding;
  [dcl.fct] — function overloading; [basic.def.odr] — the one-definition rule.
- cppreference: [aggregate initialization](https://en.cppreference.com/w/cpp/language/aggregate_initialization),
  [standard-layout class](https://en.cppreference.com/w/cpp/language/classes#Standard-layout_class),
  [trivially copyable](https://en.cppreference.com/w/cpp/language/trivial),
  [object alignment](https://en.cppreference.com/w/cpp/language/object#Alignment),
  [overload resolution](https://en.cppreference.com/w/cpp/language/overload_resolution),
  [const member functions](https://en.cppreference.com/w/cpp/language/member_functions#const-_and_volatile-qualified_member_functions),
  [ODR](https://en.cppreference.com/w/cpp/language/definition).
- Paper: P0960R3 "Allow initializing aggregates from a parenthesized list of
  values" explains how aggregate initialization was extended in C++20.
