# SIZEOF Checklist

Goal: builtin `sizeof(type)` → `usize`, evaluated at compile time. **Type operand only** (values/expressions dropped to keep it simple).

## Decisions (agreed)
- `sizeof` is a reserved identifier handled in the parser (same pattern as `list_push`); no lexer/token change.
- Result type: `usize`, RVALUE, `is_constexpr = true`.
- Argument: a type only; a bare identifier is a type/alias name.
- `string` and list `[T]` are NOT allowed (error). Callables/lambdas also rejected.
- Array dimension use is NOT supported (Phase 4 dropped).
- Size = LLVM ABI size (includes tail padding), same as C.

## Resolved points
- `sizeof(T&)` (reference, incl. `const T&`): REJECTED with a clear error (no real use; keeps it strict).
- Q1: Array-dim: scalar ints/floats/bool/`uint8` (no `char` type) and fixed arrays of those; ptr/usize/isize only if sema knows pointer width, else rejected with a clear message. Structs rejected in dims. Result is `usize` (valid dimension kind). Array dims must stay unsigned: `[int32:4]` invalid, `[int32:4u]`, `4us`, `4uss`, `4ul`, `4uz` valid — do not loosen this.
- Q2: `[` starts a type (array `[T:Nu]` vs list `[T]`; no ambiguity). Note: a collection literal `[T:Nu; ...]` as a sizeof arg is NOT supported (parsed as type) — error out cleanly.
- Q3: enum/flag/newtype/handle → underlying size.
- Also reject any struct/array containing string or list (strictness).

## Phase 0 – Docs
- [x] `notes/bnf.md`: add `sizeof "(" ( <type> | <expression> ) ")"` to primary/unary
- [x] `notes/type_system.md`: add short `sizeof` section (usize result, string/list/callable disallowed, ABI size)

## Phase 1 – AST (`include/pp_ast.h`, `src/pp_ast.c`)
- [x] Add `PP_AST_SizeofNode` enum
- [x] Add struct `sizeof_expression { PP_AST_Node* type_expr; PP_AST_Decoration* decoration; }` (operand is always a type; `expression` field removed)
- [x] `pp_ast_get_decoration` case
- [x] `pp_ast_root_free_internal` case (free both pointers + decoration)
- [x] `pp_ast_root_print` case
- [x] Build

## Phase 2 – Parser (`src/pp_parser.c`)
- [x] In postfix `(` handling, before the argument loop: if `lhs` is identifier `sizeof`, take special branch
- [x] ~~Helper `pp_parser_token_starts_type()`~~ not needed: always `pp_parser_create_type`
- [x] `pp_parser_create_type`, then consume `)`
- [x] Build `PP_AST_SizeofNode`, free callee identifier, keep NULL-init + `error_cleanup` frees safe
- [x] Error: empty `sizeof()` / extra args (`sizeof(a, b)`)
- [x] Build; parsertest cases (type args, bad arity, non-type args like `sizeof(1l)`/`sizeof(x + y)`)

## Phase 3 – Semantic analyzer (`src/pp_semantic_analyzer.c`)
- [x] Forward decl + dispatch case in `pp_semantic_analyzer_check_expression`
- [x] `pp_semantic_analyzer_check_sizeof` (type via `pp_type_from_type_node`; reject string/list/void/callable/reference and structs/arrays containing them via `pp_type_sizeof_reject_reason`; decoration `usize`, RVALUE, constexpr)
- [x] Build; semantictest cases (accepted types, rejected types, strict usize result)

## Phase 4 – Array dimension support: DROPPED
- Decision: sizeof sizes come from LLVM target data in codegen; duplicating them in sema is fragile. `sizeof` in an array dimension gives an explicit error ("sizeof cannot be used in an array size expression"). Test added.

## Phase 5 – Codegen (`src/pp_code_generator.c`)
- [x] Dispatch case near `PP_AST_ListPopNode` (~l.3968)
- [x] `pp_code_generator_generate_rvalue_sizeof`: type from type_expr → `pp_type_decay_cg` → `pp_environment_backend_lookup_type` → `LLVMABISizeOfType` → `LLVMConstInt(pp_code_generator_size_type(cg), …)`
- [x] Ensure no lvalue/cleanup logic (ownership release at ~l.776) mishandles the new node
- [x] Build; codegentest cases (use the codegen-test-smoke skill first)

- Note: `AST sizeof_expression.operand_type` (set by sema, GTT-owned) added so codegen can size the type; the decoration only holds `usize`.

## Phase 6 – Smoke + Tests
- [x] Smoke `.pp` with `bin/pplang`: primitives, struct with padding, array `[int32:4]` (=16), pointer, `usize` assignment
- [x] Error smoke: string, list, function type, unknown name, wrong arity
- [x] Add to `tests/lexertest/parsertest/semantictest/codegentest`
- [x] 32-bit target check if cross-target is supported (ptr/usize sizes)

## Phase 7 – Validation
- [x] `clang-format -i src/*.c include/*.h`
- [x] `make -j` builds (only pre-existing warnings remain)
- [x] `bin/unittest` passes
- [x] memory-leak-test skill (valgrind): no leaks incl. parse-error paths
- [x] Update notebook / docs with final status
