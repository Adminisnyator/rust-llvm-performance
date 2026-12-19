# rust-llvm-performance

An agent skill for investigating **Rust, C, and LLVM runtime and compilation
performance**: zero-copy paths, branchless and size-specific kernels,
algebraic floats, verified code generation (vericoding), proof-guided
optimization, superoptimization, and rewrite-rule inference applied as
verified batches.

The skill is method-first: it routes a profiler symptom to a case study and a
first experiment, then demands a measured, reproducible result before any
optimization is kept.

## What is inside

| File | Purpose |
| :--- | :--- |
| `SKILL.md` | Entry point. Diagnostic routing table (profiler symptom → case studies → first action), the optimization workflow, and 24 performance case studies collected from r/rust, r/programming, r/Python, r/adventofcode, r/dataengineering, r/cpp, and systems engineering venues (research date: 2026-12-18). |
| `references/zero-copy-and-kernels.md` | Data movement, zero-copy, branchless code, SIMD, algebraic floats, size-specific algorithms. |
| `references/proof-guided-optimization.md` | Z3 candidate checks, Lean-MLIR proofs, Alive2 validation of actual Rust LLVM. |
| `references/vericoding-and-proofs.md` | Verified code generation with copy-pasteable starter harnesses in Verus, Kani, Creusot, and Aeneas + Lean 4. |
| `references/superoptimization-and-rule-inference.md` | Souper and Minotaur superoptimization, Ruler-style rule inference, equality saturation, spelling optimized IR back into source. |

## Install

Copy the `SKILL.md` and `references/` folder into your agent's skills
directory, for example:

```sh
mkdir -p ~/.agents/skills/rust-llvm-performance
cp -R SKILL.md references ~/.agents/skills/rust-llvm-performance/
```

Then load the skill by name (`rust-llvm-performance`) when you need it.

## Evidence rules

- Historical results in the case studies are **author-reported** unless
  explicitly noted otherwise. They were not independently reproduced while
  compiling these notes.
- Treat every number as evidence for a hypothesis, not a promised improvement.
- The one exception: the Alive2 loop-unrolling finding in
  `references/proof-guided-optimization.md` **is** reproduced.
- A Clang or LLVM benchmark does not establish the same improvement for Rust;
  verify the actual Rust toolchain and workload.

## Workflow in one paragraph

Profile first. Delete, reuse, or reach for the standard library before
transforming anything (the Ponytail ladder). Record a reproducible baseline
(revision, inputs, CPU, thread count, `rustc -Vv`, profile, flags, benchmark
command). Transform only what the profile still shows as costly. Prove
correctness where `unsafe` or rewrites are involved (Kani, Miri, Verus,
Creusot, Alive2). Apply optimizations as verified, mechanical batches, and
hand off a result another agent can reproduce.

## License

No license file is included. All rights reserved by the author unless stated
otherwise.
