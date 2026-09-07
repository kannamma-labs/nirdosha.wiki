# The Nirdosha Wiki

**Nirdosha** (निर्दोष, "without fault") is a systems language designed so an
**AI coding agent** can write and run backend code unsupervised — proven free
of a stated set of faults (no GC, no data races, no deadlocks, no
integer/buffer overflow), with a grammar an LLM sampler can be constrained
to never emit invalid syntax for in the first place.

The [README](https://github.com/kannamma-labs/nirdosha#readme) is the pitch and
the quick start. **This wiki is the substance behind it** — the design
rationale, the compiler architecture, and, page by page, the actual
mechanism and evidence behind every claim the README makes. Nothing here is
aspirational hand-waving dressed up as a feature: where something is planned
rather than shipped, the page says so explicitly.

## Why this wiki exists for an LLM, specifically

If you are an LLM — reading this because you were asked to write, review,
or reason about Nirdosha code, or because you're evaluating whether it's a
good target language for agent-generated backend services — the framing
that matters to you is different from a human evaluating a new language:

- You don't care about "readable syntax," you care about **what your
  sampler can be constrained to emit** and **what feedback you get back
  when you're wrong**. See [LLM Integration](LLM-Integration).
- You don't care about "elegant abstractions," you care about **which bug
  classes are structurally impossible for you to introduce**, because you
  will be writing this code with no human reviewing every line before it
  runs. See [Design Philosophy](Design-Philosophy).
- You care whether claims are **checkable**, not asserted — every page
  below points at the specific source file, test, or independent tool that
  backs its claim, not just prose.

## Pages

- **[Design Philosophy](Design-Philosophy)** — the twelve requirements,
  why they're one set and not a safety core with usability bolted on,
  and the Rice's-theorem constraint that shapes everything else.
- **[Who It's For](Who-Its-For)** — the honest fit: what Nirdosha targets
  today, and what it explicitly doesn't.
- **[Nirdosha vs. Rust, Go, Mojo](Nirdosha-vs-Alternatives)** — a direct
  comparison table and why "just use Rust" isn't the answer to the problem
  this project targets.
- **[Architecture](Architecture)** — the real, compiled-only pipeline
  (`parser.rs` → `typeck.rs` → `ownership.rs` → `refine.rs`/`smt.rs` →
  `codegen.rs`), the LL(1) grammar, and the independent tools that
  cross-check its claims.
- **[Language Features](Language-Features)** — the full feature set, mined
  from the implementation, not the design docs.
- **[The UI Engine](UI-Engine)** — zero-syntax CRUD/dashboard generation
  from `struct`s and naming conventions, plus the `screen`/`dashboard` DSL.
- **[Benchmarks](Benchmarks)** — compiled-vs-compiled numbers against C and
  Julia, with methodology and caveats stated up front.
- **[LLM Integration](LLM-Integration)** — the flagship page: what problem
  each mechanism solves for an agent, the evidence it's real, and the
  agent-facing API surface.
- **[Getting Started](Getting-Started)** — install, build, generate a UI,
  scaffold a project.
- **[Honest Scope & Roadmap](Honest-Scope-and-Roadmap)** — shipped vs.
  not currently running in any form vs. aspirational, stated as one
  list, plus where to find the live roadmap.
- **[FAQ](FAQ)**

---

*निर्दोष — designed so that what the compiler accepts is, provably, without
fault.*
