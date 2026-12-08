# PP Language Type System

## Primitive Types
The following is a list of primitive types.
* `int32`
* `float`
* `bool`
* `void`
    * Note that you are not allowed to define a variable void.
The list is expected to grow. Future primitive types to support include:
* `int8`, `int16`, etc.
* `uint8`, `uint16`, etc.
* `int`
    * Arbitrarily large or small integer type.
* `pointer`
    * Not recommended for general programming, but provided for even lower-level management.

## Typedef and Newtype
* typedef is an alias to a type. Internally, it is equivalent to the original type.
* newtype is a separate type based on a primitive. Since source type and this newly created type are different these are not compatible, except during casting.
    * Do not expect to create a type called `INT32` from `int32` via newtype and have them work on addition. You should cast `INT32` to `int32` before doing that.
    * This may require operator overloading mechanism.

## Const and Reference: Type Modifiers
* Const means a variable cannot be modified after declaration.
* Reference for a variable means modifying a reference variable changes the value of the source variable. Ownership still lies with the original variable.
* Reference wraps const. eg: `const int32&` means "ref(const(int32))".
* `volatile` is a type qualifier for memory that may change outside the program's control (e.g. MMIO / hardware buffers such as the VGA text buffer in `demo/11_barebones/`). Every load/store through a `volatile` type is emitted with the LLVM `volatile` flag, preventing the optimizer from eliding or reordering it.
  * Written after `const`: the only accepted order is `const volatile T` (never `volatile const T`).
  * Composes with pointers and arrays to qualify the pointee/element, e.g. `ptr[volatile uint16]`, `volatile [uint16 : N]`, `const volatile int32`.
  * Reference still wraps everything: `volatile int32&` means `ref(volatile(int32))`.

## Function and Lambda
* Function is a regular function in general purpose programming.
* Lambda is a pure state-free function based on functional programming.
No mutable reference passing allowed.
No state allowed within the function body.
In fact, the syntax for defining lambda function is very different.
    * In C++, there is also lambda function. In PP language, this is very different; C++ lambda function is not mathematically correct. I am following the definition of lambda function from lambda calculus.
    * Lambda *CAN* use const global value, as well as reference to const global.
* Function can take any number of different parameters and output something (or nothing, if return type is `void`)
* Lambda can take any number of parameters, but output exactly one thing.

## Callable Values
* `func[...]` and `lambda[...]` are value types: a value is a pointer-sized code pointer, trivially copyable and
  drop-free.
* Type identity: `PP_TK_Function`, `PP_TK_Lambda` and `PP_TK_Operator` each compare their parameter types and return
  type recursively (`pp_type_equal` compares the kind first). The signature is part of the type; `const`/`&` inside
  a signature is part of identity.
* `lambda[...]` and `func[...]` with the same signature are distinct types. The only conversion is the explicit
  `lambda[...] as func[...]` widening with an identical signature.
* Symbol vs value: a callable declaration name (`PPSymbol::is_callable_decl`) denotes code and has no storage; a
  function-typed variable/parameter/field is a storage location holding a code pointer. The former is an RVALUE, the
  latter an LVALUE.
* Decay returns callable types unchanged, and references inside a signature do not make the value "contain a
  reference".
* Supported: `ptr[func[...]]` (pointer to the slot holding a code pointer), `nullptr[func[...]]`, arrays/lists of
  callable values, and `==` / `!=` between identical callable types (code-pointer identity).
* Still rejected: `ptr[lambda[...]]` (a lambda is a value, not addressable code), arithmetic/bitwise and ordering
  operators on callables, null callable *values* (a callable-typed variable still requires an initializer), and
  non-empty global list initializers (general rule).

## Struct
* A type for holding many variables as one.
* During declaration, one could give default initializers.
    * If it contains reference as a field, it cannot be given default initializer.
* During instantiation, one could override default initializers.
    * If it contains reference as a field, this must be given.

## Array and List
* Array is a contiguous memory containing value of same type.
The number of values is determined at compile-time.
* List is similar, but size can be changed at run-time.
Expected to be less efficient than array, but easier to use.
* Infinite size is not supported.
* **Array/List element types must be complete default-constructible value types.**
  The general rule for element types:
  - No `Reference`.
  - No `void`.
  - No function or lambda types (for now).
  - No type that transitively contains a reference, e.g. a struct with a reference field or an array/list of such a struct. Use the existing `type_contains_reference` helper.
  - Type must be complete. Array size must be non-zero.
  - Newtype is judged by its underlying type.
  Reference is allowed only as an outer modifier to the whole collection, e.g. `const [int32 : 4u]&` meaning `Ref(Array(4, Const(Int32)))`. The banned form `[const int32& : 4u]` is illegal because the element type is a reference and would require per-element initialization and rebinding semantics.
* **Index type (`usize`).** An array/list/string subscript must be a `usize` (pointer-width unsigned); e.g. `a[0uz]`, `a[#a - 1uz]`. Other integer widths, signed ints, and bare literals are rejected; an `int32` counter must be cast (`a[i as usize]`). This keeps address/offset arithmetic at pointer width so it is correct on 32-bit targets. The `#` operator yields `usize`.
* **Array dimension type.** The compile-time dimension `[T : N]` may be any unsigned integer kind (uint8..uint64 or `usize`); it is a compile-time element count, not a runtime pointer-width quantity, so it is not restricted to `usize`.

## `sizeof`
* `sizeof(T)` is a reserved builtin returning the ABI size in bytes (including tail padding, as in C) as a `usize`.
* The operand must be a type; values and expressions are not accepted.
* Enum, flag, newtype and handle use the size of their underlying type.
* Not allowed: `string`, list `[T]`, function/lambda types, `void`, and any type that contains a string or list.
* The result is a compile-time constant (`constexpr`). It may be used as an array dimension, `[T : sizeof(X)]`; the dimension is a `usize`, which is an accepted unsigned dimension type. In a dimension only scalar types and fixed arrays of them are supported (no struct).
* Because `sizeof` is a reserved name, a user function called `sizeof` cannot be declared.

## Tuple
* A tuple is a type containing multiple values of potentially different types.
Size cannot change.
