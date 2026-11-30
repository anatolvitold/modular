# Inductive Types and Structural Recursion

**Status**: Draft proposal.

Date: Nov 30, 2026

After receiving [feedback][chris-feedback] on earlier versions of this proposal,
we have adopted the library-first design described below. This builds on the
[Enums for Mojo](enums.md) and [Mojo Pattern Matching](pattern-matching.md)
proposals and complements them with a trait-and-reflection contract for
recursive algebraic data types.

## Introduction

Recursive algebraic data structures—abstract syntax trees, intermediate
representations, JSON documents, and computational graphs—appear throughout
compilers, symbolic math, and systems software. Ordinary enums in
[`enums.md`](enums.md) store their payloads inline, so a case cannot directly
contain the enum itself without a layer of indirection.

Putting a recursive type behind an ordinary smart pointer supplies that
indirection, but leaves three practical problems unsolved:

1. **Stack overflow on release.** Dropping a deeply nested tree or shared DAG
   through recursive destructors grows the native call stack linearly with
   depth.
2. **Stack overflow on traversal.** Hand-written recursive visitors, folds, and
   structural equality checks hit the same stack limit, while ad-hoc explicit
   stacks have to be rewritten for each data type and algorithm.
3. **Storage lock-in.** Different workloads legitimately want different
   ownership policies: uniquely owned move-only trees, shared reference-counted
   DAGs, compact tagged cells, or arena-backed trees. Hardcoding a single
   representation forces every generic library to assume that layout.

To solve all three without baking a single runtime into the compiler, this
proposal factors recursive types into a small set of composable library
abstractions built on Mojo's compile-time reflection, traits, and origin model:

- An **`InductiveUnion` trait** describing a closed recursive sum type without
  prescribing its storage layout, copyability, or a parameterized functor layer.
- **Recognizable child handles (`ChildHandle`)**—such as `Owned[T]`,
  `Indirect[T]`, and `Node[F]`—marking semantic recursive child positions so
  compile-time field reflection can discover them reliably.
- **Immutable pointer access** via `ImmOrigin` borrows on both sum projection
  and handle dereference, preventing mutation of shared storage through a
  mutable handle variable.
- **Reflection-based iterative worklist destruction**, shared across handle
  types, so dropping deep chains and repeated-child DAGs uses constant native
  stack space.
- **Generic iterative libraries and library-controlled memoization** operating
  over any conforming `InductiveUnion` (visitors, bottom-up folds, structural
  equality, and opt-in DAG memoization), paired with an optional second tier
  (`LayeredInductive` + `Data.Layer[R]`) when typed child-replacement folds or
  persistent rewriting are needed.

Every piece of this design runs on Mojo 1.2 today without compiler changes and
is validated in the [FP Mojo prototype][fp] (`60f1960`). The only near-term
language change needed to eliminate user boilerplate is immutable
origin-preserving payload projection on `EnumLike` / `UnionLike`; optional
syntax sugar such as `indirect` cases or `match recursive` can be considered
independently later.

This proposal deliberately scopes itself to finite, acyclic inductive data and
well-founded structural traversals. Coinductive streams, cyclic ownership
graphs, dependent pattern matching, and general termination checking for
arbitrary functions are out of scope.

## Design Overview: Two Tiers

The design splits into two tiers so ordinary recursive types pay no extra
ceremony, while types that need typed result-layer matching or persistent
rewriting can opt into a one-layer family cleanly.

### Tier 1: Ordinary Recursive Sums (`InductiveUnion`)

Any recursive sum storing its children behind a recognizable `ChildHandle`
(`Owned[Self]` for unique move-only trees, or `Indirect[Self]` for shared DAGs)
conforms to `InductiveUnion` directly:

```mojo
from fp.adt import Cases, FoldHandler, InductiveUnion, Owned, Value, bottom_up_fold


@fieldwise_init
struct Lit(Movable, Equatable):
    var value: Int


@fieldwise_init
struct Add(Movable):
    var left: Owned[Expr]
    var right: Owned[Expr]


struct Expr(InductiveUnion, Movable):
    comptime Cases = Cases[Lit, Add]
    comptime Child = Owned[Expr]
    var _value: Self.Cases.Subject

    @implicit
    def __init__(out self, var v: Lit):
        self._value = Self.Cases.make[0](v^)

    @implicit
    def __init__(out self, var v: Add):
        self._value = Self.Cases.make[1](v^)

    def tag(self) -> Int:
        return Self.Cases.tag(self._value)

    def get[o: ImmOrigin, //, i: Int](ref[o] self) -> ref[o] Self.Cases.Case[i]:
        return Self.Cases.project[i](self)


@fieldwise_init
struct Eval(FoldHandler, Movable):
    comptime Result = Int

    def fold[C: Value](mut self, ref payload: C, children: Span[Int, _]) -> Int:
        comptime if C == Lit:
            return rebind[Lit](payload).value
        return children[0] + children[1]


def main():
    var tree = Expr(Add(Owned(Expr(Lit(20))), Owned(Expr(Lit(22)))))
    print(bottom_up_fold(tree, Eval()))  # 42
```

