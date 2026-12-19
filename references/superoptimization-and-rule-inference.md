# Superoptimization, rule inference and verified rewrites at scale

Use this reference when optimizing already-optimized code (an LTO/PGO libc,
hot Rust or C kernels) by searching for rewrites rather than writing them by
hand, and when applying many rewrites mechanically (codemods, batches). It
applies to Rust and C alike: both reach LLVM IR, which is where these tools
work. Results below are author-reported unless marked otherwise; treat them as
reasons to run an experiment, not as expected gains. Research date: 2026-12-18.

## The tools

| Tool | What it does | Author-reported result | Cost and limits |
| --- | --- | --- | --- |
| [Souper](https://github.com/google/souper) ([paper](https://arxiv.org/pdf/1711.04422)) | Extracts candidate expressions from LLVM IR and uses an SMT solver (Z3, STP, Boolector, CVC4) to synthesize cheaper equivalents. It either reports missed peephole optimizations or rewrites the bitcode as an LLVM pass. | Found many optimizations LLVM lacked; several were later implemented by hand in LLVM. A dataflow-pruning follow-up removed 65% of solver calls (2.32x faster). | Integer, mostly scalar peepholes. Solver time is high; cache results. Check that the release builds against the LLVM version in use. |
| [Minotaur](https://arxiv.org/pdf/2306.00229) (OOPSLA 2024) | Synthesizing superoptimizer for integer and floating-point SIMD code. It extracts many cuts from a function and uses Alive2 (extended with x86 SIMD intrinsic semantics and constant synthesis) as verifier. | 7.3% average and 13% maximum speedup on GMP, 1.5% average and 4.5% maximum on SPEC CPU 2017, on Intel Cascade Lake. Some discoveries were upstreamed into LLVM. | Hundreds of times slower than `clang -O3`, mitigated by a rewrite cache. Intrinsic semantics were added for x86-64; other targets need their own. |
| [Ruler](https://arxiv.org/pdf/2108.10436) (OOPSLA 2021) | Uses equality saturation on e-graphs (the [egg](https://egraphs-good.github.io/) library) to infer a small set of general, orthogonal rewrite rules from a grammar and an interpreter. | Rule sets 5.8x smaller, synthesized 25x faster than a CVC4-based synthesizer, without losing proving power. Successor work: [Enumo](https://par.nsf.gov/biblio/10510243-equality-saturation-theory-exploration-la-carte) for programmable theory exploration. | Needs an interpreter for the domain. Inferred rules still need proofs or validation before use. |
| Equality saturation for application | Adds every applicable rewrite to an e-graph, then extracts the cheapest equivalent program under a cost model. | Avoids rewrite-order dependence (phase ordering). | The cost model decides the result: instruction count is not target time. Extraction can be expensive. |

## IR structural rules for synthesis, JIT specialization, and rewrites

When generating LLVM IR directly, spelling rewrites back into IR, or
evaluating extracted subgraphs on modern LLVM toolchains (including LLVM 23+),
preserve structural invariants expected by downstream middle-end and backend
passes:

- **Place static `alloca`s at the start of the entry basic block before any `call`:**
  LLVM's `SROA` (Scalar Replacement of Aggregates) and `Mem2Reg` passes only
  promote `alloca` instructions located in the function's entry basic block.
  If an `alloca` sits after a `call` instruction, inlining that call splits the
  entry block into multiple basic blocks, stranding the `alloca` in a non-entry
  block where `SROA`/`Mem2Reg` will leave it on the stack and degrade downstream
  SSA optimizations.

```llvm
; BAD: %slot follows a call; if @helper is inlined with multiple blocks,
; %slot lands in a non-entry block and SROA/Mem2Reg will not promote it.
define i32 @bad_alloca(i32 %x) {
entry:
  %v = call i32 @helper(i32 %x)
  %slot = alloca i32, align 4
  store i32 %v, ptr %slot, align 4
  %res = load i32, ptr %slot, align 4
  ret i32 %res
}

; GOOD: hoist all static allocas to the top of the entry basic block
; before any call or branch so SROA/Mem2Reg promotes them to SSA registers.
define i32 @good_alloca(i32 %x) {
entry:
  %slot = alloca i32, align 4
  %v = call i32 @helper(i32 %x)
  store i32 %v, ptr %slot, align 4
  %res = load i32, ptr %slot, align 4
  ret i32 %res
}
```

- **Avoid high-in-degree basic blocks before register allocation:**
  When flattening control flow, unrolling dispatch tables, or inserting
  rewritten CFG diamonds, avoid funneling dozens of predecessor edges into
  a single merge block with wide `phi` nodes. High predecessor fan-in inflates
  `PHI` resolution copies and complicates live-range splitting and eviction
  across block boundaries in LLVM's greedy register allocator (`RAGreedy`),
  increasing register pressure and spill traffic. Prefer balanced merge trees or
  preserving structured control flow when predecessor counts grow large.

## Workflow: rewrites as verified, cached, deterministic batches

1. **Fix the reference.** Keep the original optimized artifact (bitcode, IR per
   function) as the fixed reference every rewrite is checked against, never
   only against the previous rewrite. Record producer and tool identities: the
   LLVM version that wrote bitcode must match the reader (an older `llvm-dis`
   rejects newer bitcode).
2. **Lift to units.** Split the module into per-function units after
   canonicalizing (strip debug info; keep or strip profile metadata
   deliberately). Check the identity law first: regenerating the module from
   its units reproduces it byte for byte, and `llvm-as` accepts it. Only then
   start rewriting.
3. **Search offline and cache.** Run Souper/Minotaur-style search per unit as
   a batch job, keyed by the unit's hash and the tool versions. The same
   inputs and tools must give the same rewrite set (determinism); cache hits
   make reruns cheap.

```bash
# 1. Extract canonical per-function bitcode units from a Rust/C optimized module
llvm-extract --func=target_kernel optimized.bc -o target_kernel.bc
llvm-dis target_kernel.bc -o target_kernel.ref.ll

# 2a. Scalar/integer peephole synthesis with Souper + Redis cache
opt -load /path/to/libsouperPass.so -souper \
    -z3-path=/usr/bin/z3 \
    -souper-external-cache \
    -o target_kernel.opt.bc \
    target_kernel.bc
llvm-dis target_kernel.opt.bc -o target_kernel.opt.ll

# 2b. SIMD cut extraction & parallel offline synthesis with Minotaur
MINOTAUR_NO_INFER=ON opt -load-pass-plugin=/path/to/online.so \
    -passes="minotaur" target_kernel.bc -o /dev/null
/path/to/minotaur/build/cache-infer
opt -load-pass-plugin=/path/to/online.so \
    -passes="minotaur" target_kernel.bc -o target_kernel.simd.bc
```

Example Souper left-hand-side extraction and synthesized peephole rewrite:

```text
; Harvested Souper DAG (2-arm PHI addition reduced to a single shift)
%0 = block 2
%1:i32 = var
%2:i32 = shlnsw %1, 1:i32
%3:i32 = phi %0, %1, %2
%4:i32 = mulnsw 3:i32, %1
%5:i32 = phi %0, %4, %2
%6:i32 = addnsw %3, %5
infer %6
=>
%7:i32 = shl %1, 2:i32
result %7
```

4. **Re-verify every rewrite yourself.** Treat a superoptimizer's own
   verification as a claim. Check each rewritten function against the
   reference with Alive2 using explicit loop-unroll bounds (see the proof
   reference), plus a deliberately broken variant that must be refused.

```bash
# Verify rewritten IR against the fixed reference with explicit loop unroll bounds
alive-tv -smt-to=10000 -smt-max-mem=1024 \
         --func=target_kernel \
         --src-unroll=4 --tgt-unroll=4 \
         target_kernel.ref.ll target_kernel.opt.ll

# Negative canary check: corrupt a constant or induction step in canary.ll;
# alive-tv MUST output "Transformation doesn't verify!"
alive-tv -smt-to=10000 -smt-max-mem=1024 \
         --func=target_kernel \
         --src-unroll=4 --tgt-unroll=4 \
         target_kernel.ref.ll target_kernel.canary.ll
```

5. **Infer laws, not only rewrites.** Run Ruler-style inference over
   recurring expressions (in IR or in source history) to turn repeated
   rewrites into a few general rules. Prove or validate each rule (Z3 for
   side conditions, Lean for generic laws), then apply rules mechanically
   via equality saturation (`egg`).

```rust
// Minimal `egg` equality-saturation rule & extractor skeleton for verified bitvector laws
use egg::{define_language, rewrite, AstSize, EGraph, Extractor, Id, RecExpr, Rewrite, Runner, Symbol};

define_language! {
    enum BitvecLang {
        Num(u64),
        "+" = Add([Id; 2]),
        "*" = Mul([Id; 2]),
        "<<" = Shl([Id; 2]),
        "&" = And([Id; 2]),
        Symbol(Symbol),
    }
}

fn verified_rules() -> Vec<Rewrite<BitvecLang, ()>> {
    vec![
        // Proven in Z3 QF_BV for all 64-bit bitvectors:
        rewrite!("mul-two"; "(* ?x 2)" => "(<< ?x 1)"),
        rewrite!("add-self"; "(+ ?x ?x)" => "(<< ?x 1)"),
        rewrite!("and-idem"; "(& ?x ?x)" => "?x"),
    ]
}

pub fn simplify_expr(expr_str: &str) -> String {
    let expr: RecExpr<BitvecLang> = expr_str.parse().unwrap();
    let runner = Runner::default().with_expr(&expr).run(&verified_rules());
    let extractor = Extractor::new(&runner.egraph, AstSize);
    let (_best_cost, best_expr) = extractor.find_best(runner.roots[0]);
    best_expr.to_string()
}
```

6. **Measure the result.** Benchmark on the target hardware with the existing
   harness; keep the binary-only work (PGO layout, BOLT, LTO inlining) to the
   compiler and regenerate it by recompiling rather than encoding it in source.
   Report each rewrite family's effect separately; do not sum percentages from
   separate experiments.

## Connecting superoptimization to verified code generation

- **Certifying inferred rules:** When Ruler/Enumo infers algebraic or bitvector
  rewrite rules from an interpreter, export side-conditions to **Z3** (for
  fixed-width machine integers) and general parameterized laws to **Lean 4 /
  Lean-MLIR** before applying them in batch codemods.
- **Verified IR-to-Rust round-tripping:** When spelling superoptimized LLVM IR
  back into Rust source, pair **Alive2** (with unroll bounds) with **Kani** (for
  panic/overflow/UB freedom across Rust's type invariants) and **Verus/Creusot**
  (to re-establish functional postconditions on the rewritten kernel; see
  [vericoding and formal proof harnesses](vericoding-and-proofs.md)).
- **Guardrailed iterative synthesis:** Combine LLM/e-graph candidate generation
  with a multi-stage gate—(1) property tests on spec, (2) verifier check
  (Verus/Kani/Alive2), (3) Criterion hardware benchmark—rejecting any candidate
  that regresses either proof obligations or target latency.

## Spelling optimized IR back into source

When the goal is source that compiles to the optimized variant (for example a
Rust libc whose IR came from a PGO+LTO build), spell semantics only. Compile
the spelled source through the same PGO/LTO pipeline, then check that each
rebuilt function refines the reference IR (Alive2 with unrolling), run
differential tests over the function's real input domain, and benchmark.
Profile-driven block layout and cross-function inlining are binary-only and
come back from compilation; their absence in source is not a defect.

## Choosing where to start

- Hot loops in already-optimized libraries (string, memory, math): SIMD and
  peephole superoptimization, verified with unrolled Alive2 and benchmarked.
- Repeated code shapes across a codebase: rule inference first, then apply the
  rules everywhere they hold.
- Source-level habits (needless clones of Copy values, intermediate
  collections, sorting primitives stably): ordinary rewrite rules gated by
  type/effect information; see the main skill's cases for the measured
  context each one needs.

Primary references:

- LLVM Frontend Performance Tips: Use of allocas
- LLVM Analysis and Transform Passes: SROA & Mem2Reg
- Souper
- Minotaur
- Ruler
- egg: Fast and Extensible Equality Saturation
