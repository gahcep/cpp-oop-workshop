# Stage 09 — Concepts, templates and a storage policy

## Goal

Generalise the value type: the element type and the storage become template
parameters, a concept enforces the storage contract, and the same interface works
with a compile-time `std::array` and a runtime `std::vector`.

## Relevant C++ concepts

### Templates
A class template is a recipe instantiated per argument list; each instantiation is
a distinct type with no runtime overhead.
*In the code:* `template<class T, class Storage> class BasicBuffer`.

### Concepts and requires-clauses
A concept names a set of requirements on template arguments and makes them part of
overload resolution. `requires ContiguousStorage<Storage, T>` rejects storage
types that do not provide the required interface instead of producing pages of
template errors.
*In the code:* the `ContiguousStorage` concept and the constrained template head.

### Forwarding references
`Args&&...` in a deduced context is a forwarding reference: it binds to both
lvalues and rvalues, and `std::forward` restores the original value category when
passing arguments on.
*In the code:* `explicit constexpr BasicBuffer(Args&&... args)`.

### Conditional noexcept
`noexcept(expression)` makes the exception specification depend on the arguments'
properties. Here the constructor is `noexcept` exactly when constructing the
storage is.
*In the code:* `noexcept(std::is_nothrow_constructible_v<Storage, Args...>)`.

### constexpr
A `constexpr` function may be evaluated at compile time, but is not required to
be: it also runs at runtime. That is why the same accessors serve constant
evaluation and ordinary use.
*In the code:* `constexpr bool fixed_buffer_works()` and `constexpr size()`.

### Storage policy
Moving the storage choice into a template parameter is policy-based design: the
container defines behaviour, the policy defines representation.
*In the code:* `std::array<std::byte, 4>` versus `std::vector<std::byte>`.

## Questions to address

Legend: `easy` — definition-level recall; `medium` — needs reading `stage09.cpp`;
`hard` — needs reasoning about constraints, forwarding or constant evaluation.

**S09-Q01** — difficulty: `medium` — requirement: The storage concept checks the interface
What exactly does `ContiguousStorage` require, and why does it not prove
contiguity?
<details><summary>Expected answer</summary>
It requires `storage.data()` to yield `T*`, `immutable.data()` to yield
`const T*`, and `immutable.size()` to convert to `std::size_t`. It checks
signatures only; contiguity is a semantic promise the storage type makes and the
concept cannot verify.
</details>

**S09-Q02** — difficulty: `hard` — requirement: The storage concept checks the interface
What happens if you instantiate `BasicBuffer<std::byte, std::map<int, int>>`, and
at which point does it fail?
<details><summary>Expected answer</summary>
The constraint `ContiguousStorage<Storage, T>` is not satisfied because `std::map`
has no `data()` member. Compilation fails at the template head, before the body is
instantiated, with a "constraints not satisfied" diagnostic rather than deep errors
inside the class.
</details>

**S09-Q03** — difficulty: `medium` — requirement: BasicBuffer is constrained and forwards construction
Why does the constructor use `std::forward` instead of passing `args` by value, and
why does `std::constructible_from` appear in the requires-clause?
<details><summary>Expected answer</summary>
`std::forward` preserves each argument's value category so the storage constructor
sees the same lvalue/rvalue it was given. `std::constructible_from` keeps the
constructor out of overload resolution when the storage cannot be built from those
arguments, which turns a hard error into a substitution failure.
</details>

**S09-Q04** — difficulty: `medium` — requirement: Accessors are constexpr on lvalues
Why is `operator[]` ref-qualified with `&`, and what does that prevent?
<details><summary>Expected answer</summary>
It is callable only on lvalues, returning `T&` into storage that lives in the object.
On a temporary the reference would dangle once the full expression ends, so the
qualifier removes that overload from the candidate set.
</details>

**S09-Q05** — difficulty: `hard` — requirement: Fixed and dynamic storage share one interface
Why does `BasicBuffer<std::byte, std::array<std::byte, 4>>` work in a
`static_assert`, while the vector version cannot?
<details><summary>Expected answer</summary>
`std::array` is an aggregate whose size is part of its type and whose operations are
`constexpr`, so the whole construction and access chain is a constant expression.
`std::vector` needs a runtime allocator and its constructor is not `constexpr` in
C++20, so it can only be used at runtime.
</details>

**S09-Q06** — difficulty: `easy` — requirement: The stage reports the shared interface
What does the final line claim, and what evidence in the stage shows both halves?
<details><summary>Expected answer</summary>
`same interface: fixed storage at compile time, vector at runtime` — the
`static_assert(fixed_buffer_works())` proves the compile-time half with
`std::array`, and the `dynamic(8u)` buffer proves the runtime half with
`std::vector`.
</details>

## References

- C++20 [temp] — templates; [temp.constr] — constraints and concepts;
  [temp.deduct.call] — forwarding references; [dcl.constexpr] — `constexpr`;
  [except.spec] — conditional `noexcept`; [container.requirements] — container
  interface.
- cppreference: [templates](https://en.cppreference.com/w/cpp/language/templates),
  [constraints and concepts](https://en.cppreference.com/w/cpp/language/constraints),
  [forwarding references](https://en.cppreference.com/w/cpp/language/reference#Forwarding_references),
  [constexpr](https://en.cppreference.com/w/cpp/language/constexpr),
  [noexcept specifier](https://en.cppreference.com/w/cpp/language/noexcept_spec),
  [std::array](https://en.cppreference.com/w/cpp/container/array).
- Paper: P0898R3 "Standard library concepts" defines the concept vocabulary
  (`same_as`, `convertible_to`, `constructible_from`) this stage builds on.
