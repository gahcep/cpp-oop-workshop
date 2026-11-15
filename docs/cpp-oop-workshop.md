# C++ workshop: writing `ByteBuffer` step by step

At the start `ByteBuffer` is two fields and a few methods. Then it gains its own
storage, learns to copy and move, and finally we hand ownership to the standard
library. At the end we examine virtual calls and the ABI, generalise the storage
with templates and add a C++23 factory.

**How to work.** Start with the minimal example below. In every stage make one
change at a time: predict the result, build, run and compare what you observe with
what you expected. The full listing after the steps is a working reference version.
If you keep a single `byte_buffer.cpp`, replace its entire contents when you move
to the reference version: every listing has its own `main()`. If you keep separate
files, use the names `stage01.cpp`–`stage10.cpp`. Stages 7–8 are separate
polymorphism experiments; stage 9 returns to the value model from stage 6.

The `make` commands assume you are in `/Users/user/Mentorship/cpp-oop-workshop`
and use the `Makefile` from the kit. For a single file on macOS the following is
enough:

```bash
clang++ -std=c++20 -O0 -g -Wall -Wextra -Wpedantic byte_buffer.cpp -o byte_buffer
./byte_buffer
```

In stage 10, replace `-std=c++20` with `-std=c++23`. For the lab checks do not set
`-DNDEBUG`: it disables `assert`.

## Minimal entry point

Save this code as `byte_buffer.cpp` and run it with the command above. The fields
are public for now, so you can create an object with two values straight away and
compare the size of the object with the size of its fields. Then move on to stage 1.

<!-- source: starter.cpp -->
```cpp
#include <cstddef>
#include <cstdint>
#include <iostream>

class ByteBuffer {
public:
    std::uint8_t identifier{};
    std::size_t byte_count{};
};

int main() {
    ByteBuffer buffer{7, 100};
    std::cout << "bytes=" << buffer.byte_count
              << ", object size=" << sizeof(buffer) << '\n';
}
```

## Stage 01. A simple class and its representation

**Goal.** Start with two fields and print `sizeof`. For now `ByteBuffer` describes
data; it has no memory for a payload.

**What to add, step by step:**

1. Declare `BufferRecord` with public fields and create it as `BufferRecord{7, 100}`.
   Then use the same field types in `class ByteBuffer` with private state.
2. Initialize the fields through `{}`. Add `byte_count() const`, a shared
   `static constexpr` limit and `set_byte_count()`: a number above the limit must be
   rejected without changing the previous value.
3. Add two `identifier()` overloads, for an ordinary and a `const` object. Keep
   access to `count_` behind a checking method. Explain why the same mutable access
   to `count_` would break the invariant.
4. In `main()` check the invariant. Then print the size, the alignment and the field
   addresses, add `static_assert`s for the type properties and move the definition of
   `byte_count()` out of the class for symbol analysis.

**Run:** `make CXX=clang++ run-01`

**Expected result.** After accepting `100` and rejecting `4097` the size stays
`100`. In a typical 64-bit configuration `sizeof(ByteBuffer) == 16`, the alignment
is `8` and the counter's offset is `8`; check the result on your machine.

**For discussion.** Swap the field order and predict where the padding goes. Why is
`BufferRecord` an aggregate while `ByteBuffer` can still be standard-layout and
trivially copyable?

**Full example: `stage01.cpp`**

<!-- source: stage01.cpp -->
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <iostream>
#include <type_traits>

struct BufferRecord {
    std::uint8_t id{};
    std::size_t count{};
};

class ByteBuffer {
public:
    static constexpr std::size_t limit = 4096;
    std::size_t byte_count() const;
    std::uint8_t& identifier() { return id_; }
    const std::uint8_t& identifier() const { return id_; }

    bool set_byte_count(std::size_t count) {
        if (count > limit) return false;
        count_ = count;
        return true;
    }

