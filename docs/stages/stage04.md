# Stage 04 — Deep copy, copy-and-swap and the strong guarantee

## Goal

Make copying legal and safe: every copy owns its own array, assignment never
destroys the old value before the new one exists, and an allocation failure leaves
the target exactly as it was.

## Relevant C++ concepts

### Deep copy
A copy constructor allocates a buffer of the source's size and copies the bytes, so
the two objects share nothing. Independence is the observable property: writing
through the copy cannot be seen through the source.
*In the code:* `ByteBuffer(const ByteBuffer& other) : ByteBuffer(other.size_)`
followed by `std::copy_n`.

### copy-and-swap
Assignment is expressed as "make a copy, then swap": build a temporary from the
source, exchange state with the target, and let the temporary's destructor release
the target's old array. One implementation provides both correctness and the strong
guarantee.
*In the code:* `ByteBuffer temporary(other); swap(temporary);` inside
`operator=`.

### Strong exception guarantee
An operation offers the strong guarantee when a failure leaves the object exactly
as it was. Copy-and-swap gets it for free: the target is only touched after the
copy has been fully constructed.
*In the code:* `target` still holds 9 after the injected `std::bad_alloc`.

### noexcept
`swap` is marked `noexcept` because it only exchanges a size and a pointer and must
not throw; that lets containers and algorithms rely on it when moving elements.
*In the code:* `void swap(ByteBuffer& other) noexcept`.

### Allocation failure
`operator new` reports exhaustion by throwing `std::bad_alloc`. A stage that wants
to exercise the failure path can inject it deterministically instead of hoping for
memory pressure.
*In the code:* `static inline bool fail_next_allocation`, consumed through
`std::exchange` in `allocate()`.

## Questions to address

Legend: `easy` — definition-level recall; `medium` — needs reading `stage04.cpp`;
`hard` — needs reasoning about guarantees or object lifetime.

**S04-Q01** — difficulty: `easy` — requirement: Copy construction produces an independent array
After `ByteBuffer target = source;`, which of the two objects owns the bytes and
what does the other one own?
<details><summary>Expected answer</summary>
Both own their own array. The copy constructor allocated a new array of the same
size and copied the bytes into it, so `target` and `source` share no memory and
each destructor frees only its own allocation.
</details>

**S04-Q02** — difficulty: `medium` — requirement: Assignment is copy-and-swap
Which line of `operator=` actually changes the target, and why does the temporary
object matter?
<details><summary>Expected answer</summary>
`swap(temporary)` is the first line that modifies the target: before it, the
temporary holds the new value and the target still holds the old one. After the
swap, the temporary holds the old array and frees it when it is destroyed at the
end of the full expression.
</details>

**S04-Q03** — difficulty: `medium` — requirement: swap is noexcept
Why is it safe to mark `swap` `noexcept` for this type?
<details><summary>Expected answer</summary>
It only exchanges `size_` and `data_` with `std::swap`, which for a `size_t` and a
pointer cannot throw. Nothing is allocated or copied, so there is no failure path
to propagate.
</details>

**S04-Q04** — difficulty: `hard` — requirement: A failed allocation leaves the target unchanged
Walk through the injected failure: which call throws, and why is the target still
byte 9 afterwards?
<details><summary>Expected answer</summary>
`ByteBuffer temporary(other)` calls `allocate()`, which consumes the flag and
throws `std::bad_alloc` before any array is created. The throw leaves the
function before `swap`, so the target never changes and still holds 9; the stack
unwinding destroys the partially constructed temporary, which owns nothing.
</details>

**S04-Q05** — difficulty: `hard` — requirement: A failed allocation leaves the target unchanged
Why does the strong guarantee depend on the order of operations rather than on a
try/catch block in `operator=`?
<details><summary>Expected answer</summary>
Because the target is mutated only after the risky step succeeded. Constructing
the temporary is the only operation that can throw, and it happens first; if it
throws, nothing has touched the target. A try/catch would have to restore the
previous state manually, which is harder to get right and unnecessary here.
</details>

**S04-Q06** — difficulty: `easy` — requirement: The stage reports the handled failure
After the failure, the program assigns again without an injected fault. What does
the target hold, and which line proves it?
<details><summary>Expected answer</summary>
It holds 7 at index 0, the source value: the second `target = source;` runs the
same copy-and-swap path with allocation working, and
`assert(target[0] == std::byte{7})` proves it.
</details>

## References

- C++20 [class.copy.ctor] — copy construction; [class.copy.assign] — copy
  assignment; [expr.throw] and [except.ctor] — propagation and unwinding;
  [expr.new] — allocation failure; [except.spec] — `noexcept` specifications.
- cppreference: [copy constructor](https://en.cppreference.com/w/cpp/language/copy_constructor),
  [copy assignment operator](https://en.cppreference.com/w/cpp/language/copy_assignment),
  [copy-and-swap idiom](https://en.cppreference.com/w/cpp/language/copy_assignment#Copy_and_swap),
  [exceptions](https://en.cppreference.com/w/cpp/language/exceptions),
  [bad_alloc](https://en.cppreference.com/w/cpp/memory/new/bad_alloc),
  [noexcept specifier](https://en.cppreference.com/w/cpp/language/noexcept_spec).
- Clause note: [basic.exception]/[except.ctor] fix the guarantee that unwinding
  destroys constructed subobjects; the copy-and-swap pattern is the practical
  recipe built on that rule.
