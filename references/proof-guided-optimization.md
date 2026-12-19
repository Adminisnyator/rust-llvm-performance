# Z3, Lean-MLIR and Alive2 optimization workflow

Use this reference for small arithmetic, bit manipulation, bounds/alignment or
other precisely specified kernels. Verification and candidate search complement
profiling; neither predicts target throughput. Use installed/pinned tools and
the project's existing isolated build and resource controls. Adding this workflow
does not authorize installing a proof stack, changing deployment or weakening
the implementation's contract. For full source-level verified code generation
("vericoding") with Verus, Kani, Creusot, and Aeneas + Lean 4, see
[vericoding and formal proof harnesses](vericoding-and-proofs.md).

## Separate the claims

| Evidence | What it establishes |
| --- | --- |
| Specification + source proof (Verus/Creusot/Aeneas) | The modeled Rust algorithm satisfies its stated functional contract |
| Kani model check / Miri run | No panic, overflow, or UB across checked bounds/executions |
| Z3 unsat on a mismatch query | No counterexample exists in that exact encoded domain, subject to the encoding/solver assumptions |
| Lean-MLIR theorem checked by Lean | The stated supported IR rewrite preserves its modeled semantics, with recorded axioms |
| Alive2 success | Supported LLVM target IR refines source IR for that configuration |
| Runtime/conformance tests | The observed executions satisfy their checks |
| Native benchmark/profile | Performance and resource costs for that artifact, hardware and workload |

A source theorem alone does not verify its compiler, and LLVM refinement does
not prove Rust-to-LLVM lowering, inline assembly, whole-program memory safety,
concurrency/fork correctness or assembly generation. Track these boundaries.

## Choosing the right formal verification tool for Rust & LLVM

| Layer / Goal | Primary Tool(s) | What it proves | Key limit / Trust boundary |
| --- | --- | --- | --- |
| Memory safety & UB in `unsafe` Rust | **Miri**, **Kani** | Absence of UB, out-of-bounds, and panics over bounded inputs/unrolls | Kani bounds loop/recursion depth; Miri checks concrete executions |
| Source contracts, `unsafe` invariants & concurrency | **Verus**, **Creusot** | Full functional correctness (`requires`/`ensures`), termination, and custom locking/ghost state | Requires loop invariants/proof annotations; trusts `external_body` / axioms |
| Pure functional proofs over safe Rust | **Aeneas + Lean 4** | Functional correctness of extracted pure Lean model without annotations in Rust source | Covers safe borrow-checked Rust subset supported by Charon/Aeneas |
| Bitvector & SIMD constant contracts | **Z3** (`QF_BV`) | Exhaustive arithmetic/bitmask equivalence in fixed bitwidths | Covers only the encoded formula, not memory or control flow |
| Rewrite laws & dialect semantics | **Lean-MLIR** | Machine-checked theorem in Lean with `#print axioms` audit | Proves modeled IR semantics, not `rustc` lowering |
| Rust-to-LLVM IR optimization passes | **Alive2** (`alive-tv`) | Target LLVM IR refines source IR (including poison/undef) | Intraprocedural only; requires explicit `--src-unroll`/`--tgt-unroll` on loops |

## 1. State the contract and the search space

Record widths, signedness, valid inputs, overflow, zero/alignment cases, pointer
validity/overlap, ownership and observable errors/side effects. Preserve ABI,
errno, cancellation and resource behavior when applicable. Define what is being
optimized: operations, instructions, latency, throughput, memory or code size.

For synthesis, enumerate a bounded grammar or parameter space and keep every
candidate tied to its specification. Reject incorrect candidates before ranking
cost. "Optimal" requires complete search or a lower-bound proof for that exact
grammar/domain/cost model. The fastest sampled candidate is not a global optimum;
minimum IR instruction count is not minimum AArch64 execution time. Validate
invariants and measure finalists on the actual target.

## 1b. Floating-point and algebraic contract checklist

Before replacing strict IEEE 754 float operators with Rust's `algebraic_*`
methods or enabling LLVM fast-math flags (`reassoc`, `contract`, `arcp`, `nsz`),
state which contract governs the kernel:

- **Bit-exact cross-platform contract:** Required for content hashes, serializable
  checkpoints, deterministic lockstep simulation, or error-compensating
  algorithms (Kahan/Neumaier summation, Dekker/double-double splits, Cody-Waite
  range reduction). Keep strict IEEE operations; use canonical pairwise trees if
  parallelizing, and verify bitwise equality across targets.