    void print_addresses() const {
        std::cout << "object=" << static_cast<const void*>(this)
                  << " id=" << static_cast<const void*>(&id_)
                  << " count=" << static_cast<const void*>(&count_) << '\n';
    }

private:
    std::uint8_t id_{};
    std::size_t count_{};
};

// Out-of-line definition gives nm a symbol to inspect.
std::size_t ByteBuffer::byte_count() const { return count_; }

static_assert(std::is_aggregate_v<BufferRecord>);
static_assert(!std::is_aggregate_v<ByteBuffer>);
static_assert(std::is_standard_layout_v<ByteBuffer>);
static_assert(std::is_trivially_copyable_v<ByteBuffer>);
static_assert(!std::is_trivially_default_constructible_v<ByteBuffer>);

int main() {
    ByteBuffer buffer;
    assert(buffer.byte_count() == 0);
    const bool accepted = buffer.set_byte_count(100);
    const bool rejected = !buffer.set_byte_count(4097);
    assert(accepted && rejected && buffer.byte_count() == 100);
    buffer.identifier() = 7;
    const ByteBuffer& observer = buffer;
    assert(observer.identifier() == 7);
    std::cout << "size=" << sizeof(ByteBuffer) << " alignment="
              << alignof(ByteBuffer) << '\n';
    buffer.print_addresses();
}
```

## Stage 02. Constructors, explicit and initialization order

**Goal.** Move the initial byte-count check into a constructor. An invalid
parameter now means the object is never created.

**What to add, step by step:**

1. Add `explicit ByteBuffer(std::size_t)` and initialize `count_` in the
   mem-initializer list through the checking function.
2. Add a constructor without arguments that delegates to the size constructor with
   `0`. Compare direct and copy initialization.
3. Temporarily add two `Trace` fields that print messages on creation and
   destruction. Create two valid objects in a block, then try to create an object
   with size `4097`.

**Run:** `make CXX=clang++ run-02`

**Expected result.** `Trace` fields are created in declaration order and destroyed
in reverse. If the size check throws, both already constructed `Trace` objects are
destroyed and the constructor body of the buffer never runs.

**For discussion.** Why is `ByteBuffer b{16};` allowed while `ByteBuffer b = 16;` is
not? Which subobjects exist by the time of the error, and why?

**Full example: `stage02.cpp`**

<!-- source: stage02.cpp -->
```cpp
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <iostream>
#include <stdexcept>
#include <type_traits>

struct Trace {
    const char* label;
    explicit Trace(const char* name) : label(name) { std::cout << "+ " << label << '\n'; }
    ~Trace() { std::cout << "- " << label << '\n'; }
};

class ByteBuffer {
public:
    ByteBuffer() : ByteBuffer(0) {}
    explicit ByteBuffer(std::size_t count) : count_(checked(count)) {
        std::cout << "constructor body: " << count_ << '\n';
    }
    std::size_t byte_count() const { return count_; }
    std::uint8_t identifier() const { return id_; }

private:
    static std::size_t checked(std::size_t count) {
        if (count > 4096) throw std::invalid_argument("byte count > 4096");
        return count;
    }
    Trace first_{"first member"};
    Trace second_{"second member"};
    std::uint8_t id_{};
    std::size_t count_{};
};

static_assert(std::is_constructible_v<ByteBuffer, std::size_t>);
static_assert(!std::is_convertible_v<std::size_t, ByteBuffer>);

