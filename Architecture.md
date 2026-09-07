# Architecture

This page describes the real compiler pipeline as implemented in
`compiler/src/`, not an idealized diagram — every stage below is a named
file you can open, and [`compiler/src/INDEX.md`](https://github.com/kannamma-labs/nirdosha/blob/main/crates/compiler/src/INDEX.md)
is the maintained structural index into the largest of them (line numbers
for every major function).

## The grammar

The parser (`compiler/src/parser.rs`) is **hand-written recursive descent
with strictly one token of lookahead and no backtracking, anywhere** — the
operational definition of **LL(1)**. Binary-operator precedence is handled
by a precedence-climbing chain (`parse_logic_or → parse_logic_and →
parse_equality → parse_comparison → parse_additive → parse_multiplicative →
parse_unary`), not left-recursive grammar rules — that's what keeps the
expression grammar LL(1)-parseable without a transformation step.

### Why LL(1) is the property that matters, not an implementation detail

LL(1) parseability is a **decidable, checkable property of the grammar
itself** — not a claim about code style. It's the property that makes
grammar-constrained decoding possible: a sampler can walk the same grammar
alongside the model's token stream and mask out every token that would
violate it, guaranteeing the *sampler*, not the model's judgment, keeps
generation syntactically valid. See [LLM Integration](LLM-Integration) for
how this becomes a shipped GBNF artifact.

### Independent cross-checks

Nirdosha's grammar claims are verified by **external tools**, not just
asserted by re-reading the hand-written parser:

- **`grammar_check/`** feeds the grammar to `lalrpop`, an independent
  LALR(1) generator. This cross-check found something real: because the
  language has **no statement separator** (no semicolons, no significant
  newlines), the grammar as an abstract CFG is ambiguous wherever a token
  could either extend an expression or start a new statement. The parser
  resolves every such case with one deterministic rule — **always extend
  the current expression over ending the statement** (shift over reduce,
  no exception) — so `return x` followed on the next line by `-y` parses
  as `return (x - y)`, not as two statements. The hand-written parser is
  unambiguous; the bare CFG is not, without this rule stated explicitly —
  a distinction only visible by running a second tool against it.
- **`grammar_export/`** hand-translates the grammar to **GBNF**
  (`compiler/nirdosha.gbnf`), validated two ways: by `llama-cpp-gbnf` (the
  real llama.cpp parser, which caught a real bug during writing), and by
  running a corpus — every shipped `.nir` example plus rejection cases —
  through the GBNF and confirming it accepts/rejects exactly what the real
  compiler does.

### EBNF shape

Top-level: `item ::= fn_decl | struct_decl | enum_decl | screen_decl |
dashboard_decl`. The full EBNF lives in
[`GRAMMAR.md`](https://github.com/kannamma-labs/nirdosha/blob/main/docs/GRAMMAR.md).
Notable choices: no statement separators (see above); keyword-heavy over
symbol-heavy syntax (aids LLM reliability); construction is an ordinary
call (a `struct`'s name is its own positional constructor via `Expr::Call`,
not a separate literal form); contextual keywords (`field`, `action`,
`tile`, `chart`, `role`, `claim`) match only in their leading slot, staying
ordinary identifiers everywhere else.

## The compilation pipeline

Every subcommand but `emit-ast` (`main.rs::typecheck_and_own`) runs the
same shared pipeline before doing anything backend-specific:

```
source.nir
    │
    ▼
parser.rs          hand-written LL(1) recursive descent → AST (ast.rs)
    │
    ▼
typeck.rs           whole-program type checking (~3,461 lines)
    │               • two namespaces: type names vs. callable names
    │               • struct/enum exhaustiveness in `match`
    │               • effect(...) inference and mismatch detection
    │               • validate_fragment(): typecheck one expression
    │                 fragment in a given variable-type context —
    │                 the agent-facing incremental-validation primitive
    ▼
ownership.rs        affine/linear ownership checking (~848 lines)
    │               • move-tracking scope stack, branch-uniform cleanup
    │                 (an affine value moved on only *some* branches is
    │                 rejected everywhere after that point)
    │               • compute_free_map(): the deliverable codegen consumes
    │                 to know exactly which nir_free to emit, where
    ▼
refine.rs  +  smt.rs     bounds proving, tiered (~675 + ~697 lines)
    │               • Tier 1 (refine.rs): interval/range analysis —
    │                 always available, no external solver dependency
    │               • Tier 2 (smt.rs): real Z3-backed proof for facts
    │                 Tier 1 can't decide
    │               • codegen elides a runtime guard if *either* tier
    │                 already proved it safe; otherwise a guard is
    │                 inserted — never a silent gap
    ▼
   ┌────────────────────────┴────────────────────────┐
   ▼                                                  ▼
codegen.rs (AOT, ~5,086 lines)              interpreter.rs (~5,000 lines)
• check_supported(): walks the whole        • runs everything, including every
  program and rejects — by name, with        interpreter-only construct (spawn/
  a stated reason — anything not yet         chan/sandbox/db/transact/workflow/
  compiled, rather than mis-compiling it     identity — see Honest Scope)
• emits real LLVM IR via a hand-rolled       • eval_expr(): the one expression
  Codegen driver, then invokes clang/        evaluator (no scalar/aggregate
  the linker for a native binary             split needed without LLVM
• fully unrolls Vector/Matrix ops at         registers)
  compile time (the linalg speed story,      • DeadlockRegistry: real wait-for-
  see Benchmarks)                             graph tracking over join edges,
                                              plus the coarser recv fallback
```

Two more passes sit alongside this core pipeline:

- **`ui_gen.rs`** (~963 lines) — reads the *typed* program (it needs
  resolved struct fields and function signatures) and derives the CRUD +
  dashboard manifest `nirdosha serve`/`emit-ui` render. See
  [The UI Engine](UI-Engine).
- **`serve.rs`** (~957 lines) — the actual HTTP server and the **real**
  security boundary: `redact_gated_fields`/`check_edit_gates`/
  `check_field_validations` enforce `screen` DSL role/claim/format rules
  server-side on every request, independent of whatever the client-side
  renderer shows.

## Why "reject, don't mis-compile" is an architectural rule, not a policy

`codegen.rs::check_supported` is the single gate every not-yet-compiled
construct passes through, and its purpose is structural: **grep this
function for the ground-truth "what compiles vs. interpreter-only" list —
don't trust prose docs, including this wiki, to be perfectly in sync with
it.** A program using an interpreter-only builtin gets a named compile
error from `nirdosha build`/`emit-llvm`, not a silently wrong binary. For
an agent, this converts "did my program actually compile the way I
intended" from a trust question into a checkable one: the failure mode for
an unsupported construct is a structured diagnostic naming the construct,
identical in shape to any other compile error (see
[LLM Integration](LLM-Integration)).

## Runtime kernels

`runtime_kernels.rs` (~825 lines) compiles as an isolated
`rustc --crate-type staticlib` (no `--extern`), statically embedded into
`codegen.rs` via `include_bytes!` and linked into every compiled binary —
so a compiled Nirdosha program has **no runtime dependency on the compiler
installation that produced it**. It carries the C-ABI surface `codegen.rs`
calls by name (`nir_det`, `nir_tcp_connect`, `nir_sha256_hex`,
`nir_rand_f64`, `nir_alloc`/`nir_free`, ...) plus a from-scratch SHA-256
implementation bit-verified against the standard's own test vectors — the
same "native call costs what inlined IR costs" reasoning that justifies
calling `libm`/`printf` directly rather than reimplementing them in IR.

## Further reading

- [`compiler/src/INDEX.md`](https://github.com/kannamma-labs/nirdosha/blob/main/crates/compiler/src/INDEX.md) —
  line-numbered index of every major struct/function in the largest source
  files; the durable ground truth when this page's summary drifts.
- [`GRAMMAR.md`](https://github.com/kannamma-labs/nirdosha/blob/main/docs/GRAMMAR.md) —
  the full EBNF.
- [`LANGUAGE.md`](https://github.com/kannamma-labs/nirdosha/blob/main/docs/LANGUAGE.md) —
  the authoritative feature reference (see also [Language Features](Language-Features)).
