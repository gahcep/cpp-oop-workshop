# Stage 10 — C++23: expected, if consteval and explicit object parameters

## Goal

Turn the value type into a factory: parse a `[length | payload]` frame, report
every rejection in the return type, and use three C++23 features — `std::expected`,
`if consteval` and the explicit object parameter — where each one fits.

## Relevant C++ concepts

### std::expected
`std::expected<T, E>` holds either a value or an error, so a factory can report
failure without exceptions and without an out-parameter. Callers must inspect the
result before touching the value.
*In the code:* `static std::expected<ByteBuffer, ParseError> parse(...)`.

### Error handling without exceptions
Returning `ParseError` makes the two failure modes part of the type. A `bad_alloc`
from the internal vector is still an exception: `expected` describes format errors,
not resource exhaustion.
*In the code:* `return std::unexpected(ParseError::length_mismatch);`.

### Explicit object parameters
A member function declared with an explicit `this` parameter (deduced `Self&`)
binds the object like an ordinary parameter, which lets one template cover const
and non-const objects while still rejecting temporaries.
*In the code:* `template<class Self> auto bytes(this Self& self)` under
`__cpp_explicit_this_parameter`, with ref-qualified overloads as the fallback.

### if consteval
`if consteval` selects a branch only during constant evaluation; at runtime the
`else` branch runs. It replaces tricks built on `std::is_constant_evaluated()` and
keeps both paths ordinary code.
*In the code:* `constexpr unsigned first_byte(std::span<const std::byte, 1>)`.

### Lvalue-only views
A span into a temporary dangles. Both the explicit-object and the ref-qualified
forms express "views require an lvalue", so the same guarantee survives on
compilers without the C++23 feature.
*In the code:* the `#if` around `bytes()`.

## Questions to address

Legend: `easy` — definition-level recall; `medium` — needs reading `stage10.cpp`;
`hard` — needs reasoning about error paths, constant evaluation or overload sets.

**S10-Q01** — difficulty: `easy` — requirement: Parse reports failures in the return type
Why is `std::expected<ByteBuffer, ParseError>` a better return type here than a
`bool` plus an out-parameter, or an exception?
<details><summary>Expected answer</summary>
The result carries either the buffer or the exact error, so the failure cannot be
ignored and no output argument is needed. An exception would make a routine format
error expensive and invisible in the signature; `bool` plus out-parameter loses the
error kind and allows a partially written output.
</details>

**S10-Q02** — difficulty: `medium` — requirement: A missing length is reported explicitly
Why is the empty span checked before reading `frame.front()`, and what would happen
without that check?
<details><summary>Expected answer</summary>
`front()` on an empty span is undefined behaviour. The explicit check returns
`ParseError::missing_length` first, so the length byte is only read when it exists.
</details>

**S10-Q03** — difficulty: `medium` — requirement: The declared length must match the payload
Why does `[2, 7]` fail while `[2, 7, 9]` succeeds, and why does `[0]` succeed?
<details><summary>Expected answer</summary>
The declared length is the first byte: 2 in both two-byte cases. After removing the
length byte, `[2, 7]` leaves one payload byte and mismatches; `[2, 7, 9]` leaves
two and matches. `[0]` declares zero payload bytes and has none left, so it is a
valid empty buffer.
</details>

**S10-Q04** — difficulty: `hard` — requirement: The parsed buffer owns its bytes
The parsed buffer copies the payload. What would change if `parse` stored a span
instead, and how would the mutation assertion behave?
<details><summary>Expected answer</summary>
A span would keep pointing into the caller's frame, so changing `frame[1]` after
parsing would change what the buffer reports and the `assert` would fail. Owning a
copy is what makes the result independent of the input's lifetime.
</details>

**S10-Q05** — difficulty: `hard` — requirement: Views are lvalue-only on every compiler
How do the explicit-object template and the ref-qualified fallback both reject
`ByteBuffer::parse(frame)->bytes()`?
<details><summary>Expected answer</summary>
In the template, `Self` is deduced as `ByteBuffer` and `this Self& self` requires an
lvalue, so a temporary cannot bind. In the fallback, `bytes() &&` is not declared
and `bytes() const &&` is deleted, so the call on the rvalue selects a deleted
overload.
</details>

**S10-Q06** — difficulty: `medium` — requirement: A single byte is readable in constant evaluation
Which branch of `first_byte` runs inside the `static_assert`, and why does the
runtime branch use `front()` instead of `data[0]`?
<details><summary>Expected answer</summary>
`if consteval` is true in the `static_assert`, so the `data[0]` branch runs and
yields 42. At runtime the `else` branch calls `front()`, which is the idiomatic
accessor for the first element of the fixed-extent span.
</details>

**S10-Q07** — difficulty: `easy` — requirement: The stage reports its C++23 features
On this compiler the final line says "explicit object parameter enabled". What
would it say elsewhere, and which macro decides?
<details><summary>Expected answer</summary>
It would say `ref-qualified accessor fallback` where
`__cpp_explicit_this_parameter < 202110L`. The `#if` around both `bytes()` and the
final print selects the branch, so the program reports which implementation it
compiled.
</details>

## References

- C++23 [expected] — `std::expected`; [dcl.fct] — explicit object parameters;
  [stmt.if] — `if consteval`; [span.overview] — fixed-extent spans;
  [dcl.constexpr] — constant evaluation.
- cppreference: [std::expected](https://en.cppreference.com/w/cpp/utility/expected),
  [explicit object parameter](https://en.cppreference.com/w/cpp/language/member_functions#Explicit_object_parameter),
  [if consteval](https://en.cppreference.com/w/cpp/language/if#Consteval_if),
  [std::span](https://en.cppreference.com/w/cpp/container/span),
  [unexpected](https://en.cppreference.com/w/cpp/utility/expected/unexpected).
- Papers: P0323R12 "std::expected" defines the result type; P0847R7 "Deducing this"
  defines explicit object parameters; P1938R3 "if consteval" replaces the
  `is_constant_evaluated` idiom.