int main() {
    {
        ByteBuffer empty;
        ByteBuffer sized{16};
        assert(empty.byte_count() == 0 && sized.byte_count() == 16);
        assert(sized.identifier() == 0);
    }
    try {
        ByteBuffer invalid{4097};
        return 1;
    } catch (const std::invalid_argument& error) {
        std::cout << "caught: " << error.what() << '\n';
    }
}
```

## Stage 03. Memory ownership and RAII

**Goal.** Replace the descriptor with a buffer that really owns bytes. From this
stage on the identifier and the teaching 4096 limit are unnecessary: the focus
shifts to ownership.

**What to add, step by step:**

1. Add `size_` and `data_`. For a non-zero size allocate a `std::byte[]` array; for
   zero keep the pointer `nullptr`.
2. Release the array in the destructor with `delete[]`. Delete the copy constructor
   and copy assignment until deep copying is defined.
3. Add minimal indexed access. State its precondition: the index is smaller than the
   size. In `main()` write a byte and read it back.

**Run:** `make CXX=clang++ run-03`

**Expected result.** A four-byte buffer keeps the written value; an empty buffer
allocates no array. Copying does not compile.

**For discussion.** Draw two objects after a hypothetical copy of the `data_` field.
Which address would end up in both objects, and what would happen when they are
destroyed?

**Full example: `stage03.cpp`**

<!-- source: stage03.cpp -->
```cpp
#include <cassert>
#include <cstddef>
#include <iostream>
#include <type_traits>

class ByteBuffer {
public:
    explicit ByteBuffer(std::size_t size)
        : size_(size), data_(size ? new std::byte[size]{} : nullptr) {}

    ~ByteBuffer() { delete[] data_; }

    ByteBuffer(const ByteBuffer&) = delete;
    ByteBuffer& operator=(const ByteBuffer&) = delete;

    std::size_t size() const { return size_; }
    std::byte& operator[](std::size_t index) { return data_[index]; }

private:
    std::size_t size_;
    std::byte* data_;
};

static_assert(!std::is_copy_constructible_v<ByteBuffer>);

int main() {
    ByteBuffer empty{0};
    ByteBuffer buffer{4};
    buffer[0] = std::byte{42};
    assert(empty.size() == 0 && buffer[0] == std::byte{42});
    std::cout << "owned bytes: " << buffer.size() << '\n';
    // Exercise: predict what a generated shallow copy would do before enabling it.
}
```

## Stage 04. Deep copying and the exception guarantee

**Goal.** Allow copying: each object must own a separate array.

**What to add, step by step:**

1. Add a copy constructor: allocate a new array of the same size and copy the bytes.
   Keep the destructor from stage 3.
2. Add `swap() noexcept`, which exchanges the size and the pointer. For copy
   assignment create a temporary copy first, then exchange its state with the target.
3. In the teaching allocation function add a one-shot controlled failure
   `std::bad_alloc`. Check the independence of the copies, a successful assignment
   and the state of the target on failure.

**Run:** `make CXX=clang++ run-04`

**Expected result.** If the source contains `7` and the target `9`, after a failed
assignment the target still contains `9`. After a successful assignment it contains
`7`.

**For discussion.** On which line does the operation change the target object? Who
frees the target's old array after a successful exchange?

**Full example: `stage04.cpp`**

<!-- source: stage04.cpp -->
```cpp
#include <algorithm>
#include <cassert>
#include <cstddef>
#include <iostream>
#include <new>
#include <utility>

class ByteBuffer {
public:
    // Deterministic fault injection for this single-threaded lab.
    static inline bool fail_next_allocation = false;

    explicit ByteBuffer(std::size_t size) : size_(size), data_(allocate(size)) {}
    ~ByteBuffer() { delete[] data_; }

    ByteBuffer(const ByteBuffer& other) : ByteBuffer(other.size_) {
        if (size_) std::copy_n(other.data_, size_, data_);
    }

    ByteBuffer& operator=(const ByteBuffer& other) {
        if (this != &other) {
            ByteBuffer temporary(other);
            swap(temporary);
        }
        return *this;
    }

    void swap(ByteBuffer& other) noexcept {
        std::swap(size_, other.size_);
        std::swap(data_, other.data_);
    }

    std::size_t size() const { return size_; }
    std::byte& operator[](std::size_t index) { return data_[index]; }

private:
    static std::byte* allocate(std::size_t size) {
        if (!size) return nullptr;
        if (std::exchange(fail_next_allocation, false)) throw std::bad_alloc{};
        return new std::byte[size]{};
    }
    std::size_t size_;
    std::byte* data_;
};