- **Bounded-tolerance algebraic contract:** Valid for Monte Carlo reductions,
  dot products, FIR filters, and polynomial approximations where associative
  regrouping and FMA contraction (`a * b + c -> fma(a, b, c)`) stay within
  acceptable ULP/statistical error bounds.
  - Isolate strict boundary operations (e.g., `floor`/`ceil` thresholds, division
    guards, and final cross-chunk accumulations) from algebraic inner loops.
  - Note that Alive2 with `reassoc`/`contract` flags validates refinement under
    LLVM's fast-math semantics, not bit-identical output against a strict IEEE
    reference. Separate differential tolerance tests (checking ULP / relative
    error against an `f64` or arbitrary-precision oracle) from integer bitvector
    proofs.

```rust
// Differential ULP/relative-error test comparing scoped algebraic f32 against f64 oracle
#[test]
fn verify_algebraic_dot_product_error_bound() {
    let a: Vec<f32> = (0..1024).map(|i| (i as f32) * 0.0013 - 0.5).collect();
    let b: Vec<f32> = (0..1024).map(|i| ((i % 17) as f32) * 0.07).collect();
    let oracle_f64: f64 = a
        .iter()
        .zip(b.iter())
        .map(|(&x, &y)| (x as f64) * (y as f64))
        .sum();
    let fast_f32: f32 = a
        .iter()
        .zip(b.iter())
        .fold(0.0_f32, |acc, (&x, &y)| acc.algebraic_add(x.algebraic_mul(y)));
    let rel_err = ((fast_f32 as f64) - oracle_f64).abs() / oracle_f64.abs().max(1e-12);
    assert!(rel_err < 1e-5, "relative error {rel_err} exceeded budget");
}
```

## 2. Use Z3 for small bitvector contracts

Model machine arithmetic with fixed-width bitvectors and the correct signed or
unsigned operators. Mathematical Int arithmetic needs explicit range/overflow
arguments before it represents machine code. Include preconditions in the query,
assert that the specification and candidate differ, and request satisfiability.

- **unsat:** no mismatch in this encoded domain; retain query and tool identity.
- **sat:** retain the model and turn it into an executable regression case.
- **unknown, timeout or resource exhaustion:** unproved; never treat as unsat.

Check a deliberately wrong candidate as a rejecting control. Solver exit status
alone does not establish any of these outcomes. Bound time/memory and record the
actual solver/version, queries and resource settings.

Example: 64-bit unsigned round-up to a fixed 16 KiB alignment, excluding
addition overflow. This proves only the arithmetic equality, not allocation,
errno, pointer validity or performance:

```smt2
(set-option :timeout 10000)
(set-logic QF_BV)
(declare-const n (_ BitVec 64))
(define-fun bumped () (_ BitVec 64) (bvadd n #x0000000000003fff))
(define-fun candidate () (_ BitVec 64) (bvand bumped #xffffffffffffc000))
(define-fun specification () (_ BitVec 64) (bvmul (bvudiv bumped #x0000000000004000) #x0000000000004000))
(assert (bvule n #xffffffffffffc000))
(assert (not (= candidate specification)))
(check-sat)
```

Run `z3 -smt2 rounding.smt2` with the selected solver. Expected result: `unsat`.
As a negative control, change only the candidate mask to `#xffffffffffffc001`;
expect `sat`. Generalizing to other alignments requires a new stated domain and
proof; do not relabel this constant-alignment example as a generic theorem.

## 3. Use Lean-MLIR for checked rewrite proofs

Pin the Lean toolchain and Lean-MLIR revision; check the supported dialect,
operations and memory/poison model before representing the kernel. Read that
checkout's examples/API instead of inventing version-sensitive theorem syntax.
Encode the same preconditions and prove the supported source-to-target rewrite.
Build the proof with that checkout's `lake build` or `lake env lean FILE.lean`.

```lean
import LeanMLIR
-- Example pattern-rewrite theorem skeleton using Lean-MLIR bitvector tactics
theorem bv64_mul_two_eq_shl_one (x : BitVec 64) :
  x * 2#64 = x <<< 1 := by
  bv_decide
-- Always audit axiom dependencies to reject sorryAx
#print axioms bv64_mul_two_eq_shl_one
```

Inspect the theorem's dependencies with `#print axioms THEOREM`; identify intended
axioms and reject unfinished sorry/sorryAx as qualification. The Lean-MLIR core
guards its own theorems against sorry; a new downstream proof still needs its
own check. Record source/theorem hashes, toolchain, theorem and checked commands.
A Z3 answer is not automatically a Lean-kernel proof: any certificate/import or
trusted solver bridge must be identified. Keep specification proofs distinct
from a verified translation or extraction into deployed Rust/C code.

## 4. Validate the actual Rust-generated LLVM with Alive2

1. Check the selected validator with positive, deliberately incorrect and
   pass-execution controls. Record its binary and LLVM/Z3 library identities;
   linkage or a version string alone does not qualify it. An absent historical
   receipt must not be replaced by a fabricated source-build qualification.