A few properties follow directly from this setup:

- `Expr` is move-only (`Owned[Expr]` is not `Copyable`). `borrowed_visit`,
  `bottom_up_fold`, and `structural_eq` borrow payloads through
  `ChildHandle.deref` without cloning payloads or touching reference counts.
- Dropping `tree` runs `Owned.__deinit__`, which extracts `Owned[Expr]`
  children via reflection and frees them iteratively with no atomic operations.
- Replacing `Owned[Expr]` with `Indirect[Expr]` adds O(1) DAG sharing and
  enables `bottom_up_fold_memoized` without changing `Eval`.

### Tier 2: One-Layer Typed Folding and Rewriting (`LayeredInductive`)

When a transformation wants recursive children to arrive already replaced by
their folded result type—such as `Add[Int]` during evaluation or
`If[Int, Node[Expr]]` for demand-driven branch selection—or wants persistent
bottom-up rewriting that reuses unchanged nodes by identity, Tier 2 introduces
a `Data` declaration with a one-layer constructor family `Layer[R]`, backed by
`Node[F]` conforming to `LayeredInductive`:

```mojo
import fp
from fp.adt import Cases, Data, Node, Value
from fp.matching import Next


@fieldwise_init
struct Num(Copyable, Equatable):
    var value: Int


@fieldwise_init
struct Add[R: Value](Movable):
    var left: Self.R
    var right: Self.R


@fieldwise_init
struct If[C: Value, B: Value](Movable):
    var cond: Self.C
    var then: Self.B
    var other: Self.B


struct Expr(Data):
    comptime Layer[R: Value] = Cases[Num, Add[R], If[R, R]]


comptime E = Node[Expr]


def evaluate(e: E) -> Int:
    return fp.match(e,
        lambda (n: Num) -> Int: n.value,
        lambda (a: Add[Int]) -> Int: a.left + a.right,
        lambda (c: If[Int, E]) -> Next[E]: Next(c.then if c.cond != 0 else c.other))


def simplify(e: E) -> E:
    return fp.rewrite(e,
        fp.when[lambda (a: Add[E]) -> Bool: a.left == Num(0), lambda (a: Add[E]) -> E: a.right])


def main():
    var zero: E = Num(0)
    var x: E = If(E(Num(1)), E(Add(zero, E(Num(5)))), zero)
    print(evaluate(x))            # 5
    print(evaluate(simplify(x)))  # 5
```

Because `Node[Expr]` refines `InductiveUnion`, every Tier 1 algorithm works on
`Node[Expr]` directly alongside `fp.match` and `fp.rewrite`.

## Core Protocols

To keep both tiers composable without forcing unused requirements onto simpler
types, the contract is factored into small traits:

```mojo
comptime Value = Movable & Deinitable


trait SumView:
    """A closed sum value whose active constructor can be identified and borrowed immutably."""
    comptime Cases: CaseList
    def tag(self) -> Int: ...
    def get[o: ImmOrigin, //, i: Int](ref[o] self) -> ref[o] Self.Cases.Case[i]: ...


trait ChildHandle(Movable, Deinitable):
    """A recognizable recursive child handle with immutable origin-preserving deref."""
    comptime Target: Value
    def deref[o: ImmOrigin, //](ref[o] self) -> ref[o] Self.Target: ...


trait Identifiable:
    """Optional stable allocation identity and sharing check for memoization."""
    def identity(self) -> Int: ...
    def shared(self) -> Bool: ...


trait InductiveUnion(SumView):
    """Tier 1: a finite recursive sum whose structural children are `Self.Child` handles."""
    comptime Child: ChildHandle


trait Data:
    """A one-layer algebraic constructor family parameterized by recursive position `R`."""
    comptime Layer[R: Value]: CaseList


trait LayeredInductive(InductiveUnion):
    """Tier 2: an `InductiveUnion` that also exposes a `Data.Layer[R]` family."""
    comptime Of: Data
```