int main() {
    ByteBuffer source{4};
    source[0] = std::byte{7};
    ByteBuffer target = source;
    target[0] = std::byte{9};
    assert(source[0] == std::byte{7});

    ByteBuffer::fail_next_allocation = true;
    try {
        target = source;
        return 1;
    } catch (const std::bad_alloc&) {
        assert(target.size() == 4 && target[0] == std::byte{9});
        std::cout << "copy failed: target unchanged\n";
    }
    target = source;
    assert(target[0] == std::byte{7});
}
```

## Stage 05. Moves and the Rule of Five

**Goal.** Keep deep copying and add ownership transfer without allocating a new
array.

**What to add, step by step:**

1. Add a move constructor. Take the pointer and the size through `std::exchange` and
   put the source into the empty state.
2. Add move assignment: move the source into a temporary object and exchange state
   with it. Handle assigning an object to itself.
3. Mark both operations `noexcept` and check this with type traits. Compare the
   address of the allocated array before and after the transfer and try to grow a
   `std::vector<ByteBuffer>`.

**Run:** `make CXX=clang++ run-05`

**Expected result.** After a move the new owner holds the original address and the
old owner is empty. When the vector grows the contents are preserved; add tracing to
the copy and move constructors to observe which operation is chosen.

**For discussion.** What exactly does `std::move` do? What does the constructor
itself do? How does the observed behaviour of `vector::reserve` change if the move
constructor is allowed to throw?

**Full example: `stage05.cpp`**

<!-- source: stage05.cpp -->
```cpp
#include <algorithm>
#include <cassert>
#include <cstddef>
#include <iostream>
#include <type_traits>
#include <utility>
#include <vector>

class ByteBuffer {
public:
    explicit ByteBuffer(std::size_t size)
        : size_(size), data_(size ? new std::byte[size]{} : nullptr) {}
    ~ByteBuffer() { delete[] data_; }

    ByteBuffer(const ByteBuffer& other) : ByteBuffer(other.size_) {
        if (size_) std::copy_n(other.data_, size_, data_);
    }

    ByteBuffer& operator=(const ByteBuffer& other) {
        if (this != &other) {
            ByteBuffer copy(other);
            swap(copy);
        }
        return *this;
    }

    ByteBuffer(ByteBuffer&& other) noexcept
        : size_(std::exchange(other.size_, 0)),
          data_(std::exchange(other.data_, nullptr)) {}

    ByteBuffer& operator=(ByteBuffer&& other) noexcept {
        if (this != &other) {
            ByteBuffer incoming(std::move(other));
            swap(incoming);
        }
        return *this;
    }

    void swap(ByteBuffer& other) noexcept {
        std::swap(size_, other.size_);
        std::swap(data_, other.data_);
    }

    std::size_t size() const noexcept { return size_; }
    const std::byte* data() const noexcept { return data_; }

private:
    std::size_t size_;
    std::byte* data_;
};

static_assert(std::is_nothrow_move_constructible_v<ByteBuffer>);
static_assert(std::is_nothrow_move_assignable_v<ByteBuffer>);

