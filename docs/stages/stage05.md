# Stage 05 — Move semantics and the Rule of Five

## Goal

Move ownership instead of copying it: a moved-from buffer gives away its array and
becomes empty, the operation is `noexcept`, and a `std::vector<ByteBuffer>` grows
without duplicating bytes.

## Relevant C++ concepts

### Move semantics
A move constructor takes the source's resources and leaves the source valid but
empty. It is a distinct overload selected for rvalues, not a copy with a flag; the
programmer writes the transfer explicitly.
*In the code:* `ByteBuffer(ByteBuffer&& other) noexcept`.

### std::exchange
`std::exchange(value, new_value)` returns the old value and stores the new one in a
single expression, which is exactly the "take and reset" step a move needs.
*In the code:* `size_(std::exchange(other.size_, 0))` and the same for `data_`.

### Rule of Five
If a type needs any of destructor, copy constructor, copy assignment, move
constructor or move assignment, it usually needs all five to stay coherent.
Stage 04 supplied three, stage 05 completes the set.
*In the code:* the five special members are all user-declared.

### noexcept and container reallocation
`std::vector` moves elements instead of copying them during reallocation only when
the move constructor is `noexcept`; otherwise it falls back to copying for the
strong guarantee. Marking moves `noexcept` is what makes growing a vector cheap.
*In the code:* the `static_assert`s on `is_nothrow_move_constructible` and
`is_nothrow_move_assignable`.

### Moved-from state
A moved-from object is valid but unspecified: it can be destroyed or assigned to,
and this type chooses the stronger promise that it is empty (`size() == 0`,
`data() == nullptr`).
*In the code:* both move operations reset the source through `std::exchange`.

## Questions to address

Legend: `easy` — definition-level recall; `medium` — needs reading `stage05.cpp`;
`hard` — needs reasoning about ownership transfer or vector behaviour.

**S05-Q01** — difficulty: `medium` — requirement: Move construction transfers the allocation
Before and after `ByteBuffer b{std::move(a)}`, which object owns the array, and
what do `a.size()` and `a.data()` report?
<details><summary>Expected answer</summary>
`b` owns the original array: `b.data()` equals the address captured before the
move. `a` is left with size 0 and a null pointer, because `std::exchange` reset
both members during construction of `b`.
</details>

**S05-Q02** — difficulty: `medium` — requirement: Move construction transfers the allocation
Why does the move constructor not allocate, and what would go wrong if it did?
<details><summary>Expected answer</summary>
It only copies a size and a pointer and then nulls the source, so no allocation is
needed. Allocating would defeat the purpose (moves would be as expensive as copies)
and would introduce a throwing step, contradicting the `noexcept` promise.
</details>

**S05-Q03** — difficulty: `hard` — requirement: Move assignment is noexcept and self-safe
Why does `operator=` first move the source into a temporary and then swap, rather
than assigning the members directly?
<details><summary>Expected answer</summary>
The temporary takes ownership of the source's array; swapping then gives the target
that array while the temporary receives the target's old one and frees it on
destruction. This also handles self-assignment: `this != &other` short-circuits the
case where the source and target are the same object.
</details>

**S05-Q04** — difficulty: `medium` — requirement: Move operations are asserted nothrow
What does removing `noexcept` from the move constructor change for
`std::vector<ByteBuffer>`?
<details><summary>Expected answer</summary>
`static_assert(std::is_nothrow_move_constructible_v<...>)` fails, and `vector`
stops using moves during reallocation: to preserve its strong guarantee it copies
elements instead, doubling the work and the memory traffic.
</details>

**S05-Q05** — difficulty: `hard` — requirement: Vector reallocation preserves contents
After `buffers.reserve(buffers.capacity() + 1)`, why does the first element still
report size 8?
<details><summary>Expected answer</summary>
Reallocation moves each element into the new storage. The move constructor transfers
the array, so the element's bytes survive; the move is `noexcept`, which is why the
vector is allowed to move rather than copy.
</details>

**S05-Q06** — difficulty: `easy` — requirement: The stage reports the move outcome
What does the final printed line claim, and which assertions support it?
<details><summary>Expected answer</summary>
`moves preserve the allocation; moved-from buffer is empty` — supported by
`b.data() == initial_storage`, `a.size() == 0 && a.data() == nullptr`, the
reassignment assertions, and `buffers.front().size() == 8`.
</details>

## References

- C++20 [class.copy.ctor] — move construction; [class.copy.assign] — move
  assignment; [except.spec] — `noexcept`; [container.requirements] —
  reallocation and the move-if-noexcept rule; [utility.exchange] — `std::exchange`.
- cppreference: [move constructor](https://en.cppreference.com/w/cpp/language/move_constructor),
  [move assignment](https://en.cppreference.com/w/cpp/language/move_operator),
  [std::exchange](https://en.cppreference.com/w/cpp/utility/exchange),
  [noexcept specifier](https://en.cppreference.com/w/cpp/language/noexcept_spec),
  [std::vector](https://en.cppreference.com/w/cpp/container/vector),
  [rule of three/five/zero](https://en.cppreference.com/w/cpp/language/rule_of_three).
- Paper: P1825R0 "Merged wording for P0527R1 and P1155R3" is the C++20 change
  that made returning and moving from locals cheaper and clarified implicit move;
  it is the reason the Rule of Five is still the safe default.