### Immutable Origin-Preserving Access

Holding a mutable handle variable (`var h = Indirect(x)`) must not allow
mutating shared inductive storage. Both `ChildHandle.deref` and `SumView.get`
bind their returned reference to an explicit `o: ImmOrigin`:

```mojo
var h = Indirect(Lit(1))
h.deref().value = 2  # error: expression must be mutable in assignment
```

For inline `Variant`-backed sums (`Choice`, `Result`, and user-defined
`InductiveUnion` structs), `Cases.project[i](self)` reflects over the owning
struct to locate its unique inline `Cases.Subject` field—rejecting structs with
zero or multiple subject fields at compile time—and returns an immutable
reference tied to `o`.

### Protocol Laws

Generic libraries rely on a small set of behavioral laws rather than assuming a
single physical representation:

- **Case coherence:** `tag()` returns an index `i` in `0..<Cases.count`
  matching the active case, and `get[i]()` borrows `Cases.Case[i]` immutably.
- **Borrow preservation:** References returned by `get` and `deref` cannot
  outlive their source handle or acquire mutability.
- **Structural finiteness:** Safe constructors build a finite acyclic graph;
  published child links are not backpatched.
- **Child correspondence:** Reflection discovers children in declaration and
  container element order, preserving multiplicity (`Add(x, x)` has two child
  occurrences even when memoization evaluates `x` once).
- **Controlled release:** Every owned child edge is released once, and the
  final-owner transition enters iterative worklist teardown.
- **Identity validity (`Identifiable`):** While a handle remains alive during a
  traversal, `identity()` uniquely identifies its allocation and cannot collide
  with a recycled address.

## Recognizable Child Handles and Storage Policies

Because `InductiveUnion` abstracts over `Child: ChildHandle`, different storage
models share the same traversal, equality, and reclamation machinery:

| Representation | Ownership | Refcount | DAG Sharing | `ChildHandle` | `Identifiable` | Conformance |
|:---------------|:----------|:---------|:------------|:--------------|:---------------|:------------|
| `Owned[T]` | Unique, move-only (`take()`) | None | No | Yes | No | Via user `InductiveUnion` |
| `Indirect[T]` | Shared (`ImplicitlyCopyable`) | 32-bit atomic | Yes | Yes | Yes | Via user `InductiveUnion` |
| `Node[F]` | Shared (`ImplicitlyCopyable`) | 32-bit atomic + height + `MAY_SHARE` | Yes | Yes | Yes | `LayeredInductive` |
| `Choice[F]`, `Result`, `ControlFlow` | Inline (`Variant`) | None | No | — | No | `SumView` |

Each representation serves a distinct point in the design space:

- **`Owned[T]`** stores a single heap pointer with no reference-count header,
  supporting move-only payloads, consuming extraction via `take()`, and
  zero-atomic iterative teardown.
- **`Indirect[T]`** wraps `T` in a single atomic-refcounted allocation with
  O(1) sharing and `Identifiable` support, without requiring a `Data.Layer[R]`
  declaration.
- **`Node[F]`** allocates an 8-byte header (a 32-bit atomic reference count, a
  31-bit height up to `2,147,483,647` levels, and bit-31 `MAY_SHARE`) followed
  immediately by only the active constructor, sized to that constructor rather
  than the largest case. Cells are 16-byte aligned; when a type has at most 16
  constructors, the low 4 bits of the handle hold the case tag so dispatch
  reads no memory (wider types store the tag inline in the cell).
- **Inline sums (`Choice[F]`, `Result[T, E]`, `ControlFlow[B, C]`)** conform to
  `SumView` with no heap allocation and participate directly in non-recursive
  `fp.match`.
- **Future handles**, such as arena-backed handles, can conform to
  `ChildHandle` (and optionally `Identifiable`) to reuse all Tier 1 libraries
  unchanged.

Rationale: Different workloads have irreconcilable ownership trade-offs. A
linear AST pass benefits from zero-atomic `Owned[T]`; a persistent compiler IR
needs shared DAGs so 60 nested `Add(x, x)` layers occupy 61 nodes instead of
`2^61 - 1`; and non-recursive sums belong inline in a `Variant`. Centering the
contract on traits and recognizable handles lets all of them interoperate.

## Child Discovery and Ownership

For generic traversal and teardown to work reliably, reflection needs an exact
boundary between recursive child slots and ordinary payload fields.

### Recognized Child Positions