int main() {
    ByteBuffer a{8};
    const auto* initial_storage = a.data();
    ByteBuffer b{std::move(a)};
    assert(a.size() == 0 && a.data() == nullptr);
    assert(b.data() == initial_storage);
    a = std::move(b);
    assert(b.size() == 0 && a.data() == initial_storage);

    std::vector<ByteBuffer> buffers;
    buffers.push_back(std::move(a));
    buffers.reserve(buffers.capacity() + 1);
    assert(buffers.front().size() == 8);
    std::cout << "moves preserve the allocation; moved-from buffer is empty\n";
}
```

## Stage 06. Rule of Zero and borrowed access

**Goal.** Replace manual ownership with `std::vector<std::byte>` and give clients a
`std::span` view.

**What to add, step by step:**

1. Delete the pointer, the separate size and all five hand-written operations. Store
   only a `std::vector<std::byte>` and derive the size from it.
2. Add a checked `at()`, `operator==` and `bytes()` overloads for mutable and const
   objects. Values are copied together with the vector; a `span` only refers to their
   storage.
3. Restrict references and views to lvalue objects. Declare the `const &&` overload
   with `= delete` and add a check that `bytes()` cannot be called on a temporary
   object.

**Run:** `make CXX=clang++ run-06`

**Expected result.** Changing a byte through a view of the copy does not change the
original. An attempt to get a `span` from a temporary buffer is rejected by the
compiler.

**For discussion.** When can a view become invalid even after a correct call on an
lvalue? What changes when the owner is destroyed or its storage is replaced?

**Full example: `stage06.cpp`**

<!-- source: stage06.cpp -->
```cpp
#include <cassert>
#include <cstddef>
#include <iostream>
#include <span>
#include <vector>

class ByteBuffer {
public:
    explicit ByteBuffer(std::size_t count) : bytes_(count) {}
    [[nodiscard]] std::size_t size() const noexcept { return bytes_.size(); }
    std::byte& at(std::size_t index) & { return bytes_.at(index); }
    const std::byte& at(std::size_t index) const & { return bytes_.at(index); }
    const std::byte& at(std::size_t) const && = delete;

    [[nodiscard]] std::span<std::byte> bytes() & noexcept { return bytes_; }
    [[nodiscard]] std::span<const std::byte> bytes() const & noexcept { return bytes_; }
    std::span<const std::byte> bytes() const && = delete;

    friend bool operator==(const ByteBuffer&, const ByteBuffer&) = default;

private:
    std::vector<std::byte> bytes_;
};

template<class T>
concept HasTemporaryView = requires { T{1}.bytes(); };

static_assert(!HasTemporaryView<ByteBuffer>);

int main() {
    ByteBuffer original{4};
    original.at(0) = std::byte{42};
    ByteBuffer copy = original;
    assert(copy == original);
    copy.bytes()[0] = std::byte{7};
    assert(copy != original);
    std::cout << "Rule of Zero: copy is independent; view borrows storage\n";
}
```

## Stage 07. Abstract interface and virtual calls

**Goal.** Open a separate experiment: a common interface for an owning buffer and a
view over external memory.

**What to add, step by step:**

1. Declare `IBuffer` with pure virtual `bytes()` and `clone()`, a public virtual
   destructor and a ban on ordinary copying.
2. Implement `MemoryBuffer` on a vector and `BorrowedBuffer` on a span. Use `override`
   to check the signatures and `final` for the concrete implementations.
3. Define the contract of `clone()`: the result always owns a snapshot of the bytes.
   Through `std::unique_ptr<IBuffer>` call `clone()` and change the original external
   memory.

**Run:** `make CXX=clang++ run-07`

**Expected result.** The borrowed buffer sees the new value `7`, while the owning
snapshot keeps the previous `42`. The external memory in the example outlives the
object that borrows it.

**For discussion.** Why can copying through `clone()` change the concrete type here?
Why is the interface destructor virtual when deleting through
`std::unique_ptr<IBuffer>`?

**Full example: `stage07.cpp`**

<!-- source: stage07.cpp -->
```cpp
#include <cassert>
#include <cstddef>
#include <iostream>
#include <memory>
#include <span>
#include <vector>

class IBuffer {
public:
    virtual ~IBuffer() = default;
    [[nodiscard]] virtual std::span<const std::byte> bytes() const noexcept = 0;
    [[nodiscard]] virtual std::unique_ptr<IBuffer> clone() const = 0;

    IBuffer(const IBuffer&) = delete;
    IBuffer& operator=(const IBuffer&) = delete;

protected:
    IBuffer() = default;
};

class MemoryBuffer final : public IBuffer {
public:
    explicit MemoryBuffer(std::span<const std::byte> source)
        : storage_(source.begin(), source.end()) {}

