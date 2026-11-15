# C++ workshop: growing a ByteBuffer in ten stages

Each stage is a self-contained file with `main()`. You can run any stage on its
own and change it without touching the others. Stages 01–09 use C++20; stage 10
requires C++23. There are no third-party C++ libraries.

The step-by-step walkthrough of all ten stages — goals, listings, expected output
and discussion questions — lives in
[`docs/cpp-oop-workshop.md`](docs/cpp-oop-workshop.md).

## Installing on macOS

You need a C++ compiler and an editor; the `Makefile` takes care of the build.

Check the tools in Terminal:

```sh
clang++ --version
make --version
```

`make` is already available. If `clang++` is missing, install LLVM through
[Homebrew][llvm]:

```sh
brew install llvm
```

Homebrew does not replace the system compiler, so point the build at it explicitly:

```sh
make CXX="$(brew --prefix llvm)/bin/clang++" run-01
```

Unpack the archive into your class folder (the example assumes a download in
Downloads):

```sh
mkdir -p /Users/user/Mentorship
unzip -n "$HOME/Downloads/cpp-oop-workshop.zip" -d /Users/user/Mentorship
cd /Users/user/Mentorship/cpp-oop-workshop
clang++ --version
make --version
```

If your macOS user name differs, replace `/Users/user/Mentorship` with
`$HOME/Mentorship`. The `unzip -n` option keeps existing files.

Open the kit folder in VS Code:

```sh
code /Users/user/Mentorship/cpp-oop-workshop
```

If the `code` command is unavailable, press `⇧⌘P` in VS Code and run
`Shell Command: Install 'code' command in PATH`, or open the folder through
`File → Open Folder…`.

Install two extensions for editor support:

| Extension | Why |
|---|---|
| **C/C++** (`ms-vscode.cpptools`) | IntelliSense: hints, go-to-definition, diagnostics |
| **CodeLLDB** (`vadimcn.vscode-lldb`) | debugging through LLDB: breakpoints, stepping, variables |

Build and run from the VS Code integrated terminal (`Terminal → New Terminal`)
with the `make` commands from the "Running" section: no separate build
configuration is needed, the `Makefile` covers everything. To debug, pick
`Run and Debug` with CodeLLDB and the `build/stage08` target — or run
`lldb build/stage08` in the terminal.

## Running

```sh
make CXX=clang++ run-01     # build and run the first stage
make CXX=clang++ run-08     # run the ABI stage on its own
make CXX=clang++ check      # build and run all ten stages
```

Without the Makefile:

```sh
clang++ -std=c++20 -O0 -g -Wall -Wextra -Wpedantic stage01.cpp -o /tmp/mentorship-stage01
/tmp/mentorship-stage01
```

## If stage 10 does not build

`-std=c++23` support and the presence of `std::expected` in the standard library
are checked separately: `make CXX=clang++ run-10` tests both requirements. If the
installed Apple Clang or its standard library is too old, install a fresh LLVM
through [Homebrew][llvm] (see "Installing on macOS"). If Homebrew is missing,
install it as described on [brew.sh][brew].

```sh
make CXX="$(brew --prefix llvm)/bin/clang++" BUILD=build-llvm check
```

A separate build directory stops Make from reusing binaries built by a different
compiler. When the flags change in the same directory, run `make clean` or choose
a new `BUILD`.

If the compiler supports `std::expected` and `if consteval` but not yet the
explicit object parameter, stage 10 automatically falls back to ordinary overloads
and says so at run time. C++23 availability depends on the compiler version, the
SDK and the standard library.

## Stages and exercises

| Stage | Example | What to check or change |
|---|---|---|
| 01 | Metadata, invariant, const, layout | Predict the size and offsets; reorder the fields; explain the difference between an aggregate and a standard-layout type. |
| 02 | Constructors, explicit, initialization order | Predict the order of messages, including the failing constructor; compare direct and copy initialization. |
| 03 | Memory ownership and RAII | Try to copy the buffer; explain the diagnostic and draw the result of a hypothetical shallow copy. |
| 04 | Rule of Three and copy-and-swap | Explain why an allocation failure leaves the target unchanged. |
| 05 | Rule of Five and move semantics | Compare the storage address before and after a move; study how `vector` behaves when `noexcept` changes. |
| 06 | Rule of Zero, vector, span and ref-qualifiers | Verify that a view cannot be taken from a temporary; explain when a span becomes invalid. |
| 07 | Abstract interface, override, final and clone | Explain the difference between a borrowed view and an owning snapshot; the borrowed storage must outlive `BorrowedBuffer`. |
| 08 | RTTI, cross-cast, the diamond and the ABI | Compare subobject addresses; find the vtable, VTT and adjusting thunks. |
| 09 | Concepts, templates, constexpr and storage policy | Compare `array` and `vector`; try a storage type without `data()`. |
| 10 | C++23: expected, if consteval, explicit object parameter | Check a valid frame, empty input and a wrong length; explain why `expected` does not exclude `bad_alloc`. |

## Inspecting the ABI on macOS

```sh
make CXX=clang++ run-01 run-08
nm -C build/stage01 | grep ByteBuffer
nm -C build/stage08 | grep -E 'vtable|VTT|thunk|typeinfo'
otool -tvV build/stage08
lldb build/stage08
```

In LLDB: `breakpoint set -n dispatch`, then `run` and `disassemble --frame`. To
compare against an optimized build:

```sh
make CXX=clang++ BUILD=build-opt CXXFLAGS='-O2 -g -Wall -Wextra -Wpedantic' run-08
otool -tvV build-opt/stage08
```

macOS uses Mach-O, so symbol names and assembly may differ from Linux ELF. On
Apple Silicon the instructions are AArch64; on an Intel Mac they are x86-64.
Compare the structure of the call, not specific addresses.

For Linux x86-64 with a suitable GCC:

```sh
make CXX=g++ BUILD=build-linux check
nm -C build-linux/stage08 | grep -E 'vtable|VTT|thunk|typeinfo'
objdump -dC build-linux/stage08
```

[llvm]: https://formulae.brew.sh/formula/llvm
[brew]: https://brew.sh/
