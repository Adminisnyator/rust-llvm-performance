# Vericoding & formal proof harnesses for Rust

Use this reference when synthesizing new kernels, parsers, data structures, or
state machines from a formal specification, or when hardening unsafe Rust
optimizations with machine-checked proofs.

## 1. Staged vericoding workflow

1. **Validate the specification before synthesizing proofs.**
   - Run property-based tests (e.g., proptest) and deliberately broken output
     mutations against your specification first. A green proof over a weak or
     vacuous postcondition proves nothing.
   - Check assumptions (`assume`, `kani::assume`): an inconsistent precondition
     makes any postcondition trivially true.
2. **Provide repository lemma & trait context.**
   - When generating proofs in multi-file crates, gather relevant spec
     definitions, type invariants, and helper lemmas first so the verifier can
     discharge inductive and trait-bound goals without reinventing axioms.
3. **Iterate against exact verifier diagnostics.**
   - Feed solver counterexamples or failing loop-invariant assertions back into
     the synthesis loop one lemma or invariant at a time.
4. **Audit the Trusted Computing Base (TCB) before sign-off.**
   - Inspect and record every escape hatch (`#[verifier::external_body]`,
     `assume(...)`, `admit()`, `#[trusted]`, `sorry`, `sorryAx`).
   - Pair every harness with a deliberately buggy implementation canary to
     verify the harness actively rejects broken code.

```bash
# Quick TCB audit across a Rust + Lean verification workspace
rg -n "external_body|admit\(|assume\(|#\[trusted\]|sorryAx|\bsorry\b" src/ lean/
```

## 1b. Bug-Class-to-Verifier Routing & Canary Table

Match the target defect class to its verifier, exact CLI command, and a
deliberately broken canary check that must fail before trusting a green result:

| Defect / Bug Class | Primary Tool(s) | Exact Verifier Command | Deliberate Canary Test (Must Fail) |
| --- | --- | --- | --- |
| Integer overflow & bitmask/shift edge cases | Kani (bounded) / Z3 (QF_BV) | `cargo kani --harness <name> --default-unwind <N>` or `z3 -smt2 query.smt2` | Change a wrapping/saturating op to unchecked `+`, or off-by-one a bitmask (e.g., `0x3fff` to `0x3ffe`); confirm `VERIFICATION:- FAILED` or `sat`. |
| Slice out-of-bounds (OOB) & `unsafe` pointer arithmetic | Kani + Miri | `cargo kani --harness <name> --unwind <N>` and `cargo +nightly miri test` | Replace `ptr.add(i)` with `ptr.add(i + 1)` on the final chunk or drop a `len > 0` guard; confirm Kani flags `dereference failure: pointer outside object bounds`. |
| Functional postconditions & loop termination | Verus / Creusot / Aeneas | `verus src/lib.rs`, `cargo creusot --prove <fn>`, or `lake build` | Corrupt an edge-case return value (e.g., empty slice or `u32::MAX`) or negate a loop step; confirm `ensures` / `decreases` fails without touching `assume`/`sorry`. |
| Lock-free concurrency, ABA, & buffer-recycling ownership | Verus (tokenized state machines) / Loom | `verus src/lib.rs` (ghost token invariants) + `RUSTFLAGS="--cfg loom" cargo test` | Allow a producer to overwrite a ring-buffer slot before consumer release token transfer; confirm Verus rejects the transition or Loom finds an interleaving panic. |
| Floating-point ULP drift & `algebraic_*` boundaries | Differential `f64`/oracle test + Alive2 (IR flags) | `cargo test --release` (ULP bound check) + `alive-tv --func=<sym> --src-unroll=4 --tgt-unroll=4 before.ll after.ll` | Apply `algebraic_sub` inside Kahan error-compensation or `floor(x)` threshold logic; confirm ULP error exceeds tolerance or boundary step diverges. |
| LLVM IR pass miscompilation / UB refinement | Alive2 (`alive-tv`) | `alive-tv -smt-to=10000 -smt-max-mem=1024 --func=<sym> --src-unroll=<N> --tgt-unroll=<N> before.ll after.ll` | Increment a loop induction step by 2 instead of 1 in `after.ll`; confirm Alive2 outputs `Transformation doesn't verify!` (if it says `seems to be correct`, your unroll flags are missing). |

---

## 2. Starter template: Kani (bounded model checking & unsafe kernels)

Best for proving panic/overflow/UB freedom and bounded functional properties on
unsafe slice/SIMD kernels with minimal annotation overhead.

```rust
// src/lib.rs
pub fn clamp_sum_u32(slice: &[u32]) -> u64 {
    let mut acc: u64 = 0;
    for &x in slice {
        acc += x as u64;
    }
    acc
}

#[cfg(kani)]
mod verification {
    use super::*;

    #[kani::proof]
    #[kani::unwind(17)] // Set to max_len + 1 so loop unwinding never truncates
    fn check_clamp_sum_u32() {
        // Bounded symbolic slice up to 16 elements
        let arr: [u32; 16] = kani::any();
        let len: usize = kani::any();
        kani::assume(len <= 16);
        let sum = clamp_sum_u32(&arr[..len]);
        // Max sum of 16 u32::MAX values fits cleanly in u64
        assert!(sum <= (len as u64) * (u32::MAX as u64));
    }
}
```