2. Emit actual Rust IR with the candidate's target, features, panic mode, MIR
   optimization and codegen settings. Preserve the shipped ABI artifacts.
   `-Copt-level=3 -Cno-prepopulate-passes --emit=llvm-ir` can provide LLVM before
   its normal pass pipeline while retaining the selected MIR optimization level.
   Use a private IR output with the exact compiler arguments/core inputs, or
   restore and recheck the normal build afterward. Cargo emission can overwrite
   a previously qualified archive in the shared target.
3. Apply a named intraprocedural pipeline with matching `opt`. Start with
   `function(instcombine,simplifycfg)` or other explicitly supported passes.
   Alive2 does not support interprocedural transformations: whole O3/LTO/inlining
   comparisons are not a valid substitute. Record all flags. If a version needs
   a supported finite InstCombine iteration limit, retain the initial failure
   and exact changed pipeline; do not suppress a fixpoint failure to get green.
4. Compare before/after IR, for example `alive-tv -smt-to=10000 -smt-max-mem=1024 --func=SYMBOL before.ll after.ll`,
   using flags supported by the actual binary. Verify function filtering with
   its output: retained versions can interpret source/target selector flags
   differently in one-file pair mode versus two-module mode. Keep target layout,
   globals, attributes and declarations.
5. Inventory every actual definition and record proved, counterexample,
   unsupported, timeout and inconclusive/vacuous outcomes separately. A source
   judged always UB does not establish a useful implementation proof. Loop
   unrolling proves only its stated bound. Do not disable poison/undef inputs or
   drop attributes to broaden apparent coverage without a justified contract.

```bash
# 1. Emit unoptimized-LLVM-pipeline IR from Rust while preserving MIR optimizations
rustc --edition=2021 -C opt-level=3 -C no-prepopulate-passes
    --emit=llvm-ir src/kernel.rs -o /tmp/kernel.pre.ll
# 2. Run a named intraprocedural LLVM pass pipeline via matching opt
opt -passes="function(instcombine,simplifycfg)" -S
    /tmp/kernel.pre.ll -o /tmp/kernel.post.ll
# 3. Validate refinement with explicit loop unroll bounds
alive-tv -smt-to=10000 -smt-max-mem=1024
    --func=my_kernel
    --src-unroll=4 --tgt-unroll=4
    /tmp/kernel.pre.ll /tmp/kernel.post.ll
```

Loops are not explored by default. Reproduced on 2026-11-19 with Alive2
for LLVM 23.1.1 on a PGO+LTO libc strlen: changing a loop increment from 1
to 2 was reported "seems to be correct" without unroll flags, and "doesn't
verify" with `--src-unroll=N --tgt-unroll=N` for N = 2, 4 and 8, while the
unchanged function still verified with unrolling. For any function with a
loop, always pass explicit unroll bounds and include a deliberately broken
variant that must be refused; a validator that accepts it is not checking
that function.

Unsupported metadata blocks translation. The same libc functions failed with
"Unsupported metadata" and "Could not translate" because of profile and
loop metadata. Strip metadata attachments only in the copies given to
alive-tv, keep the originals untouched, and record that this was done.

Read actual outcomes, not just exit status: retained validators may exit zero
after a counterexample, and single-pair mode may omit aggregate numeric summaries.
Recognize explicit result formats; missing/unknown output is unqualified.

Unsupported assembly, intrinsics, attributes, calls or memory models remain
unproved, with their reasons listed rather than silently excluded.

For a counterexample, preserve the original pair, inputs/model and raw logs,
then mechanically extract/reduce while retaining relevant globals and semantics.
Keep non-reproducing reductions too. Undef/poison differences and inactive Rust
aggregate payloads can expose genuine LLVM refinement failures; neither an
apparently unused field nor passing runtime tests dismisses the finding. Inspect
the matching LLVM/model source before deciding its cause. Do not mark the whole
candidate proved because a few scalar functions pass.

## 5. Measure and retain the result

After correctness/compatibility checks, inspect target assembly and measure
representative sizes, alignments, cache conditions and branch distributions.
Keep throughput/latency, CPU work, allocation and memory costs, code size and
variance visible. Use profiling/PGO where appropriate; benchmark final profile-use
code separately from instrumentation. Preserve baseline/training/final identities,
raw profiles, exact IR/pipeline, proof outcomes, unsupported coverage and benchmark
commands. A failed new attempt must not leave an unqualified current result
looking green; distinguish the last valid candidate from the current attempt.

Primary references:

- [Z3 bitvector guide](https://microsoft.github.io/z3guide/docs/theories/Bitvectors/)
- [Lean-MLIR](https://github.com/opencompl/lean-mlir)
- [Alive2 usage and interprocedural limitation](https://github.com/AliveToolkit/alive2)
- [rustc PGO workflow](https://doc.rust-lang.org/rustc/profile-guided-optimization.html)
