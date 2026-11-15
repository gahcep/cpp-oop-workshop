# Stage 06 — Rule of Zero, vector storage and span views

## Goal

Stop writing special members. The buffer stores a `std::vector<std::byte>`, copies
itself correctly with no user code, and hands out `std::span` views that borrow the
storage and cannot be obtained from a temporary.

## Relevant C++ concepts

### Rule of Zero
If every resource is held by a type that already manages it, the class needs no
destructor, copy or move operations: the compiler-generated ones are correct. The
vector owns the bytes, so `ByteBuffer` only provides behaviour.
*In the code:* the class declares no special members at all.

### vector as sole owner
`std::vector` owns a contiguous heap block, copies deeply, moves in constant time
and frees in its destructor. Using it removes the manual `new[]`/`delete[]` and the
Rule of Five from stage 05.
*In the code:* `std::vector<std::byte> bytes_`.

### span as a non-owning view
`std::span` is a pointer plus a length. It never copies, never frees, and its
lifetime is independent of the object it points into — so it can dangle.
*In the code:* `bytes()` returns `std::span<std::byte>` / `std::span<const std::byte>`.

### Ref-qualified member functions
A trailing `&`, `const &` or `&&` on a member function constrains the value category
of `*this`. Ref qualifiers let a view be denied on temporaries while remaining
available on lvalues.
*In the code:* `at() &`, `at() const &`, and the deleted `at() const &&` and
`bytes() const &&`.

### Dangling views
A span outlives nothing: if the owning buffer is destroyed or its vector
reallocates, every span handed out earlier refers to released memory. Correct calls
on lvalues do not protect against later invalidation.
*In the code:* the comment above the final assertion in `main()`.

### Defaulted comparison
`operator==` can be defaulted, which compares members in declaration order and
returns `bool`. For equal-size vectors this compares the byte sequences, so copies
compare equal and edited copies do not.
*In the code:* `friend bool operator==(const ByteBuffer&, const ByteBuffer&) = default;`.

## Questions to address

Legend: `easy` — definition-level recall; `medium` — needs reading `stage06.cpp`;
`hard` — needs reasoning about lifetimes or overload resolution.

**S06-Q01** — difficulty: `medium` — requirement: Storage is a vector and follows the Rule of Zero
Which special members would you have to write if the member were a raw pointer
instead of `std::vector`, and why are they unnecessary now?
<details><summary>Expected answer</summary>
The full Rule of Five: destructor freeing the array, copy constructor and copy
assignment for deep copies, move constructor and move assignment for transfers.
The vector already implements all five correctly, so the generated ones for
`ByteBuffer` are correct and Rule of Zero applies.
</details>

**S06-Q02** — difficulty: `medium` — requirement: at enforces bounds and ref qualification
What does `at()` do that `operator[]` in stage 03 did not, and which exception
escapes on a bad index?
<details><summary>Expected answer</summary>
It checks the index and throws `std::out_of_range` when it is not less than the
size. Stage 03's `operator[]` had an unchecked precondition and read out of bounds,
which is undefined behaviour.
</details>

**S06-Q03** — difficulty: `hard` — requirement: at enforces bounds and ref qualification
Why are `at() const &` and `bytes() const &&` deleted, and what error appears if you
call `bytes()` on a temporary?
<details><summary>Expected answer</summary>
`const &&` matches a const temporary. Deleting it makes the call ill-formed: "use
of deleted function". Without it the temporary would hand out a span that dangles
immediately, because the vector dies at the end of the full expression.
</details>

**S06-Q04** — difficulty: `hard` — requirement: Views are available only for lvalues
How does the `HasTemporaryView` concept detect the deleted overload at compile
time?
<details><summary>Expected answer</summary>
`requires { T{1}.bytes(); }` asks whether that expression is well-formed: `T{1}`
creates a temporary, and calling `bytes()` on it selects the deleted `const &&`
overload, so the expression is ill-formed and the concept is unsatisfied. The
`static_assert` records the result.
</details>

**S06-Q05** — difficulty: `medium` — requirement: Equality compares byte sequences
Why does `copy != original` hold after `copy.bytes()[0] = std::byte{7}` while
before that line the two buffers compared equal?
<details><summary>Expected answer</summary>
The defaulted `operator==` compares the vectors, which compares size and each byte.
The copy owns its own vector, so changing one byte makes the sequences differ and
equality becomes false.
</details>

**S06-Q06** — difficulty: `easy` — requirement: The stage reports the Rule of Zero outcome
What does the final line summarise, and which assertion demonstrates the "view
borrows storage" half?
<details><summary>Expected answer</summary>
`Rule of Zero: copy is independent; view borrows storage`. The view half is shown
when `copy.bytes()[0] = std::byte{7}` changes the copy while `original` keeps 42:
the span writes through to the vector it borrows.
</details>

## References

- C++20 [class.copy] — implicitly generated copy/move; [class.compare.default] —
  defaulted equality; [span.overview] — `std::span`; [vector.overview] — vector
  ownership; [dcl.fct] — ref-qualified member functions.
- cppreference: [rule of zero](https://en.cppreference.com/w/cpp/language/rule_of_three),
  [std::vector](https://en.cppreference.com/w/cpp/container/vector),
  [std::span](https://en.cppreference.com/w/cpp/container/span),
  [member functions with ref-qualifiers](https://en.cppreference.com/w/cpp/language/member_functions#ref-qualified_member_functions),
  [default comparisons](https://en.cppreference.com/w/cpp/language/default_comparisons).
- Paper: P0122R7 "span: bounds-safe views for sequences of objects" is the
  proposal behind `std::span`; it defines the non-owning contract this stage
  depends on.
