# VOLATILE Keyword Support — Implementation Checklist

Feature: C-style `volatile` type qualifier for PP, lowered to the LLVM per-instruction
`volatile` flag on `load`/`store`. Primary use case: MMIO buffers (e.g. `demo/11_barebones/`
VGA text buffer), expressed as `ptr[volatile uint16]` / `volatile [uint16:N]`.

Design summary (see notebook `volatile-keyword-feasibility`):
- `volatile` is a **type qualifier**, modeled as a new `PP_TK_Volatile` wrapper mirroring `PP_TK_Const`.
- Composition order: `base -> volatile/const -> &` (reference outermost), same as const.
- At codegen, the volatile flag is read from the LVALUE's resolved `PPType` and applied via
  `LLVMSetVolatile` inside the central load/store helpers.
- `volatile` must NOT be silently stripped by decay (unlike const) — it changes emitted code.

Legend: `[ ]` pending · `[x]` done · `[-]` won't do / N/A

## 1. Grammar / Docs
- [x] `notes/bnf.md`: extend `<mutability>` to `::= "const" | "const" "volatile" | "volatile" | ""` (order is fixed: `const` before `volatile`, never `volatile const`)
- [x] `notes/type_system.md`: document `volatile` as a type modifier + MMIO rationale + composition order
- [x] `notes/pp_type_notes.md`: add `volatile` rows to the internal type-signature table
- [x] `notes/project_overview.md`: list `volatile` under Type Modifiers

## 2. Lexer / Tokens
- [x] `include/pp_tokens.h`: add `PP_TT_VOLATILE` to the keyword token enum
- [x] `src/pp_lexer.c`: recognize `"volatile"` keyword (alongside `"const"` ~line 430)
- [x] `src/pp_tokens.c`: add spelling case `PP_TT_VOLATILE -> "volatile"` (~line 140)

## 3. Parser / AST
- [x] `include/pp_ast.h`: add `bool is_volatile;` to `type_expression` struct
- [x] `src/pp_parser.c` `pp_parser_create_type` (~line 818): consume optional `PP_TT_VOLATILE` after `const`, set `wrapper->type_expression.is_volatile` (`volatile const` rejected by grammar order)
- [x] `src/pp_ast.c`: ensure no new owned resources (bool only) — verify free path unaffected

## 4. Type System
- [x] `include/pp_type.h`: add `PP_TK_Volatile` to `PPTypeKind`; add `pp_type_volatile { const PPType* volatile_of; }`
- [x] `src/pp_type.c` `pp_type_create`/`pp_type_free`: default switch safe (no owned alloc)
- [x] `src/pp_type.c` `pp_type_is_const` (~132): unwrap `PP_TK_Volatile` transparently
- [x] `src/pp_type.c` `pp_type_contains_pointer` (~180): recurse into `volatile_of`
- [x] `src/pp_type.c` `pp_type_needs_drop_impl` (~266): recurse into `volatile_of`
- [x] `src/pp_type.c` `pp_type_is_copyable_impl` (~346): recurse into `volatile_of`
- [x] `src/pp_type.c` `pp_type_is_trivially_copyable_impl` (~391): recurse into `volatile_of`
- [x] `src/pp_type_table.c` `pp_type_equal` (~72): add `PP_TK_Volatile` recursive compare
- [x] `src/pp_type_table.c` `pp_type_decay` (~230): **PRESERVE** volatile (do not strip) — decay inner, re-wrap, intern
- [x] `src/pp_type_table.c` `pp_type_decay_cg` (~333): **PRESERVE** volatile (decay inner, re-wrap, find_type)

## 5. Semantic Analyzer
- [x] `src/pp_semantic_analyzer.c` `pp_type_contains_reference_impl` (~510): recurse into `volatile_of`
- [x] `src/pp_semantic_analyzer.c` `pp_type_handle_scan_impl` (~593): recurse into `volatile_of`
- [x] `src/pp_semantic_analyzer.c` `pp_type_from_type_node` (~925): wrap `PP_TK_Volatile`; push volatile inward for arrays/lists like const; compose with const & reference (referent unwrap strips const+volatile)
- [x] `src/pp_semantic_analyzer.c` `pp_type_can_assign` (~7146): unwrap `PP_TK_Volatile` (both sides)
- [x] `src/pp_semantic_analyzer.c` array/list access (~6420/6507): propagate volatile base->element like const (new `pp_type_is_volatile` helper); member access too
- [x] Reject `volatile` on non-addressable / rvalue-only contexts if needed (verify const rules) — no extra rejection needed; mirrors const

## 6. Code Generator
- [x] `src/pp_code_generator.c` `pp_debug_print_type_inner` (~877): add `Volatile(...)` case
- [x] `src/pp_code_generator.c` `pp_backend_lower_type` (~979): unwrap `volatile_of`
- [x] `src/pp_code_generator.c` `pp_code_generator_get_di_type` (~1585): unwrap `volatile_of`
- [x] `src/pp_code_generator.c` `pp_code_generator_type_align` (~3545): unwrap `volatile_of`
- [x] `src/pp_code_generator.c` `pp_code_generator_emit_drop` (~306) / `_emit_copy` (~479): unwrap volatile
- [x] `src/pp_code_generator.c` `pp_code_generator_build_aligned_load` (~3591): add `is_volatile` param, `LLVMSetVolatile`
- [x] `src/pp_code_generator.c` `pp_code_generator_build_aligned_store` (~3604): add `is_volatile` param, `LLVMSetVolatile`
- [x] `src/pp_code_generator.c` `pp_code_generator_l_value_to_r_value` (~3615): detect via new `pp_code_generator_type_is_volatile` helper
- [x] `src/pp_code_generator.c` assignment stmt (~2653 / compound ~2844): pass volatile from lhs_storage_type
- [x] `src/pp_code_generator.c` array/list rvalue access (~3410/3435): volatile flows via element_type + l_value_to_r_value
- [x] `src/pp_code_generator.c` variable-declaration initializer stores: set volatile when var type is volatile
- [x] Verify all other `LLVMBuildLoad2`/`LLVMBuildStore` callers pass volatile=false (default)

## 7. Runtime / Stdlib
- [ ] No runtime change expected (volatile is compile-time only) — confirm `lib/pp_std` builds unaffected

## 8. Tests
- [ ] `tests/`: lexer test for `volatile` token
- [ ] `tests/`: parser/type test — `ptr[volatile uint16]`, `volatile [uint16:N]`, `const volatile int32`
- [ ] `tests/`: codegen test — inspect emitted IR contains `load volatile` / `store volatile`
- [ ] `tests/`: negative test — volatile stripped by decay is rejected / assignability rules
- [ ] Smoke test with `bin/pplang` on an MMIO-style `.pp` before adding unit tests (per codegen-test skill)

## 9. Validation
- [ ] `make -j` clean build
- [ ] `bin/unittest` all pass
- [ ] `clang-format -i src/*.c include/*.h`
- [ ] Valgrind leak check (`valgrind --leak-check=yes ./bin/pplang ...`) on a volatile sample
- [ ] Update notebook `volatile-keyword-feasibility` with results