    std::span<const std::byte> bytes() const noexcept override { return storage_; }
    std::unique_ptr<IBuffer> clone() const override {
        return std::make_unique<MemoryBuffer>(bytes());
    }
private:
    std::vector<std::byte> storage_;
};

class BorrowedBuffer final : public IBuffer {
public:
    explicit BorrowedBuffer(std::span<const std::byte> source) : view_(source) {}

    std::span<const std::byte> bytes() const noexcept override { return view_; }
    std::unique_ptr<IBuffer> clone() const override {
        // Clone is an owning snapshot, regardless of the original storage type.
        return std::make_unique<MemoryBuffer>(view_);
    }
private:
    std::span<const std::byte> view_;
};

int main() {
    std::byte raw[]{std::byte{42}};
    std::unique_ptr<IBuffer> buffer = std::make_unique<BorrowedBuffer>(raw);
    auto snapshot = buffer->clone();
    raw[0] = std::byte{7};
    assert(buffer->bytes()[0] == std::byte{7});
    assert(snapshot->bytes()[0] == std::byte{42});
    std::cout << "virtual dispatch: borrowed view and owning snapshot\n";
}
```

## Stage 08. RTTI, the inheritance diamond and the ABI

**Goal.** Build a separate experiment with subobjects: this hierarchy is not meant
to be carried into the application buffer.

**What to add, step by step:**

1. Create a common virtual base class `BufferIdentity`, the interfaces `Readable` and
   `Writable`, and a `ByteBuffer` that implements them.
2. Compare the addresses of the complete object and its base subobjects. Check the
   side cast `dynamic_cast<Writable*>(reader)` and obtaining the complete object's
   address through `dynamic_cast<void*>`.
3. Move the destructor out of the class definition, keep a separate `dispatch()`
   function and study its call. Find the tables, RTTI, VTT and `this`-adjusting
   functions with your platform's tools.

**Run:** `make CXX=clang++ run-08`

**Expected result.** Both branches give access to the same `BufferIdentity`. The base
pointer addresses may differ. On the tested Linux x86-64 build, construction
vtables, the VTT and thunks are visible.

**For discussion.** What does the language guarantee, and what does a particular ABI
show? Why does a function that receives a `Writable*` sometimes have to adjust
`this` before calling the implementation?

**Full example: `stage08.cpp`**

<!-- source: stage08.cpp -->
```cpp
#include <cassert>
#include <cstddef>
#include <iostream>
#include <typeinfo>

struct BufferIdentity {
    virtual ~BufferIdentity() = default;
    virtual int identifier() const = 0;
};

struct Readable : virtual BufferIdentity {
    virtual std::size_t size() const = 0;
};

struct Writable : virtual BufferIdentity {
    virtual void resize(std::size_t size) = 0;
};

class ByteBuffer final : public Readable, public Writable {
public:
    ~ByteBuffer() override;
    int identifier() const override { return 7; }
    std::size_t size() const override { return size_; }
    void resize(std::size_t size) override { size_ = size; }
private:
    std::size_t size_{};
};

ByteBuffer::~ByteBuffer() = default;

// Inspect this function at -O0 and -O2. No direct call to ByteBuffer here.
std::size_t dispatch(const Readable& buffer) { return buffer.size(); }

