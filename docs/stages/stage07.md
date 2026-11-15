# Stage 07 — Abstract interface, polymorphism and clone

## Goal

Separate "what a buffer can do" from "who owns the bytes". An abstract interface
serves both an owning implementation and one that borrows external memory, and
`clone()` always returns an owning snapshot.

## Relevant C++ concepts

### Abstract interfaces
A class with at least one pure virtual function is abstract and cannot be
instantiated; it defines a contract that concrete types implement.
*In the code:* `IBuffer` with `bytes()` and `clone()` pure virtual.

### Virtual destructors
Deleting a derived object through a base pointer requires a virtual destructor;
without it the behaviour is undefined because the derived destructor never runs.
*In the code:* `virtual ~IBuffer() = default;`.

### override and final
`override` asks the compiler to check that the function really overrides a base
member; `final` forbids further overrides and can enable devirtualization.
*In the code:* `MemoryBuffer` and `BorrowedBuffer` are `final` and mark both
members `override`.

### Owning versus borrowed storage
The same interface can be implemented by a type that owns a copy and by one that
only points at somebody else's memory. Callers see the same `bytes()`; the
difference is who is responsible for the lifetime.
*In the code:* `MemoryBuffer` stores a vector, `BorrowedBuffer` stores a span.

### The clone idiom
`clone()` returns `std::unique_ptr<IBuffer>` allocated by the concrete type, which
is how polymorphism replaces copy construction: the caller gets a deep copy whose
type follows the dynamic type of the source.
*In the code:* both implementations return `std::make_unique<MemoryBuffer>(...)`.

### unique_ptr ownership
`std::unique_ptr` expresses exclusive ownership and calls the virtual destructor
through the base pointer, so a `unique_ptr<IBuffer>` can be the only handle to a
concrete buffer.
*In the code:* `std::unique_ptr<IBuffer> buffer` in `main()`.

## Questions to address

Legend: `easy` — definition-level recall; `medium` — needs reading `stage07.cpp`;
`hard` — needs reasoning about dispatch, ownership or object slicing.

**S07-Q01** — difficulty: `easy` — requirement: IBuffer is an abstract cloning interface
Why can `IBuffer` not be instantiated, and why is its default constructor protected
instead of public?
<details><summary>Expected answer</summary>
It has pure virtual functions (`bytes()` and `clone()`), which makes it abstract.
The protected default constructor lets derived classes initialize the base while
preventing anyone else from creating an `IBuffer` directly.
</details>

**S07-Q02** — difficulty: `medium` — requirement: IBuffer is an abstract cloning interface
What would go wrong if `~IBuffer` were not virtual, given the `unique_ptr<IBuffer>`
in `main()`?
<details><summary>Expected answer</summary>
Deleting through the base pointer would call only `~IBuffer`, so the concrete
destructor — and the vector inside `MemoryBuffer` — would never run. That is
undefined behaviour; the virtual destructor is what makes the delete well-defined.
</details>

**S07-Q03** — difficulty: `medium` — requirement: Two implementations cover owning and borrowed storage
What is the difference between what `MemoryBuffer` and `BorrowedBuffer` store, and
how does that show through `bytes()`?
<details><summary>Expected answer</summary>
`MemoryBuffer` copies the input span into an owned vector, so its span refers to
its own storage. `BorrowedBuffer` stores the input span itself, so its span refers
to the caller's array and reflects changes made to that array.
</details>

**S07-Q04** — difficulty: `hard` — requirement: clone always returns an owning snapshot
Why does `BorrowedBuffer::clone()` create a `MemoryBuffer` rather than another
`BorrowedBuffer`?
<details><summary>Expected answer</summary>
The clone contract is "an owning snapshot of the bytes at this moment". Returning
another borrowed view would keep the dependency on external memory and would not
preserve the value if the source changed or died. `MemoryBuffer` copies the bytes,
so the snapshot stays valid independently.
</details>

**S07-Q05** — difficulty: `hard` — requirement: clone always returns an owning snapshot
After `raw[0] = std::byte{7}`, why does `buffer->bytes()[0]` see 7 while
`snapshot->bytes()[0]` still sees 42?
<details><summary>Expected answer</summary>
`buffer` is a `BorrowedBuffer` whose span points into `raw`, so the change is
visible through the view. `snapshot` was produced by `clone()` as a `MemoryBuffer`
that copied the byte 42 before the change, so it is unaffected.
</details>

**S07-Q06** — difficulty: `easy` — requirement: The stage reports the dispatch outcome
What does the final line claim, and which two objects demonstrate it?
<details><summary>Expected answer</summary>
`virtual dispatch: borrowed view and owning snapshot` — the `BorrowedBuffer` behind
the `unique_ptr<IBuffer>` shows the live external byte, and its cloned
`MemoryBuffer` shows the captured value.
</details>

## References

- C++20 [class.virtual] — virtual functions and virtual destructors;
  [class.abstract] — abstract classes; [expr.dynamic.cast] — RTTI-based casting;
  [smartptr.unique] — `std::unique_ptr`; [expr.new] — allocation in `clone()`.
- cppreference: [abstract class](https://en.cppreference.com/w/cpp/language/abstract_class),
  [virtual function](https://en.cppreference.com/w/cpp/language/virtual),
  [destructor](https://en.cppreference.com/w/cpp/language/destructor#Virtual_destructors),
  [override specifier](https://en.cppreference.com/w/cpp/language/override),
  [std::unique_ptr](https://en.cppreference.com/w/cpp/memory/unique_ptr),
  [object slicing](https://en.cppreference.com/w/cpp/language/object#Slicing).
- Clause note: [class.copy.ctor] explains why copying through a base reference
  slices; `clone()` is the standard workaround the interface encodes.
