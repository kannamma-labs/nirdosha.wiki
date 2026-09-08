
> *"Good artists copy, great artists steal."*
> — attributed to Pablo Picasso

A language is as good as its ecosystem. Not its syntax, not its type system, not its compiler's cleverness — its **ecosystem**. Every real program eventually needs a database driver, a TLS stack, a JWT library, a charting widget. Nobody writes those from scratch, and nobody should. The languages that endure are the ones that can stand on a mountain of existing, battle-tested work.

This is why Nirdosha's most important design decision has nothing to do with Nirdosha the language — and everything to do with **Rust the ecosystem**.

---

# Rust Parity

## The claim, in plain terms

**Nirdosha can do anything Rust can do.**

That sounds grand, so let's be precise about what it actually means. Nirdosha doesn't compile to Rust — its code generator emits LLVM IR directly (see **Architecture**). But every real-world thing a compiled `.nir` binary can do — talk to a database, make an HTTP request, verify a token — is, underneath, an ordinary Rust crate wrapped in a thin C-ABI shim.

Which leads to the useful version of the claim:

> **If a capability exists as a Rust crate — or as a C library Rust can bind to — it is reachable from Nirdosha by design, not by luck.**

And the corollary:

> Anything Nirdosha *can't* do today is a **wiring gap**, not a wall. Wiring gaps are named, tracked, and fixable.

A word of caution before you quote this page: this is a narrower claim than "Nirdosha supports everything Rust supports." It doesn't. Read **The fine print** below first.

---

## Why this works: two extension points, one mechanism

### 1. Runtime kernels — first-party (`crates/runtime-kernels/`)

This whole story rests on **ADR-0003**, and it's worth telling because it started as a failure.

Originally, `runtime_kernels.rs` was compiled with a bare `rustc --crate-type staticlib` invocation. No `Cargo.toml`, no dependency resolution. That meant the file couldn't depend on *anything* — including crates the compiler itself already used.

The concrete casualty: `Ty::Dec128` stayed interpreter-only long after the simpler builtins had been compiled. Not because calling `rust_decimal` was difficult. Because it was **structurally impossible** — the file simply had no way to declare a dependency.

ADR-0003 fixed this by making runtime-kernels a real Cargo package:

- built via `cargo rustc ... -- --print=native-static-libs`
- embedded into the compiler with `include_bytes!`
- linked into every compiled binary — so a compiled `.nir` program has **no runtime dependency** on the compiler installation that built it

The ADR states the consequence directly: *any future compiled-path kernel that genuinely needs a crates.io dependency now has a place to add it, instead of hitting the same wall dec128 did.*

`rust_decimal` was the proof of concept. The Track B kernels — `tokio-postgres`, `redis`, `rusqlite`, `native-tls` with vendored openssl, `jsonwebtoken` — are the same door, opened wider. Each one is just an ordinary `[dependencies]` line. None of them is a special case the compiler had to be individually taught about.

### 2. Native plugins — third-party (`crates/compiler/src/plugin.rs`)

**RFC 0005** extends the same mechanism to *anyone else's* Rust code.

- `Ty::Handle` is a compiler-enforced **affine type**: a plugin can hand back a stateful resource, and Nirdosha's ownership checker tracks it with the same no-use-after-free discipline it applies to its own `box T`.
- `NativePluginBuiltin` lets a plugin's scalar-only builtin be called **directly from compiled native code** — no interpreter involved. This is the same mechanism `codegen.rs` already used for its own kernels, now opened to third parties.

### 3. The UI catalog gets the same treatment

`nirdosha emit-ui --manifest-path` discovers any Cargo dependency tagged:

```toml
[package.metadata.nirdosha]
kind = "nir-ui-component"
```

…and links its JavaScript in automatically. If the four built-in chart shapes don't cover what you need, the answer is a tagged Rust crate — not a core-team PR and a release cycle.

---

## Why this is a design decision, not a hedge

`codegen.rs::check_supported` is a **name-and-reject gate**, not a dead end.

When the compiler encounters something it doesn't recognize, it produces a **structured compile error** — never a silent mis-compile. That's an important distinction, because it means:

- *"not compiled today"* and
- *"not compilable, ever"*

are two different, independently checkable claims. Every item that has ever moved off that gate — dec128, spawn/thread/chan, identity — moved by adding an ordinary Cargo dependency and an FFI shim. Not by new compiler theory.

---

## A live example, not a hypothetical

`tokio-postgres` depends on `whoami`, purely to resolve a default username. `whoami`'s macOS backend calls `SCDynamicStoreCopyComputerName` — a `SystemConfiguration.framework` symbol.

Nobody wrote Nirdosha code asking for a computer name. But pulling in one real crate pulls in its **entire transitive footprint** — system frameworks included.

That's the claim's cost, made concrete: **you inherit the crate's whole `Cargo.lock`, not a pre-approved subset.** The ecosystem's power and its baggage arrive together.

---

## The fine print

Before treating this page as a promise, keep these five things in mind:

1. **A direction, not a catalog.** The `check_supported` allowlist is the ground truth for what's callable *today*.
2. **Real, per-capability work.** Each new capability needs an FFI shim, a codegen declaration, and usually a stdlib binding. There's no `cargo add`-equivalent for `.nir` code.
3. **Not everything crosses cleanly.** `NativePluginBuiltin` is scalar-only, and generic- or trait-object-heavy APIs don't have an obvious shim shape.
4. **Trusted-only, for now.** Kind A plugins run with full binary authority. Kind C — WASM-sandboxed, untrusted — has a real spike (RFC 0004) but isn't shipped.
5. **Cross-compilation gap**, disclosed in ADR-0003 itself: the nested `cargo rustc` call doesn't yet forward `--target`.

---

## Further reading

**ADR-0003** · **RFC 0005** · **Architecture** · **The UI Engine** · **Honest Scope & Roadmap**
