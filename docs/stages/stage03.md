# Stage 03 — Ownership, RAII and forbidden copies

## Goal

Give the type real memory. From this stage on `ByteBuffer` owns a heap array,
releases it in the destructor, and refuses to be copied until a correct deep copy
exists. The stage is the first place where a missing `delete[]` leaks and a
careless copy double-frees.

## Relevant C++ concepts

### RAII
Resource acquisition is initialization: the constructor acquires, the destructor
releases, and every exit path — normal return, early return, exception — runs the
release. Ownership is tied to an object's lifetime rather than to a call site.
*In the code:* the constructor allocates `data_`, `~ByteBuffer()` frees it.

### new[] and delete[]
Array `new` returns memory for `size` elements and must be released with array
`delete`, which also runs each element's destructor. Calling plain `delete` on an
array-allocated pointer is undefined behaviour.
*In the code:* `new std::byte[size]{}` paired with `delete[] data_`.

### Shallow versus deep copy
A shallow copy duplicates the pointer, not the array, so two objects believe they
own one allocation and the second destructor frees freed memory. A deep copy
allocates its own array and copies the bytes.
*In the code:* copying is deleted here precisely to prevent the shallow case; the
deep copy arrives in stage 04.

### Deleted functions
`= delete` removes a special member from overload resolution and makes any use a
compile-time error. That turns a design rule ("do not copy this") into a
diagnostic instead of a comment.
*In the code:* `ByteBuffer(const ByteBuffer&) = delete` and the matching
assignment, plus `static_assert(!std::is_copy_constructible_v<ByteBuffer>)`.

### Preconditions
`operator[]` promises nothing when the index is out of range; the precondition
`index < size()` is the caller's responsibility. Unlike `at()`, it trades safety
for speed.
*In the code:* `std::byte& operator[](std::size_t index) { return data_[index]; }`.

## Questions to address

Legend: `easy` — definition-level recall; `medium` — needs reading `stage03.cpp`;
`hard` — needs reasoning about lifetimes or undefined behaviour.

**S03-Q01** — difficulty: `easy` — requirement: The buffer owns a byte array
Why does a zero-size `ByteBuffer` store `nullptr` instead of calling `new
std::byte[0]`?
<details><summary>Expected answer</summary>
`new std::byte[0]` still returns a unique non-null pointer that must be freed, so
the empty case would allocate for nothing. Storing `nullptr` avoids the allocation,
and `delete[] nullptr` is well-defined and does nothing.
</details>

**S03-Q02** — difficulty: `medium` — requirement: The buffer owns a byte array
What happens to the allocated array when a `ByteBuffer` is destroyed, and what
runs if the destructor is never reached because of an exception?
<details><summary>Expected answer</summary>
`~ByteBuffer()` calls `delete[] data_`, releasing the array. If an exception
unwinds through a scope holding the buffer, the destructor still runs during
unwinding, which is the whole point of RAII; the array is not leaked.
</details>

**S03-Q03** — difficulty: `medium` — requirement: Copying is deleted
What exactly does the compiler report for `ByteBuffer copy = buffer;`, and why is
deleting the operations better than leaving them out?
<details><summary>Expected answer</summary>
The copy constructor is selected but deleted, so the program is ill-formed:
"use of deleted function 'ByteBuffer(const ByteBuffer&)'". Leaving the members
undeclared would let the compiler generate a shallow copy that duplicates the
pointer and double-frees; `= delete` keeps the intent explicit and the error at
compile time.
</details>

**S03-Q04** — difficulty: `hard` — requirement: Copying is deleted
If the deleted copies did not exist and two objects shared `data_`, what would
the second destructor do, and why is that undefined behaviour rather than a
leak?
<details><summary>Expected answer</summary>
The first destructor frees the array; the second calls `delete[]` on the same
address, which is a double free. The allocator's metadata is already invalid, so
the behaviour is undefined — it may abort, corrupt the heap, or appear to work.
</details>

**S03-Q05** — difficulty: `medium` — requirement: Elements are addressable by index
What is the precondition of `operator[]`, and what would you change to make an
out-of-range index detectable?
<details><summary>Expected answer</summary>
The precondition is `index < size()`; violating it reads or writes outside the
array, which is undefined behaviour. Replacing it with a checked accessor
(`bytes_.at(index)` in stage 06, or an explicit check plus throw here) makes the
violation a detectable error instead.
</details>

**S03-Q06** — difficulty: `easy` — requirement: The stage reports the owned size
Why does the program print `owned bytes: 4` and not the number of bytes
allocated for the object itself?
<details><summary>Expected answer</summary>
`size()` reports the owned payload, which is the array length passed to the
constructor. The object's own footprint (pointer plus size) is separate metadata
and is not what the buffer represents.
</details>

## References

- C++20 [basic.stc] — storage duration; [expr.new] and [expr.delete] — array new
  and delete; [class.copy.ctor] — deleted copy operations;
  [dcl.fct.def.delete] — deleted definitions; [expr.sub] — subscripting.
- cppreference: [RAII](https://en.cppreference.com/w/cpp/language/raii),
  [new expression](https://en.cppreference.com/w/cpp/language/new),
  [delete expression](https://en.cppreference.com/w/cpp/language/delete),
  [copy constructor](https://en.cppreference.com/w/cpp/language/copy_constructor),
  [deleted functions](https://en.cppreference.com/w/cpp/language/function#Deleted_functions),
  [operator subscript](https://en.cppreference.com/w/cpp/language/operator_member_access#Built-in_subscript_operator).
- Clause note: [basic.life] states that copying a pointer does not create a
  second owned object, which is the normative reason the deleted copy is required
  rather than optional.
