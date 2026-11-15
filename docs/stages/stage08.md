# Stage 08 — Virtual diamond, cross-casting and ABI

## Goal

Observe what multiple inheritance and virtual bases actually cost: one shared
`BufferIdentity` subobject, base pointers that may differ from the object address,
a cross-cast, and the vtables, VTT and thunks an ABI generates for it.

## Relevant C++ concepts

### Virtual inheritance and the diamond
`Readable` and `Writable` both derive virtually from `BufferIdentity`, so a
`ByteBuffer` contains one shared identity subobject instead of two. Without
`virtual`, the two paths would create two copies and make `identity` ambiguous.
*In the code:* `struct Readable : virtual BufferIdentity` and the same for
`Writable`.

### dynamic_cast and cross-casts
`dynamic_cast` performs a checked runtime conversion. A cross-cast goes sideways
between two base subobjects of the same complete object —
`dynamic_cast<Writable*>(reader)` — and succeeds only because the runtime type
really is `ByteBuffer`.
*In the code:* the cross-cast assertion in `main()`.

### RTTI
Run-time type information records the dynamic type of a polymorphic object, which
is what `dynamic_cast` consults and what `typeid(*reader).name()` prints. With the
Itanium ABI the name is mangled (`10ByteBuffer`).
*In the code:* the final printed RTTI line.

### vtables, VTT and thunks
A virtual table holds pointers to the virtual functions; a virtual table group
(VTT) orders construction of virtual bases; a thunk adjusts `this` before jumping
to an implementation. These are ABI artifacts, not language concepts, and they are
what the `nm` and `otool`/`objdump` exercises reveal.
*In the code:* `ByteBuffer`'s out-of-line destructor keeps the tables in one
translation unit and gives `nm` something to list.

### this-pointer adjustment
Because `Writable` and `Readable` subobjects can live at different offsets, calling
a `Writable` member through a `Readable*` first requires correcting `this` by that
offset. The pointer values printed in `main()` show the difference.
*In the code:* the printed `readable` and `writable` addresses.

## Questions to address

Legend: `easy` — definition-level recall; `medium` — needs reading `stage08.cpp`
or the symbols; `hard` — needs reasoning about ABI or cast semantics.

**S08-Q01** — difficulty: `easy` — requirement: BufferIdentity is a shared virtual base
What changes if `Readable` and `Writable` derive non-virtually from
`BufferIdentity`?
<details><summary>Expected answer</summary>
`ByteBuffer` would contain two `BufferIdentity` subobjects, so converting it to
`BufferIdentity*` would be ambiguous and `identity == static_cast<BufferIdentity*>(writer)`
could not hold. The virtual base keeps one identity shared by both paths.
</details>

**S08-Q02** — difficulty: `medium` — requirement: ByteBuffer implements both interfaces
Why is the destructor declared in the class and defined out of line?
<details><summary>Expected answer</summary>
It keeps the class declaration readable and produces a single definition in one
translation unit — which is also where the vtable, VTT and thunks are emitted, so
`nm -C build/stage08` can list them. An inline destructor would be emitted wherever
it is used, spread across objects.
</details>

**S08-Q03** — difficulty: `hard` — requirement: Cross-casts resolve to the same subobjects
Why does `dynamic_cast<Writable*>(reader)` succeed and equal `writer`, when
`reader` is statically a `Readable*`?
<details><summary>Expected answer</summary>
Both pointers refer to subobjects of the same complete `ByteBuffer` object. The
cast asks the RTTI whether that complete object has a `Writable` base and, if so,
returns the adjusted subobject address; since both were taken from the same
object, the result is exactly `writer`.
</details>

**S08-Q04** — difficulty: `hard` — requirement: Base and object addresses are observable
Why can the printed `readable`, `writable` and `identity` addresses differ, and
what does `dynamic_cast<void*>(writer)` return instead?
<details><summary>Expected answer</summary>
Each base subobject has its own offset inside the complete object, so their
addresses may differ — here `readable` equals the object address and `writable` is
8 bytes further. `dynamic_cast<void*>` always returns the address of the complete
object, so it equals `static_cast<void*>(&object)`.
</details>

**S08-Q05** — difficulty: `medium` — requirement: Dispatch stays type-erased
Why is `dispatch(const Readable&)` unable to inline the call to `ByteBuffer::size()`
at `-O0`, and how is that visible in the disassembly?
<details><summary>Expected answer</summary>
The parameter type is `Readable&`, so the call is resolved through the vtable at
runtime; at `-O0` the compiler emits an indirect call through the virtual table
slot. The disassembly shows the load of the vtable pointer and the call through an
offset instead of a direct call to `ByteBuffer::size()`.
</details>

**S08-Q06** — difficulty: `easy` — requirement: The stage reports its C++23 features
What does `typeid(*reader).name()` print here, and why is the name mangled?
<details><summary>Expected answer</summary>
`10ByteBuffer` on this platform: the Itanium C++ ABI prefixes the length of the
identifier (10) to the class name. The name is ABI-specific and is not required to
be human-readable.
</details>

## References

- C++20 [class.mi] — multiple and virtual inheritance; [expr.dynamic.cast] —
  `dynamic_cast` and cross-casts; [expr.typeid] — `typeid`; [class.virtual] —
  virtual functions; [basic.life] — subobject lifetimes.
- cppreference: [virtual inheritance](https://en.cppreference.com/w/cpp/language/derived_class#Virtual_base_classes),
  [dynamic_cast](https://en.cppreference.com/w/cpp/language/dynamic_cast),
  [typeid](https://en.cppreference.com/w/cpp/language/typeid),
  [RTTI](https://en.cppreference.com/w/cpp/language/typeid),
  [vtable](https://en.cppreference.com/w/cpp/language/virtual_function).
- ABI: Itanium C++ ABI specification, sections on construction vtables, VTT and
  thunks — the normative description of what `nm` shows; GCC/Clang implement it.