int main() {
    ByteBuffer object;
    Readable* reader = &object;
    Writable* writer = &object;
    BufferIdentity* identity = reader;
    writer->resize(64);
    assert(dispatch(*reader) == 64);
    assert(dynamic_cast<Writable*>(reader) == writer);
    assert(dynamic_cast<void*>(writer) == static_cast<void*>(&object));
    assert(identity == static_cast<BufferIdentity*>(writer));

    std::cout << "object   " << static_cast<void*>(&object)
              << "\nreadable " << static_cast<void*>(reader)
              << "\nwritable " << static_cast<void*>(writer)
              << "\nidentity " << static_cast<void*>(identity)
              << "\nRTTI     " << typeid(*reader).name() << '\n';
}
```

## Stage 09. Templates, concepts and a storage policy

**Goal.** Return to the value type. Move the element type and the storage strategy
into the parameters of `BasicBuffer`.

**What to add, step by step:**

1. Describe `ContiguousStorage`: the storage must have suitable `data()` and
   `size()`. The concept checks the signatures; contiguity and correctness of the
   storage remain part of its contract.
2. Add a template constructor with `std::forward`, a `std::constructible_from`
   constraint and conditional `noexcept`. Make the access operations `constexpr` where
   the chosen storage allows it.
3. Check a fixed buffer over `std::array` with `static_assert`, then create a dynamic
   variant over `std::vector`.

**Run:** `make CXX=clang++ run-09`

**Expected result.** For `array` the size is fixed by the type and checked at compile
time; for `vector` it is passed at creation. An attempt to substitute a storage
without `data()` does not satisfy the constraint.

**For discussion.** What can a concept check, and what has to be promised in the
contract? Why does `constexpr` allow evaluation at compile time without requiring it
for every call?

**Full example: `stage09.cpp`**

<!-- source: stage09.cpp -->
```cpp
#include <array>
#include <cassert>
#include <concepts>
#include <cstddef>
#include <iostream>
#include <type_traits>
#include <utility>
#include <vector>

template<class Storage, class T>
concept ContiguousStorage = requires(Storage& storage, const Storage& immutable) {
    { storage.data() } -> std::same_as<T*>;
    { immutable.data() } -> std::same_as<const T*>;
    { immutable.size() } -> std::convertible_to<std::size_t>;
};

template<class T, class Storage>
    requires ContiguousStorage<Storage, T>
class BasicBuffer {
public:
    template<class... Args>
        requires std::constructible_from<Storage, Args...>
    explicit constexpr BasicBuffer(Args&&... args)
        noexcept(std::is_nothrow_constructible_v<Storage, Args...>)
        : storage_(std::forward<Args>(args)...) {}

    constexpr std::size_t size() const noexcept(noexcept(storage_.size())) {
        return storage_.size();
    }
    constexpr T& operator[](std::size_t index) & { return storage_.data()[index]; }

private:
    Storage storage_;
};

constexpr bool fixed_buffer_works() {
    BasicBuffer<std::byte, std::array<std::byte, 4>> buffer;
    buffer[0] = std::byte{42};
    return buffer.size() == 4 && buffer[0] == std::byte{42};
}

static_assert(fixed_buffer_works());

int main() {
    BasicBuffer<std::byte, std::vector<std::byte>> dynamic(8u);
    assert(dynamic.size() == 8);
    std::cout << "same interface: fixed storage at compile time, vector at runtime\n";
}
```

## Stage 10. C++23: a factory and explicit errors

**Goal.** Use a simple frame format: the first byte gives the length, the remaining
bytes are the payload. The factory validates the frame and creates an owning
`ByteBuffer`.

**What to add, step by step:**

1. Declare `ParseError` and a factory with the result
   `std::expected<ByteBuffer, ParseError>`. Check an empty frame first, then the
   length match. Only after the checks copy the data into the vector.
2. Unify const/non-const access through the explicit object parameter if the compiler
   supports it. For other compilers keep the overloads from stage 6. In both variants
   the view is provided for lvalues.
3. Study `if consteval` on a function that reads one byte. The two branches in the
   teaching example produce the same value; `static_assert` checks the compile-time
   evaluation. Compare it with a call that receives data at run time.

**Run:** `make CXX=clang++ run-10`

**Expected result.** The frame `[2, 7, 9]` yields a two-byte buffer, the frame
`[2, 7]` yields `length_mismatch`. Add a check for an empty frame
(`missing_length`) and for the frame `[0]` (a successful empty buffer).

**For discussion.** Why does `std::expected` describe format errors but not prevent
`std::bad_alloc` when the vector is created? When would separate `if consteval`
branches be useful in a real project?

**Full example: `stage10.cpp`**

<!-- source: stage10.cpp -->
```cpp
#include <array>
#include <cassert>
#include <cstddef>
#include <expected>
#include <iostream>
#include <span>
#include <vector>

