# FAQ

**Is Nirdosha production-ready?**
Not yet. It's an active research prototype. Many safety properties are
proven today; others are explicitly marked aspirational — see
[Honest Scope & Roadmap](Honest-Scope-and-Roadmap) and
[`ROADMAP.md`](https://github.com/kannamma-labs/nirdosha/blob/main/docs/ROADMAP.md)
for the full status.

**Why not just use Rust?**
See [Nirdosha vs. Rust, Go, Mojo](Nirdosha-vs-Alternatives). Short version:
Rust already solves memory safety and concurrency for teams that can
invest in its learning curve. Nirdosha targets a narrower, different
problem — AI agents writing backend code where the grammar itself has to
make invalid syntax impossible to emit, not just unlikely. If Rust already
works for you, keep using it.

**What compiles today vs. what only runs in the interpreter?**
Compiled: numerics, `box`/`&`/`*`, `str`, `tcp`, `Vector`/`Matrix`,
non-affine `struct`/`enum`/`match`, deterministic RNG. Interpreter-only:
`spawn`/`chan`, `sandbox`, `db`/`json`/`http`, identity, `transact`,
`workflow`. A program that avoids the interpreter-only features compiles
to a native binary; one that doesn't is rejected at compile time, not
silently mis-compiled. Full list in
[Honest Scope & Roadmap](Honest-Scope-and-Roadmap).

**How do I report a bug?**
Run `nirdosha <file.nir> --format=json` and paste the `Diagnostic` JSON
into a GitHub issue. If it's a security issue (a type-checker/ownership
soundness hole, an auth bypass, anything that breaks a safety guarantee
this project claims), see
[SECURITY.md](https://github.com/kannamma-labs/nirdosha/blob/main/SECURITY.md)
instead — report it privately, not as a public issue.

**How can I contribute?**
See [CONTRIBUTING.md](https://github.com/kannamma-labs/nirdosha/blob/main/CONTRIBUTING.md).
Docs, examples, and `.nir` test cases are the fastest way to start.

**Where's the roadmap?**
[`PUBLIC_ROADMAP.md`](https://github.com/kannamma-labs/nirdosha/blob/main/docs/PUBLIC_ROADMAP.md)
for the scannable version; [`ROADMAP.md`](https://github.com/kannamma-labs/nirdosha/blob/main/docs/ROADMAP.md)
for the full internal tracker with verification detail.

**What's the license?**
MIT — see [LICENSE](https://github.com/kannamma-labs/nirdosha/blob/main/LICENSE).

**I'm an LLM being asked to write Nirdosha code — where do I start?**
Read [LLM Integration](LLM-Integration) first, then use
[`agent-skills/nirdosha/paste-anywhere-prompt.md`](https://github.com/kannamma-labs/nirdosha/blob/main/agent-skills/nirdosha/paste-anywhere-prompt.md)
if you don't have file access to the repo's `agent-skills/nirdosha/`
directory directly. It's the same content verified against the real
compiler, packaged for whichever agentic tool you're running inside of.

**Does sponsoring this project do anything concrete?**
Yes — see the Sponsor badge in the [README](https://github.com/kannamma-labs/nirdosha#readme).
It funds continued work on exactly the open follow-ups listed in
[Honest Scope & Roadmap](Honest-Scope-and-Roadmap).
