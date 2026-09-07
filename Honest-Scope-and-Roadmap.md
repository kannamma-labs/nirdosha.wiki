# Honest Scope & Roadmap

This page states what's real and checkable today vs. what's aspirational,
following the project's own discipline (see `goal.md`'s "Honest
correction" notes referenced in [Design Philosophy](Design-Philosophy)).

> **2026-09 note**: this page used to frame the middle tier as
> "interpreter-only." The tree-walking interpreter was removed entirely
> since then — there is no interpreted fallback left at all, so that
> category is now **"not currently running in any form"**, a strictly
> worse statement than "falls back to the interpreter," not a renaming
> of the same thing. Some items that used to sit in that middle tier
> (`spawn`/`thread`/`chan`, identity/`check_role`) have since moved to
> **Shipped** with real native codegen; others (`sandbox`, `db`/`json`/
> `http`/`mq`, `transact`, `workflow`) haven't yet. The three lists below
> reflect that, current as of this edit — check
> [`PUBLIC_ROADMAP.md`](https://github.com/kannamma-labs/nirdosha/blob/main/docs/PUBLIC_ROADMAP.md)
> for anything more recent than this page.

## Shipped and checkable — real, compiled, native codegen

Ownership/affine types (`box`/`&`/`froze`, no GC), concurrency primitives
compiled to native code (`spawn`/`thread`/`chan`, no mutex in the
language, a real admission-controlled runtime kernel backing them, a
dynamic deadlock detector that aborts rather than hangs), effects
inference, `struct`/`enum`/`match`/generics, `Option`/`Result` prelude,
`Vector`/`Matrix` linalg, `str`/`tcp`/`connect`/`listen`/`accept`/`file`,
deterministic RNG (`rand_seed`/`rand_f64`/`rand_gaussian`), real identity
(`check_role` producing an unforgeable `RoleView`, field-level
`requires(role/claim: ...)` masking, function-level `requires(...)` +
`acquire`), `nfr(...)` (compiled APM-kernel tracking), the **static** UI
engine (`emit-ui` — no live server; see [The UI Engine](UI-Engine)), UI
catalog extensibility (`render: "chart"`'s grammar-of-graphics config and
Cargo-discovered UI-plugin components — see [The UI Engine](UI-Engine)'s
"Extending the catalog"), project scaffolding (`init`), the GBNF
artifact, the benchmark harness.

## Not currently running in any form

`sandbox`, every `db`/`json`/`http`/`https`/`mq` builtin, `transact`,
`workflow`, and the live (server-backed) half of the UI engine —
designed, documented, and (for most of these) previously interpreter-
backed and verified working in that form, but with the interpreter
removed and native codegen not yet reaching them, none of this runs in
*any* form right now, compiled or otherwise. `struct`/`enum`/`match` over
*affine-containing* payloads is the one purely-language-level gap in this
list, not an I/O builtin. None of these is in `codegen.rs`'s builtin
allowlists, so `nirdosha build`/`emit-llvm` names the specific
unsupported construct and stops, rather than silently mis-compiling it —
a program that never actually uses one compiles and runs normally. See
[Architecture](Architecture)'s note on `check_supported` — grep that
function for the current ground truth, not this list, if the two ever
drift, and treat `workflow`'s status here as especially likely to be
stale by the time you're reading this (see
[Language Features](Language-Features)'s own caveat on that section).

## Aspirational, not built

Row 10's full ambition (reproducible builds, content-addressed source,
capability manifests at the kernel boundary, a signed provenance chain) —
a future implementation pass extending the deterministic-RNG foundation,
not a current claim. See [Design Philosophy](Design-Philosophy) row 10.

## Open follow-ups

- Per-size monomorphization of the `det`/`kalman` runtime kernels (see
  [Benchmarks](Benchmarks) for the performance gap this would close).
- `crates/bench/`'s real-LLM integration (see [LLM Integration](LLM-Integration) —
  the harness ships with mock models today).
- A CLI-exposed JSON diagnostic mode — the internal `Diagnostic` type is
  real and structured; there's no `--format=json`-shaped flag surfacing
  it today (see [LLM Integration](LLM-Integration)).
- UI DSL's `paginate`/`searchable`/`sortable` DSL keys remain parsed but
  inert — real sorting/search/pagination existed unconditionally per
  struct via a live server route before the interpreter's removal; that
  route doesn't exist right now (see [The UI Engine](UI-Engine)).
- A UI-plugin component only ever contributes a single `layout` widget
  kind today, not a full typed catalog entry (a new chart mark/control
  type, a GBNF fragment) — see [The UI Engine](UI-Engine)'s "Extending
  the catalog".
- Cargo-driven discovery for *native builtins* (a different, harder
  problem than the UI-component discovery above, since a native builtin
  crosses a real ABI boundary that needs building and linking) remains
  unbuilt.
- The agent-facing HTTP API ([`nirdosha-agent-api.md`](https://github.com/kannamma-labs/nirdosha/blob/main/docs/nirdosha-agent-api.md))
  is a design spec — no server implementing any of it exists right now
  (see [LLM Integration](LLM-Integration)).

For precise syntax and semantics, the compiler sources under
[`crates/compiler/`](https://github.com/kannamma-labs/nirdosha/tree/main/crates/compiler)
are the authoritative reference.

## Where the live roadmap lives

- [`PUBLIC_ROADMAP.md`](https://github.com/kannamma-labs/nirdosha/blob/main/docs/PUBLIC_ROADMAP.md) —
  the scannable version.
- [`ROADMAP.md`](https://github.com/kannamma-labs/nirdosha/blob/main/docs/ROADMAP.md) —
  the full internal tracker with verification detail.