enum class ParseError { missing_length, length_mismatch };

class ByteBuffer {
public:
    static std::expected<ByteBuffer, ParseError> parse(std::span<const std::byte> frame) {
        if (frame.empty()) return std::unexpected(ParseError::missing_length);
        const auto size = std::to_integer<std::size_t>(frame.front());
        const auto payload = frame.subspan(1);
        if (size != payload.size()) return std::unexpected(ParseError::length_mismatch);
        return ByteBuffer(payload);
    }

#if defined(__cpp_explicit_this_parameter) && __cpp_explicit_this_parameter >= 202110L
    // Explicit object parameter preserves constness. The lvalue reference
    // rejects both const and nonconst temporaries.
    template<class Self>
    auto bytes(this Self& self) noexcept { return std::span{self.bytes_}; }
#else
    std::span<std::byte> bytes() & noexcept { return bytes_; }
    std::span<const std::byte> bytes() const & noexcept { return bytes_; }
    std::span<const std::byte> bytes() const && = delete;
#endif

private:
    explicit ByteBuffer(std::span<const std::byte> bytes) : bytes_(bytes.begin(), bytes.end()) {}
    std::vector<std::byte> bytes_;
};

constexpr unsigned first_byte(std::span<const std::byte, 1> data) {
    if consteval {
        return std::to_integer<unsigned>(data[0]);
    } else {
        return std::to_integer<unsigned>(data.front());
    }
}

constexpr std::array one{std::byte{42}};
static_assert(first_byte(one) == 42);

int main() {
    const std::array frame{std::byte{2}, std::byte{7}, std::byte{9}};
    auto parsed = ByteBuffer::parse(frame);
    assert(parsed && parsed->bytes().size() == 2);
    auto bad = ByteBuffer::parse(std::span{frame}.first(2));
    assert(!bad && bad.error() == ParseError::length_mismatch);
    assert(first_byte(one) == 42);
    std::cout << "C++23: std::expected, if consteval; ";
#if defined(__cpp_explicit_this_parameter) && __cpp_explicit_this_parameter >= 202110L
    std::cout << "explicit object parameter enabled\n";
#else
    std::cout << "ref-qualified accessor fallback\n";
#endif
}
```

## Inspecting symbols and the virtual call

For stages 1 and 8 on macOS:

```bash
make CXX=clang++ run-01 run-08
nm -C build/stage01 | grep ByteBuffer
nm -C build/stage08 | grep -E 'vtable|VTT|thunk|typeinfo'
otool -tvV build/stage08
lldb build/stage08
```

In LLDB run `breakpoint set -n dispatch`, `run` and `disassemble --frame`. On Linux,
use `objdump -dC build/stage08` instead of `otool`. To compare `-O0` and `-O2`,
build into different directories. In `dispatch(const Readable&)` the concrete type is
not known from the signature; at the call site the compiler can sometimes deduce it
and remove the indirect call. On macOS and Linux the object-file format and the
representation of names in the tools may differ.

```bash
make CXX=clang++ BUILD=build-opt CXXFLAGS='-O2 -g -Wall -Wextra -Wpedantic' run-08
```

If stage 10 does not compile with Apple Clang, check the compiler version and the
presence of `<expected>`. LLVM setup instructions are in the kit's `README.md`. A
successful build of stages 1–9 does not yet confirm C++23 support.

**Final assignment.** Implement the stage 10 factory for the value type from stage 6.
Add tests for empty input, an empty payload, a correct frame and a wrong length. For
every returned `span` state its owner and the moment after which it may no longer be
used. Leave the hierarchies of stages 7–8 as separate examples for studying the ABI.