Given an `InductiveUnion` `S` with child handle `H = S.Child`, compile-time
field reflection (`reflect[C].field_types()`) recognizes three child shapes in
[`_reclaim.mojo`][reclaim]:

- `H`: a single structural child.
- `List[H]`: an ordered sequence of structural children.
- `Optional[H]`: an optional structural child.

All other field types are treated as opaque non-recursive payloads. Reflection
never walks internal container buffers (such as `List`'s backing pointer) and
never descends into unrelated user pointers or payload structs. For Tier 2
`Data` declarations, compile-time admission compares `F.Layer[Node[F]]` against
a private sentinel layer and rejects any field depending on `R` outside `R`,
`List[R]`, or `Optional[R]`.

### Semantic Children vs. Physical Ownership

Following the separation between logical recursors and physical reference
scanning in Lean 4:

- **Traversals and folds** follow only semantic children (`S.Child`,
  `List[S.Child]`, `Optional[S.Child]`). A `String` payload or auxiliary handle
  is ordinary payload data, not a recursive child.
- **Destruction** still releases all physical ownership, including ordinary
  payloads. Worklist reclamation bounds native stack depth along recognized
  child links, while non-recursive payload destructors run normally once a
  cell's child handles have been detached.

## Iterative Worklist Reclamation

Iterative teardown has a subtle edge case with shared children. Consider a
repeated-child DAG built by `x0 = Num(0)` and `x(n+1) = Add(x_n, x_n)` where
only the root is retained externally. Every child has reference count 2—both
references owned by the same parent. A naive worklist destructor that only
enqueues fields with `count == 1` skips both fields; releasing the first drops
the count to 1, and releasing the second triggers synchronous recursive
`__deinit__`, overflowing the stack at depth `n`.

To handle repeated children cleanly, `Node[F]`, `Indirect[T]`, and `Owned[T]`
share one reflection-based steal-and-drop-ref worklist in
[`_reclaim.mojo`][reclaim], modeled on Lean 4's `lean_dec_ref_cold` and Rust's
`Arc::into_inner` ownership transfer:

1. When a handle releases the final reference to a cell (or always, for unique
   `Owned[T]`), `__deinit__` enters the iterative worklist. If reflection shows
   that the target type contains no recursive child fields, the worklist is
   elided at compile time and the cell is freed directly.
2. For each cell popped from the pending worklist, reflection inspects the
   active constructor (or the inline `SumView` and direct struct fields for
   `Indirect` and `Owned`):
   - It detaches every child handle out of the cell (zeroing direct child
     slots, popping `List` elements, and taking `Optional` values) *before*
     destroying the remaining payload.
   - For each detached handle, it immediately decrements one reference. In
     `Add(x_n, x_n)`, the first field decrements `2 -> 1` (not queued) and the
     second decrements `1 -> 0` (queued onto the worklist). For `Owned[T]`,
     every non-null detached handle is queued directly with no atomic
     operations.
3. The childless cell's remaining payload is destroyed and its allocation is
   freed before the loop moves to the next pending cell.

Leaf cells allocate no worklist buffer, and both 1,000,000-deep chains and deep
repeated-child DAGs release in constant native stack space.

**Caveat for custom `__deinit__`.** Because `unsafe_deinit_pointee()` runs a
struct's `__deinit__` body and its field destructors as one indivisible step,
library-level iterative teardown must detach child handles *before* invoking
the cell's destructor. Recursive types and constructors using
compiler-synthesized destructors—including those whose non-child payload fields
define custom destructors (such as `String`, `List`, or resource wrappers)—are
unaffected, because non-child field destructors never observe sibling child
fields. However, a custom `__deinit__` written directly on a recursive target
or constructor must not inspect or copy its detached recursive child fields
(`List` and `Optional` child fields appear empty, and direct child handles are
detached and guarded by safe-mode assertions). Custom cleanup should instead be
placed on a non-child payload field; see
[Initial Restrictions and Future Directions](#initial-restrictions-and-future-directions)
for the small reflection predicate that would close this gap statically.

## Generic Traversal, Folding, and Memoization

The same reflection primitives that drive iterative teardown also power generic
traversals across both tiers.

### Tier 1 Generic Algorithms

The algorithms in [`algorithms.mojo`][algorithms] depend only on
`fp.adt.protocols` and private traversal and memo helpers; they have no
knowledge of `Node`, `Choice`, `Indirect`, `Owned`, or `Data`:

- **`borrowed_visit(root, visitor)`** performs pre-order iterative DFS,
  passing each active constructor to
  `BorrowVisitor.visit[C](mut self, ref payload: C) raises Error` by immutable
  borrow.
- **`bottom_up_fold(root, handler)`** and **`bottom_up_fold_mut(root, handler)`**
  perform post-order iterative folds, passing each borrowed constructor along
  with a borrowed `Span[Result]` of its folded child results. `FoldHandler.fold`
  takes `mut self` so stateful algebras (counters, interners, diagnostics) need
  no interior mutability, and `comptime Error: Value = Never` propagates typed
  errors while unwinding pending frames and partial results cleanly.
  Fixed-arity unions lower onto compact 16-byte frames with inline right-leaf
  evaluation, stack `Array` spans for arity 1 and 2, and single-suspending-case
  tag elision; unions with `List` or `Optional` children use a 24-byte cursor
  frame.
- **`bottom_up_fold_memoized(root, handler)`** and
  **`bottom_up_fold_memoized_mut`** provide explicit opt-in DAG memoization
  gated at compile time on `S.Child: Identifiable` and `H.Result: Copyable`,
  evaluating each shared child at most once per invocation.
- **`structural_eq(a, b)`** compares two values iteratively, requiring every
  non-child field to conform to `Equatable`. When `S` or `S.Child` conforms to
  `Identifiable`, equal identities short-circuit immediately without descending
  into shared subgraphs.

### Tier 2 Matching and Rewriting

In [`_engine.mojo`][engine], `fp.match` and `fp.rewrite` verify constructor
membership, field modes (raw stored child vs. folded result), exhaustiveness,
clause reachability, result and error agreement, and context types at compile
time, then lower statically into one of three executors:

1. **Inline borrowed dispatch** handles non-recursive subjects (`Choice`,
   `Result`, `ControlFlow`, `Ior`, any `SumView`, `Optional`, tuples, and
   ordinary values) as well as single-`Node` matches that neither fold any
   recursive field nor return `Next`, allocating no frame stack.
2. **Fixed-arity fast path** is selected at compile time whenever there is no
   `rewrite`, no `Next`, no `fp.when` guards, and every folded field is a
   direct `Node[F]` child:
   - The root's cached height `h` bounds frame depth (`<= h - 1`) and value
     depth (`<= (max_arity - 1) * (h - 1)`) upfront. Trees up to height 64 use
     a pinned inline stack slab (capped at 2 KB for values) with zero heap
     allocations; deeper trees perform one exact upfront allocation. Both run
     the same unchecked-push loop with no capacity checks or reallocations.
   - When unmemoized with at most 8 constructors and folded arity at most 2,
     the 1-bit child ordinal packs into bit 3 of the 16-byte-aligned handle
     word (8 bytes per frame), dispatching resume states on the low 4 bits of
     the frame word with the final suspending constructor as an unconditional
     `else`.
   - Leaf right children evaluate inline, and the most recent child result
     stays in a local accumulator register.
3. **General iterative loop** supports `fp.when` guards, height-checked `Next`
   continuations, `List` and `Optional` folded fields, and persistent
   `fp.rewrite` with unchanged-parent identity reuse, pruning non-suspending
   constructors from resume dispatch.

### Library-Controlled Memoization

Memoization changes evaluation counts for effectful callbacks and requires
`Copyable` results, so memoization policy is kept explicit and separate from
traversal:

- **Tier 1** makes memoization opt-in (`bottom_up_fold` vs.
  `bottom_up_fold_memoized`).
- **Tier 2** preserves `fp.match`'s automatic DAG memoization for `Copyable`
  results while avoiding its cost on strict trees through two shared
  mechanisms:
  - **`MAY_SHARE` strict-tree bit:** Because `Node[F]` is immutable and
    acyclic, any internal sharing within `root` has a lowest common ancestor
    whose construction observed `count > 1` or `MAY_SHARE == 1` on a direct
    child. Bit 31 of the height word records this during the existing header
    load in `Node.__init__`. Checking this bit once at entry dispatches strict
    trees to the unmemoized loop with zero per-node refcount reads (matches
    with `Next` remain memoized because a continuation can jump to an external
    DAG).
  - **Out-of-line pointer memo table ([`_memo.mojo`][memo]):** When memoization
    is active, the traversal loop carries only an 8-byte null pointer until the
    first shared node is stored (0 bytes when unmemoized), delegating lookup,
    insertion, and cleanup to `@no_inline` helpers over an append-only
    Fibonacci-hashed open-addressed table supporting arbitrary `Int` identities
    (including `0` for arena-indexed handles). Owned `Next` targets bypass
    memoization, and any shared descendant cached while an owned `Next` subtree
    is active is pinned until the match returns so freed ephemeral cells cannot
    suffer ABA address reuse.

## Integration with `EnumLike` and Pattern Matching

The [`enums.md`](enums.md) proposal defines `EnumLike` with:

```mojo
# FIXME: Prefer an interior origin so payload refs preserve subject
# mutability cleanly.
def _unsafe_get_enum_payload[
    id: Int
](ref self) -> ref[self] TypeList[Self._enum_case_types]()[id]:
    ...
```

Currently, `ref[self]` is mutable whenever the handle variable is mutable,
which is unsound for shared immutable handles such as `Indirect`, `Node`, or a
future shared inductive enum. Updating `EnumLike` (or the upcoming `UnionLike`
/ `SumType` trait) to provide immutable origin-preserving projection—for
example, through `comptime _enum_payloads_are_mutable: Bool = True` or an
`ImmOrigin` borrow accessor—lets native enums and unions satisfy `SumView`
directly.

With that single change in place:

- `SumView` becomes a thin adapter or alias over native union metadata,
  removing the manual `tag()` and `get()` methods from user-defined
  `InductiveUnion` types.
- Shallow native `match`, `if case`, and `while case` work on inductive values
  without triggering recursion, while recursive operations compose through
  `InductiveUnion` libraries.

## Prototype and Measurements

The complete design—Tier 1 protocols, `Owned[T]`, `Indirect[T]`, `Node[F]`,
shared worklist release, generic algorithms, pointer memoization with
`MAY_SHARE`, and the specialized `fp.match` engine—is implemented on Mojo 1.2.0
(`2016d0cd`) in [FP Mojo (`60f1960`)][fp].

### AOT `-O3` Benchmarks (Linux x86-64, Mojo 1.2.0)

Measured with `tests/benchmarks/bench_match.mojo` and
`tests/benchmarks/bench_node.mojo` (paired alternating runs, 9 samples per
median, checksum-verified against hand-written native recursion and native
`ArcPointer`). Ratios are `library / native`:

| Benchmark | Workload | Baseline (`main`) | Revised (`60f1960`) |
|:----------|:---------|------------------:|--------------------:|
| `match_balanced` | 9,556-node balanced `BenchExpr` tree (`Num`/`Add`/`Neg`, depth 18) | `4.44×` | `1.03–1.07×` (`12.3–13.0 µs` vs `11.7–12.6 µs`) |
| `match_chain` | 10,000-deep left-leaning chain | `1.43×` | `0.34–0.35×` (`28.7–39.2 µs` vs `84.1–113.7 µs`) |
| `match_large` | 262,143-node full binary tree | `4.40×` (`1,644 µs`) | `1.16–1.17×` (`426 µs` vs `364 µs`) |
| `node_revisions` | 32 path-copy edits + match + drop on 65,535-node shared DAG | `2.17×` (`15.41 ms`) | `0.93–0.96×` (`6.31–6.54 ms` vs `6.59–6.83 ms`) |
| `node_drop` | Drop 262,143-node binary tree | `0.88×` (`8.51 ms`) | `0.60–0.61×` (`5.86–5.92 ms` vs `9.67–9.84 ms`) |
| `node_traverse` | Pre-order visit over 262,143-node binary tree | — | `0.49–0.54×` (`0.68–0.71 ms` vs `1.31–1.33 ms`) |
| `rewrite_balanced` | Bottom-up persistent rewrite over 9,556-node tree | `1.39×` | `1.09–1.40×` |

In `match_large`, LLVM applies accumulator tail-recursion elimination to integer
addition in the hand-written `node_sum` baseline, halving its recursive calls;
the general bottom-up matcher preserves left results across non-leaf right
children to support non-associative and owning clauses. On
[`test_match_many_clauses.mojo`][test-many] (16 constructors, 16 clauses),
total AOT `-O3` `.text` size is `29,024` bytes.

### Validation Matrix

| Property | Verified By ([FP Mojo `60f1960`][fp]) |
|:---------|:--------------------------------------|
| Tier 1 `InductiveUnion` over `Owned`, `Indirect`, and `Node` | [`test_inductive_protocol.mojo`][test-inductive] (`-O0`, `-O3`, AOT ASAN) |
| Move-only recursive trees and stateful `mut` folds | [`test_inductive_protocol.mojo`][test-inductive] |
| Typed error propagation and leak-free unwind (ASAN) | [`test_inductive_protocol.mojo`][test-inductive], [`test_match_errors.mojo`][test-errors] |
| 1,000,000-deep chain and repeated-child DAG teardown | [`test_match_cleanup.mojo`][test-cleanup], [`test_node_dag_release.mojo`][test-dag-release] (AOT ASAN) |
| `MAY_SHARE` strict-tree proof, zero-id memo table, `Next` ABA safety, ternary fast path | [`test_inductive_protocol.mojo`][test-inductive] |
| Immutable `deref`, ambiguous `Cases.project`, `Copyable` memo, `Equatable` eq | [`tests/compile_fail/inductive_*.mojo`][compile-fail-dir] (5/5 fixtures) |
| Unified `SumView` matching (`Choice`, `Result`, `ControlFlow`, `Ior`, user sums) | [`test_match_single.mojo`][test-single], [`test_match_tuples.mojo`][test-tuples], [`test_inductive_protocol.mojo`][test-inductive] |
| 16-clause scaling and exhaustiveness | [`test_match_many_clauses.mojo`][test-many] |

### Running the Prototype

```bash
git clone https://github.com/Spellbound-Mojo/fp_mojo.git
cd fp_mojo
git checkout 60f19604b8548ae591ae37037ee568cea47ff1ec
pixi run mojo run -I src --Werror tests/runtime/test_inductive_protocol.mojo
pixi run mojo run -I src --Werror tests/ownership/test_node_dag_release.mojo
pixi run mojo run -I src --Werror tests/ownership/test_match_cleanup.mojo
pixi run python scripts/compile_fail.py --filter inductive
pixi run mojo build -I src -O3 tests/benchmarks/bench_match.mojo -o /tmp/bench_match && /tmp/bench_match
pixi run mojo build -I src -O3 tests/benchmarks/bench_node.mojo -o /tmp/bench_node && /tmp/bench_node
```

## Initial Restrictions and Future Directions

Starting from a narrow library core keeps both the language surface and the
adoption path simple:

- Initial child reflection covers `Self.Child`, `List[Self.Child]`, and
  `Optional[Self.Child]`. Extending the same adapters to
  `Dict[K, Self.Child]` and fixed tuples can follow once iteration order, key
  copyability, and rebuilding semantics are settled.
- **Custom `__deinit__` detection:** Current compile-time reflection cannot
  distinguish a user-defined `__deinit__` from a compiler-synthesized
  destructor when a struct contains non-trivial fields (such as `String` or
  child handles). Adding a small reflection predicate such as
  `reflect[T].has_custom_deinit()` would allow iterative handles to either
  reject custom destructors directly on recursive targets at compile time or
  automatically fall back to standard recursive destruction, eliminating the
  detached-child caveat statically while preserving O(1)-stack teardown for all
  synthesized-destructor types.
- Once `EnumLike` / `UnionLike` exposes immutable payload projection (as
  outlined above), the core traits (`InductiveUnion`, `ChildHandle`,
  `Identifiable`) and canonical handles (`Owned[T]` / `Indirect[T]`, or
  equivalents layered over standard smart pointers) can move into the standard
  library so independent libraries share one interoperable contract.

### Future consideration: Syntactic sugar and consuming reuse

None of the functionality in this proposal requires new keywords. Once the
library protocol and native union integration settle, optional extensions can
layer directly on top:

- **Recursive union declarations (`indirect case`):** Surface syntax lowering
  onto a native union conforming to `InductiveUnion` with a recognizable handle
  (`Indirect[Self]`, `Owned[Self]`, or compact `Node`-style storage) rather
  than introducing a separate compiler-owned runtime.
- **Structural `match recursive` / `recur`:** Statement-level structural
  recursion with compiler-checked Maranget exhaustiveness, static descent
  verification, and coroutine-style arm splitting, targeting the same
  `InductiveUnion` contract and explicit-stack model.
- **Consuming and copy-on-write transformations:** A separate, opt-in
  capability for exclusivity-checked in-place reuse (Perceus / Lean 4 style),
  kept distinct from the immutable borrowed base contract so sharing and
  identity-based memoization remain sound.

## Alternatives Considered

- **Compiler-only `inductive enum` with a single mandatory ARC representation.**
  An earlier draft proposed a compiler-managed `inductive enum` with one
  reference-counted layout. Moving to a trait-and-reflection protocol supports
  move-only `Owned[T]` trees, shared `Indirect[T]` / `Node[F]` DAGs, and future
  arena handles under one contract without adding a new compiler runtime.
- **Requiring `Data.Layer[R]` on every inductive type.** Many recursive
  operations—visitors, structural equality, hashing, serialization, and generic
  folds taking `Span[Result]`—do not need a parameterized constructor family.
  Keeping `InductiveUnion` free of `Data.Layer[R]` and layering
  `LayeredInductive` on top serves both use cases cleanly.
- **Requiring `Copyable` or `Identifiable` on `InductiveUnion`.** Gating
  memoization on `Child: Identifiable` and `Result: Copyable` lets move-only
  `Owned[T]` trees still participate in stack-safe teardown, visits, folds, and
  equality.
- **Implicit memoization in Tier 1.** Memoizing shared nodes is observable for
  stateful handlers. Tier 1 keeps memoization explicit (`bottom_up_fold` vs.
  `bottom_up_fold_memoized`), while Tier 2 preserves `fp.match`'s existing
  automatic memoization and avoids its runtime overhead on strict trees via
  `MAY_SHARE`.
- **Default copy-on-write mutation on shared handles.** Mutating through shared
  handles requires per-node exclusivity checks and interacts with pointer-keyed
  memoization. Keeping `ChildHandle.deref` strictly `ImmOrigin` preserves
  immutability by default while leaving room for an explicit consuming or
  copy-on-write capability later.

## References

- **Forum feedback:** Chris Lattner, [Companion Proposal: Inductive Enums and Structural Recursion (Post 15)][chris-feedback] (Nov 8, 2026)
- **Mojo Enums and Unions Proposal:** [`enums.md`](enums.md)
- **Mojo Pattern Matching Proposal:** [`pattern-matching.md`](pattern-matching.md)
- **FP Mojo Prototype (`60f1960`):** [Repository tree][fp] ([`protocols.mojo`][protocols], [`indirect.mojo`][indirect], [`data.mojo`][data], [`_reclaim.mojo`][reclaim], [`_memo.mojo`][memo], [`algorithms.mojo`][algorithms], [`_engine.mojo`][engine], [`matching.md`][architecture])
- **Counting Immutable Beans:** Sebastian Ullrich and Leonardo de Moura, IFL 2019 / 2020 ([arXiv:1908.05647](https://arxiv.org/abs/1908.05647))
- **Perceus:** Alex Reinking, Ningning Xie, Leonardo de Moura, and Daan Leijen, *Perceus: Garbage Free Reference Counting with Reuse*, PLDI 2021 ([doi:10.1145/3453483.3454032](https://doi.org/10.1145/3453483.3454032))
- **Lean 4 runtime:** Iterative reference-counted object release ([`src/runtime/object.cpp`](https://github.com/leanprover/lean4/blob/3e00134f7966ba8eb89c8e50c88c3b2c4e5d44a7/src/runtime/object.cpp))
- **Rust `Arc::into_inner`:** Iterative teardown pattern ([`std::sync::Arc::into_inner`](https://doc.rust-lang.org/std/sync/struct.Arc.html#method.into_inner))

[chris-feedback]: https://forum.modular.com/t/companion-proposal-inductive-enums-and-structural-recursion/3570/15
[fp]: https://github.com/Spellbound-Mojo/fp_mojo/tree/60f19604b8548ae591ae37037ee568cea47ff1ec
[protocols]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/src/fp/adt/protocols.mojo
[indirect]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/src/fp/adt/indirect.mojo
[data]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/src/fp/adt/data.mojo
[reclaim]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/src/fp/adt/_reclaim.mojo
[memo]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/src/fp/adt/_memo.mojo
[algorithms]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/src/fp/adt/algorithms.mojo
[engine]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/src/fp/matching/_engine.mojo
[architecture]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/docs/content/architecture/matching.md
[test-inductive]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/tests/runtime/test_inductive_protocol.mojo
[test-errors]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/tests/runtime/test_match_errors.mojo
[test-cleanup]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/tests/ownership/test_match_cleanup.mojo
[test-dag-release]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/tests/ownership/test_node_dag_release.mojo
[test-single]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/tests/runtime/test_match_single.mojo
[test-tuples]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/tests/runtime/test_match_tuples.mojo
[test-many]: https://github.com/Spellbound-Mojo/fp_mojo/blob/60f19604b8548ae591ae37037ee568cea47ff1ec/tests/runtime/test_match_many_clauses.mojo
[compile-fail-dir]: https://github.com/Spellbound-Mojo/fp_mojo/tree/60f19604b8548ae591ae37037ee568cea47ff1ec/tests/compile_fail
