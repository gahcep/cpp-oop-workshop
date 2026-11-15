# Stage 02 — Constructors, explicit conversion and initialization order

## Goal

Move the size validation out of a setter and into construction: an invalid size
now means no object at all. The stage also makes the initialization order visible,
so you can predict which members exist when a constructor throws.

## Relevant C++ concepts

### Constructor delegation
A constructor can call another constructor of the same class in its mem-initializer
list. `ByteBuffer() : ByteBuffer(0)` reuses the validating path instead of
duplicating it, and the target constructor completes before the delegating body
runs.
*In the code:* `ByteBuffer() : ByteBuffer(0) {}`.

### explicit constructors
`explicit` removes a converting constructor from copy-initialization and from
implicit conversions, while direct-initialization still works. It stops
`ByteBuffer b = 16;` from silently becoming a buffer.
*In the code:* `explicit ByteBuffer(std::size_t count)`, plus
`static_assert(!std::is_convertible_v<std::size_t, ByteBuffer>)`.

### Member initialization order
Members are constructed in declaration order, not in the order written in the
mem-initializer list, and destroyed in reverse. A member declared later cannot
safely be read while initializing an earlier one.
*In the code:* `Trace first_`, `Trace second_` print `+`/`-` in exactly that
order.

### Exceptions from a constructor
If an initializer or the constructor body throws, the object never exists. Members
already constructed are destroyed, the constructor body is skipped, and the
exception propagates to the caller.
*In the code:* `checked(4097)` throws `std::invalid_argument` from the
mem-initializer list.

### Unwinding of constructed members
The destruction of partially constructed objects is automatic and ordered: only
fully constructed members are destroyed, in reverse declaration order. That is
why the two `Trace` destructors run before the handler prints `caught:`.
*In the code:* the `try` block around `ByteBuffer invalid{4097}`.

## Questions to address

Legend: `easy` — definition-level recall; `medium` — needs reading `stage02.cpp`;
`hard` — needs reasoning about order or exception unwinding.

**S02-Q01** — difficulty: `easy` — requirement: The default constructor delegates to size zero
What work is avoided by `ByteBuffer() : ByteBuffer(0) {}` compared with writing a
separate default constructor?
<details><summary>Expected answer</summary>
The delegated call reuses the single validating path, so the 4096 rule and the
`count_` initialization are written once. A separate default constructor would
duplicate initialization logic and could drift from the checked one.
</details>

**S02-Q02** — difficulty: `medium` — requirement: The size constructor is explicit and validated
Why does `ByteBuffer sized{16}` compile while `ByteBuffer b = 16;` does not?
<details><summary>Expected answer</summary>
Braced direct-initialization is allowed to call an `explicit` constructor.
Copy-initialization (`= 16`) would need an implicit conversion from `std::size_t`
to `ByteBuffer`, which `explicit` forbids — exactly what
`static_assert(!std::is_convertible_v<std::size_t, ByteBuffer>)` records.
</details>

**S02-Q03** — difficulty: `medium` — requirement: The size constructor is explicit and validated
Where does the `std::invalid_argument` come from in the failing case, and why is
throwing better than accepting the value and clamping it?
<details><summary>Expected answer</summary>
`checked()` is called from the mem-initializer list, before the constructor body,
and throws for 4097. Throwing makes "no buffer exists" the only outcome for an
invalid size; clamping would hide the caller's bug and produce a buffer with a
different size than requested.
</details>

**S02-Q04** — difficulty: `hard` — requirement: Members are constructed and destroyed in declaration order
Predict the exact order of `+`/`-` lines for two valid buffers created in one
scope, and explain where the constructor body prints relative to the members.
<details><summary>Expected answer</summary>
`+ first member`, `+ second member`, `constructor body: n` for the first buffer,
then the same three lines for the second, then destruction in reverse:
`- second member`, `- first member` for the second buffer, then for the first.
Bodies run only after every member is constructed.
</details>

**S02-Q05** — difficulty: `hard` — requirement: Failed construction destroys only constructed members
When `ByteBuffer invalid{4097}` throws, why do the `Trace` destructors run but no
`constructor body` line is printed?
<details><summary>Expected answer</summary>
Members are initialized before the body executes, so both `Trace` objects are fully
constructed by the time `checked()` throws. The throw unwinds them in reverse order,
and the body is never entered because it runs after all member initializers
succeed.
</details>

**S02-Q06** — difficulty: `medium` — requirement: The stage reports each construction attempt
How many `constructor body` lines should the run print, and why is the rejected
attempt not one of them?
<details><summary>Expected answer</summary>
Two: one for the default-constructed buffer (delegated size 0) and one for size 16.
The 4097 attempt never reaches the body, so it contributes only the `caught:
byte count > 4096` line.
</details>

## References

- C++20 [class.ctor] — constructors and delegating constructors; [dcl.init]
  — direct versus copy initialization; [class.base.init] — member initialization
  order; [except.ctor] — unwinding of constructed subobjects.
- cppreference: [constructors and member initializer lists](https://en.cppreference.com/w/cpp/language/constructor),
  [delegating constructor](https://en.cppreference.com/w/cpp/language/constructor#Delegating_constructor),
  [explicit specifier](https://en.cppreference.com/w/cpp/language/explicit),
  [copy initialization](https://en.cppreference.com/w/cpp/language/copy_initialization),
  [throw expression](https://en.cppreference.com/w/cpp/language/throw),
  [destructors](https://en.cppreference.com/w/cpp/language/destructor).
- Clause note: [class.base.init] fixes the declaration-order rule, and
  [except.ctor] defines the unwinding of partially constructed objects; both are
  normative sources for this stage.