- Run: `cargo kani --harness check_clamp_sum_u32`
- Watch out: Set `#[kani::unwind(N)]` to at least `max_iterations + 1`; if Kani
  reports an unwinding assertion failure, increase N or use experimental
  `-Z loop-contracts` with `#[kani::loop_invariant(...)]`.

---

## 3. Starter template: Verus (functional contracts, termination & unsafe)

Best for unbounded functional correctness, termination proofs (`decreases`),
and custom ghost/linear invariants over data structures and concurrent code.

```rust
use vstd::prelude::*;

verus! {
    // Pure mathematical specification function (ghost, arbitrary-precision nat)
    spec fn spec_sum(s: Seq<nat>) -> nat
        decreases s.len(),
    {
        if s.len() == 0 {
            0
        } else {
            spec_sum(s.drop_last()) + s.last() as nat
        }
    }

    // Executable Rust function with checked functional contract
    fn checked_sum(v: &Vec<u32>) -> (total: u64)
        requires
            spec_sum(v@) <= u64::MAX as nat,
        ensures
            total as nat == spec_sum(v@),
    {
        let mut total: u64 = 0;
        let mut i: usize = 0;
        while i < v.len()
            invariant
                i <= v.len(),
                total as nat == spec_sum(v@.subrange(0, i as int)),
                spec_sum(v@) <= u64::MAX as nat,
            decreases v.len() - i,
        {
            // Proof hint connecting subrange(0, i+1) to subrange(0, i) + v[i]
            assert(v@.subrange(0, (i + 1) as int).drop_last() =~= v@.subrange(0, i as int));
            total = total + v[i] as u64;
            i = i + 1;
        }
        assert(v@.subrange(0, v.len() as int) =~= v@);
        total
    }
} // verus!
```

- Run: `verus src/lib.rs`
- Watch out: Keep `spec fn` bodies simple and SMT-friendly; isolate complex
  inductive reasoning into `proof fn` lemmas and audit any
  `#[verifier::external_body]` wrappers.

---

## 4. Starter template: Creusot (Pearlite contracts & mutable borrows)

Best for deductive verification of idiomatic safe Rust using Pearlite
specifications (`@` mathematical model, `^` final prophecy value of `&mut`).

```rust
extern crate creusot_contracts;
use creusot_contracts::*;

#[check(terminates)]
#[requires(n@ * (n@ + 1) / 2 <= u32::MAX@)]
#[ensures(result@ == n@ * (n@ + 1) / 2)]
pub fn sum_first_n(n: u32) -> u32 {
    let mut sum: u32 = 0;
    let mut i: u32 = 0;
    #[variant(n@ - i@)]
    #[invariant(i@ <= n@)]
    #[invariant(sum@ == i@ * (i@ + 1) / 2)]
    while i < n {
        i += 1;
        sum += i;
    }
    sum
}

// Mutable-borrow prophecy example: ^x denotes the value of *x when the borrow ends
#[requires((*x)@ < u32::MAX@)]
#[ensures((^x)@ == (*x)@ + 1)]
pub fn increment_in_place(x: &mut u32) {
    *x += 1;
}
```

- Run: `cargo creusot` (discharges proof obligations via Why3 + SMT solvers)
- Watch out: Audit any `#[trusted]` functions, as Creusot skips their bodies
  and assumes their `#[ensures]` clauses.

---

## 5. Starter template: Charon + Aeneas -> Lean 4 (annotation-free Rust)

Best when you want zero verification annotations inside the Rust source and
need full interactive theorem proving in Lean 4 over a pure functional model
of safe borrow-checked Rust.

**Step A: Pure Rust source (src/lib.rs)**

```rust
pub fn saturating_step(x: u32, max: u32) -> u32 {
    if x < max { x + 1 } else { max }
}
```

**Step B: Extract LLBC with Charon and translate to Lean 4 with Aeneas**

```bash
charon cargo --preset=aeneas
aeneas -backend lean target/charon/my_crate.llbc -dest lean/
```

**Step C: Prove functional theorems in Lean 4 (lean/Proofs.lean)**

```lean
import MyCrate
open Aeneas.Std Result

theorem saturating_step_spec (x max : U32) (h : x.val ≤ max.val) :
  ∃ r, my_crate.saturating_step x max = ok r ∧
       r.val = min (x.val + 1) max.val := by
  unfold my_crate.saturating_step
  split
  · next hlt =>
      -- U32 addition cannot overflow because x < max ≤ U32.max
      have h_no_ovf : x.val + 1 ≤ U32.max := by omega
      simp [U32.add, h_no_ovf]
      omega
  · next hge =>
      simp
      omega

-- Audit axioms to guarantee no sorryAx remains
#print axioms saturating_step_spec
```

- Run: `lake build`
- Watch out: Always run `#print axioms <theorem>` on every top-level theorem to
  confirm only standard Lean axioms (propext, Classical.choice, Quot.sound)
  appear and `sorryAx` is absent.

---

## Primary references

- Verus Tutorial and Reference
- Kani Rust Verifier
- Creusot Deductive Verification for Rust
- Aeneas Functional Translation to Lean 4
- Lean 4 omega and bv_decide Tactics
