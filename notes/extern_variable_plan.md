# Extern Variable Support Plan

## Goal

Allow PP to reference global storage defined in C (and emit global storage that C can reference):

```pp
extern let ticks      :: const uint64;   // read-only, defined in C
extern let stdin_ptr  :: ptr[File];      // mutable pointer storage, defined in C
extern let cb         :: func[(int32) -> void];  // code-pointer slot, defined in C
```

Syntax is `extern let <name> :: <type> ;` — no initializer. Mirrors `extern func` (declaration, no body) and reuses
the existing global-variable grammar; no new AST node kind.

## Design decisions

| Decision | Choice | Rationale |
|---|---|---|
| AST | `bool is_extern` on `variable_declaration`, reuse `PP_AST_VariableDeclarationNode` | Extern variables are the same declaration minus storage emission; no new node, no new free/print logic beyond a flag |
| Symbol | `PPSymbol` with `is_global = true`, `is_definition = false` (same as `extern func`) | Codegen picks external-linkage declaration from `is_definition` |
| Initializer | Hard error: `extern variable '%s' cannot have an initializer` | Extern storage is initialized elsewhere by definition |
| Redeclaration | Identical `pp_type_equal` redeclarations merge (both extern→extern and extern→definition both orders) | The ppi prelude is prepended to every unit, so redeclaration collisions are guaranteed; `extern_module_plan.md` already requires merging for funcs |
| `const` | Allowed: `extern let x :: const T;` means PP reads but cannot write | Matches C `extern const` |
| Reference / handle / void types | Rejected (existing global rules, plus new void check) | Globals cannot hold references or owned handles; `void` has no storage |
| Linkage | Default external linkage, no `internal`/visibility knob | Same as PP-defined globals today |
| `is_constexpr` | Never set for extern variables | There is no PP initializer to fold; the value is only known at run time |
| `is_escapable_ref` | Set `true` for every global, including extern | Fixes an existing bug: the flag was only set in the "has initializer" branch, so `let g :: int32; return g;` from a `-> int32&` function wrongly reported "dangling reference" |

## Implementation checklist

### 1. AST
- [x] Add `bool is_extern;` to `variable_declaration` in `include/pp_ast.h`.

### 2. Parser
- [x] Global decl loop: `PP_TT_EXTERN` with lookahead `PP_TT_LET` → `extern let` path.
- [x] `pp_parser_create_extern_variable_declaration`: consume `extern`, parse variable decl, set `is_extern = true`, consume `;`.
- [x] Update the "Expected 'func' or 'lambda' after 'extern'" diagnostic to include `operator` and `let`.

### 3. Semantic Analyzer Pass 1
- [x] `build_global_table_variable_decl`: `is_definition = !is_extern`; duplicate merge on `pp_type_equal`; extern→definition upgrade; reject `void`.

### 4. Semantic Analyzer Pass 2
- [x] Dispatch `VariableDeclarationNode` on `is_extern` to a dedicated extern check.
- [x] Extern check: no initializer, struct layout present, `is_escapable_ref = true`, `is_constexpr` untouched.
- [x] Move `is_escapable_ref = true` out of the initializer branch for ordinary globals.

### 5. Code Generator
- [x] Pre-declare non-callable global symbols with `is_definition == false` via `LLVMGetNamedGlobal` / `LLVMAddGlobal` (no initializer ⇒ `external global` declaration).
- [x] Skip `is_extern` nodes in the main emit loop (never let `emit_global_variable` turn a declaration into a definition).

### 6. Docs
- [x] `notes/bnf.md`: `<extern_variable_decl>`.
- [x] `docs/language/03-declarations.md`: extern variables section.
- [x] `docs/reference/known-limitations.md`: reword the "no runtime globals" line (it means no *dynamic initialization*).

### 7. Tests
- [x] Parser: `extern let` produces a `VariableDeclarationNode` with `is_extern == true`.
- [x] Semantic: register + read + write; initializer rejected; reference/handle/void rejected; identical redeclaration merges; conflicting type errors; extern→definition and definition→extern both accepted.
- [x] Semantic regression: zero-initialized global returned by reference.
- [x] Codegen: `extern let` emits `@x = external global ...` and no definition; extern + definition emits one definition.
- [x] End-to-end link test against a C-provided global.

### 8. Validation
- [x] `make -j`, `bin/unittest`
- [x] `valgrind` on a demo using an extern global
- [x] `clang-format -i src/*.c include/*.h`

## Verification (status: implemented)

* `make pplang`, `make unittest` clean; 696 tests pass (14 new semantic, 3 new parser, 4 new codegen).
* End-to-end link tests against C globals (int, const int, struct, int[4], function-pointer slot) all run correctly;
  `nm` shows `U name` for declarations and `D name` for definitions.
* Full `.pi/skills/memory-leak-test/run_valgrind_validation.sh`: ALL CLEAN — unit tests plus every demo
  (plain and `-g`) compile and run with no leaks and no valgrind errors.
* Address-of an extern variable (`@counter`), pointer deref writes (`$p = v`), struct field writes and array
  subscripts through extern storage all work.
* Lambda rules unchanged: a `const` extern global is usable inside a lambda; a mutable one is rejected.
* Fixed while here: `let g :: void;` now reports a semantic error instead of failing in codegen.
