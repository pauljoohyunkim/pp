# Toolchain

PP is built and run with a standard LLVM-based toolchain.

## Compiler

* C compiler – `clang` by default, `gcc` supported
  ```bash
  make CC=gcc
  ```
* LLVM – required for code generation and optimization
* `pkg-config` – used to discover LLVM compile and link flags

The compiler binary is `bin/pplang`.

## Command-line Options

* `./bin/pplang --version` – print the compiler version and exit
* `./bin/pplang -h` (or `--help`) – show the full usage and option list

The version string is `dev` for a normal development build. Release builds
(`make release`) embed the value of `git describe --tags --always --dirty`, for
example `pplang v0.1.2-6-g0bd5320`.

## Standard Library

PP programs that use standard library functions must link `lib/pp_std/bin/pp_std.a` at build time:

```bash
./bin/pplang main.pp lib/pp_std/bin/pp_std.a -o program
```

Automatic stdlib linking is planned.

The standard library source lives in `lib/pp_std/` as a submodule. It can be built with:

```bash
make -C lib/pp_std
```

Parts of the library are written in PP, so `bin/pplang` must be built first (the library `Makefile` calls
`../../bin/pplang`; override with `make -C lib/pp_std PPLANG=/path/to/pplang`). Declarations for user programs live
in `lib/pp_std/ppi/*.ppi`; the original C sources of the migrated parts are kept in `lib/pp_std/archive/`.

## Build System

The repository uses Make.

```bash
make clean && make
make unittest
```

Unit tests use Google Test and require `clang++`.

## Output Formats

* Executable: `./bin/pplang src.pp lib/pp_std/bin/pp_std.a -o out`
* Object file: `./bin/pplang -c -o out.o src.pp`
* Assembly: `./bin/pplang -S -o out.s src.pp`
* LLVM IR: `./bin/pplang --emit-llvm -o out.ll src.pp`

Next: [Language overview](../language/01-types.md)
