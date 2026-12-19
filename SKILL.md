---
name: rust-llvm-performance
description: Investigate Rust, C and LLVM runtime or compilation performance, including zero-copy paths, branchless or size-specific kernels, scoped algebraic floats, verified code generation (vericoding), proof-guided optimization, superoptimization and rewrite-rule inference applied as verified batches. Use for measured hot-path, memory, concurrency, formal verification or compiler-setting work and for optimizing already-optimized code; select methods that match the bottleneck.
---

# Rust, C and LLVM performance

For data movement, zero-copy, branchless code, SIMD, algebraic floats and
size-specific algorithms, read
[zero-copy and kernel optimization](references/zero-copy-and-kernels.md).
For Z3 candidate checks, Lean-MLIR proofs and Alive2 validation of actual Rust
LLVM, read [proof-guided optimization](references/proof-guided-optimization.md).
For verified code generation ("vericoding") and copy-pasteable starter
harnesses in Verus, Kani, Creusot, and Aeneas + Lean 4, read
[vericoding and formal proof harnesses](references/vericoding-and-proofs.md).
For Souper and Minotaur superoptimization, Ruler-style rule inference,
equality saturation and spelling optimized IR back into source, read
[superoptimization and rule inference](references/superoptimization-and-rule-inference.md).
These references are workflows, not new reproduced performance claims; the
Alive2 loop-unrolling finding in the proof reference is reproduced.

## Quick-Reference Diagnostic Routing Table

Match the dominant symptom from your profiler (`perf`, `samply`, `dhat`, `cachegrind`, or `cargo-show-asm`) to the corresponding case studies and reference guides before changing code:

| Profiler Symptom / Bottleneck | Primary Cases | Reference Doc | First Action / Experiment |
| :--- | :--- | :--- | :--- |
| **`memcpy` / `memmove` spikes** on struct/vector moves | **Case 1**, **Case 2**, **Case 6** | [zero-copy-and-kernels.md](references/zero-copy-and-kernels.md) | Check `size_of::<T>()` against LLVM's **128-byte** inline move threshold; shrink/pack structs or box cold enum variants, and pass borrowed slices or `IoSlice` instead of cloning. |
| **Branch mispredictions** or indirect/virtual call overhead | **Case 4**, **Case 7**, **Case 24** | [zero-copy-and-kernels.md](references/zero-copy-and-kernels.md) | Skip no-op dynamic dispatch via registration bitmasks, test `cmov`/`csel` branchless forms on unpredictable branches, or fold loop-invariant flags via specialization. |
| **Serial floating-point dependency chains** (reductions, dot products, polynomials) | **Case 10**, **Case 11** | [zero-copy-and-kernels.md](references/zero-copy-and-kernels.md), [proof-guided-optimization.md](references/proof-guided-optimization.md) | Switch inner reduction math to Rust 1.98 `algebraic_add`/`algebraic_mul` (`reassoc` + `contract` FMA), while keeping strict IEEE operators at error-compensated or boundary steps. |
| **Register spills / stack reloads** in hot loops or generated IR | **Case 12**, **Case 23**, **Case 24** | [superoptimization-and-rule-inference.md](references/superoptimization-and-rule-inference.md) | Keep static `alloca`s at the start of the entry block before any `call` (for `SROA`/`Mem2Reg`), avoid high-in-degree merge blocks before `RAGreedy`, and split oversized loop bodies. |
| **Scalar loops / baseline SSE2 fallback** on portable release builds | **Case 8**, **Case 9**, **Case 12** | [zero-copy-and-kernels.md](references/zero-copy-and-kernels.md) | Slice with `as_chunks::<N>()` to drop bounds checks and wrap kernels in runtime multiversioning (`fearless_simd`, `pulp`, `#[multiversion]`) rather than hardcoding `-C target-cpu=native`. |
| **L1 cache misses / small-allocation churn** | **Case 1**, **Case 2**, **Case 5** | [zero-copy-and-kernels.md](references/zero-copy-and-kernels.md) | Replace point-by-point or pointer-heavy layouts with compact segments, arena allocation, or in-register SIMD table lookups (`_mm512_permutex2var_epi8`). |
| **Lock contention, false sharing, or syscall/GC pauses** | **Case 13**, **Case 14**, **Case 16**, **Case 17** | [zero-copy-and-kernels.md](references/zero-copy-and-kernels.md) | Batch per-thread metrics, pad thread-local counters (`#[repr(align(64))]`), keep shared grids immutable, or use ownership-passing `io_uring` + `kTLS` for large I/O. |
| **`unsafe` bounds, UB risk, or unverified rewrite batches** | **Case 23** | [vericoding-and-proofs.md](references/vericoding-and-proofs.md), [proof-guided-optimization.md](references/proof-guided-optimization.md) | Prove memory/panic safety with **Kani** + **Miri**, prove functional contracts in **Verus** / **Creusot** / **Aeneas**, and validate LLVM IR passes with **Alive2** (`--src-unroll` / `--tgt-unroll`). |
| **Slow `rustc`, `rustdoc`, Clippy, or incremental rebuilds** | **Case 19**, **Case 20**, **Case 21**, **Case 22** | [superoptimization-and-rule-inference.md](references/superoptimization-and-rule-inference.md) | Tune `codegen-units`, deduplicate trait/cache queries, include `rustdoc`/`clippy` in PGO training, or test `cranelift` + `wild` linker on debug builds. |

1. **Purpose and evidence**
   - Use this hierarchy to select an experiment, implement it within the user's requested scope, and measure its effect.
   - This skill collects 24 performance stories discussed on r/rust, r/programming, r/Python, r/adventofcode, r/dataengineering, r/cpp, and systems engineering venues. Research date: 2026-12-18.
   - All historical results below are author-reported unless explicitly noted. They were not independently reproduced while compiling these notes. Treat them as evidence for a hypothesis, not a promised improvement.
   - Distinguish three targets:
     - Application runtime: latency, throughput, CPU consumption, or memory use.
     - Compiler execution: time or resources used to compile a workload.
     - Compiler construction: time needed to build rustc, LLVM, or Clang itself.
   - LLVM is Rust's usual native code generation backend. A Clang or LLVM benchmark does not establish the same improvement for Rust; verify the actual Rust toolchain and workload.

2. **Establish the optimization experiment**
   - Treat correctness and required compatibility as acceptance requirements.
     Evaluate computational performance and resource efficiency together: throughput,
     latency, CPU work, allocations, peak/retained memory and code size. Record
     trade-offs rather than implying every metric improves or using one aggregate
     score to hide regressions. Report energy only when it is actually measured.
   - Before transforming code, apply the Ponytail ladder (`/ponytail`): the cheapest optimization is code that no longer runs. Delete, reuse an existing helper, or use the standard library first; transform only what a profile still shows as costly.
   - Identify the user-visible operation and metric that need improvement.
     - For services, separate CPU work, I/O waiting, queueing, and tail latency.
     - For batch jobs, include parsing, allocation, serialization, and output when they are part of the actual operation.
     - For builds, separate frontend, code generation, linking, clean builds, and incremental builds.
   - Record a reproducible baseline.
     - Record revision, input, CPU architecture, thread count, Rust version and bundled LLVM version (`rustc -Vv`), build profile, flags, and benchmark command.
     - Measure optimized application code, normally through the project's release or benchmark profile. Keep enough symbols to attribute profiles.
     - Record whether startup, file I/O, warmed caches, reused thread pools, and network activity are included.
     - Use the existing harness; Criterion and hyperfine are useful when an appropriate harness is absent. Preserve the computation's observable result to prevent dead-code elimination.
   - Profile the metric that is actually slow.
     - CPU samples: inspect hot loops, allocation, hashing, copying, and synchronization using available tools such as samply, perf, or flamegraphs.
     - Memory: inspect allocation count, peak usage, object layout, and retained data.
     - Async latency: inspect waits and scheduling as well as CPU samples; CPU time alone does not explain time spent waiting.
   - Select a matching case below and change one factor where practical.
     - State the suspected cost and why the proposed change should remove it.
     - Check output equivalence and relevant existing tests; benchmark representative sizes and edge cases.
     - Repeat measurements enough to distinguish the change from noise. Report absolute values, relative changes, and variability.
     - Keep a combined optimization only with an honest statement that individual contributions were not isolated. Do not add percentages from separate experiments.
   - When PGO is appropriate and authorized by the task, retain separate baseline,
     instrumented training and final profile-use identities. Train representative
     inputs and measure the final build, including held-out workloads. PGO is an
     optimization experiment, not a correctness proof or a reason to clone caches.

3. **Reduce work and improve representations**
   - **Case 1: Represent geometry as segments instead of individual points — Rust AoC 2019**
     - Signal: runtime and memory scale with the length of a path even though the question concerns intersections.
     - Experiment:
       - Store each wire as axis-aligned line segments.
       - Compute intersections between segments instead of enumerating every visited point.
       - Consider sorted lookup or binary search after establishing the simpler representation's benefit.
       - Preserve endpoint, overlap, and distance semantics for the actual problem.
     - Historical result: Day 3 fell from roughly 20 ms to 130 µs with segment intersection, then to about 28 µs with further binary-search optimization. These are one puzzle's timings, not the whole suite.
     - A separate interpreter improvement buffered output until more input was needed, reducing repeated switching between interpreter and application logic.
     - Source: [author's r/adventofcode post and follow-up](https://www.reddit.com/r/adventofcode/comments/igwi11/).
   - **Case 2: Compact an AST and allocate it by lifetime — Oxc**
     - Signal: profiles show many small allocations, expensive recursive destruction, or cache pressure during tree traversal.
     - Experiment:
       - Put nodes with a common lifetime in an arena and release them together.
       - Box large enum payloads to reduce the size of the enum carried throughout the tree.
       - Use narrower offsets only when the input-size limit makes them valid.
       - Store short strings inline when their distribution justifies it.
       - Inspect global string interning for lock contention during parallel parsing.
     - Historical results: arena allocation improved performance by about 20%; boxing enum variants by about 10%; removing the contended string interner improved parallel parsing by about 30%. These are separate measurements.
     - Tradeoffs: lifetime complexity, pointer indirection, and input-size constraints. Do not assume arenas or boxing improve every tree.
     - Sources: [r/rust discussion](https://www.reddit.com/r/rust/comments/1fuj0qg/), [Oxc technical write-up](https://oxc.rs/docs/learn/performance.html).
   - **Case 3: Keep a Python API while executing validation in Rust — Pydantic**
     - Signal: profiling attributes meaningful time to repeated validation and Python-level dispatch.
     - Experiment:
       - Move the validation hot path into a Rust extension while preserving required API behavior.
       - Compose small validators into a tree rather than requiring a model object for every validation.
       - Where applicable, parse JSON directly into the validated result, avoiding an intermediate Python representation.
       - Measure boundary conversions and custom Python callbacks as part of the real workload.
     - Historical result: early Pydantic V2 benchmarks reported about 17× faster validation of a typical model, with substantial variation across cases versus V1.9.1.
     - Attribution: this combined a Rust implementation with changes to validator structure. It does not isolate language choice as the sole cause.
     - Sources: [r/Python discussion](https://www.reddit.com/r/Python/comments/yleubq/pydantic_2_rewritten_in_rust_was_merged/), [design and early benchmarks](https://pydantic.dev/articles/pydantic-v2).
   - **Case 4: Replace general hash tables with custom interning and tail-call dispatch — Carbon Lexer**
     - Signal: compiler frontend or parser profiles show identifier interning hash lookups/insertions and branch mispredictions in character dispatch loops dominating latency.
     - Experiment:
       - Build realistic microbenchmarks for lookup hits and insertion sequences alongside histogram-matched synthetic source inputs.
       - Replace general-purpose maps (e.g., Abseil `flat_hash_map`) with domain-tailored probe layouts and inline string comparison where key distributions are skewed.
       - Use SIMD scanning and tail-call table dispatch (`musttail`) to flatten unstructured text scanning loops.
     - Historical result: Carbon's custom hash table achieved roughly 23% faster lookup hits and up to 2× faster insertion sequences than Abseil's `flat_hash_map`, reaching 10M lines/s lexing/parsing throughput on Apple M4.
     - Limits: custom hash tables require careful probing/load-factor tuning; `musttail` relies on LLVM tail-call guarantees not yet stable in standard Rust.
     - Source: Chandler Carruth — NDC Toronto 2026.
   - **Case 5: Eliminate L1 table lookups with register permutations and early termination — Pinecone Vector Search**
     - Signal: high-dimensional search or quantization kernels stall on L1 cache lookups into small codebooks or scan full inverted lists unnecessarily.
     - Experiment:
       - For sparse inverted indexes with iterative pointer lookups, use algorithmic early termination (MaxScore) instead of forcing SIMD.
       - For dense quantized indexes (IVF-PQFS), keep lookup tables inside 512-bit vector registers and use in-register byte permutation intrinsics (`_mm512_permutex2var_epi8`) instead of L1 memory gathers.
       - Compress f32 vectors into m-bit codes aligned to u64 boundaries to unlock 256-bit AVX2 bit-level scanning.
     - Historical results: MaxScore delivered 5–10× latency improvement on sparse indexes; u64-aligned bit codes yielded ~6× speedup on Ice Lake AVX2; register permutation via `_mm512_permutex2var_epi8` yielded 3× p50 latency improvement over naive Rust PQ.
     - Limits: AVX-512 register permutation is x86-specific and requires runtime feature detection or target pinning; early AVX-512 silicon can downclock cores.
     - Source: Building High Performance Search Indexes in Rust with SIMD.
   - **Case 6: Shrink hot data structures below LLVM's 128-byte `memcpy` threshold — `rustc` Trait Solver (July 2026)**
     - Signal: DHAT copy profiling or Cachegrind shows a disproportionate share of time spent inside `memcpy` moving struct/enum elements in vectors or stacks.
     - Experiment:
       - Inspect element sizes (`std::mem::size_of::<T>()`) of hot collections and pass-by-value structs.
       - On standard targets, LLVM lowers moves of values larger than **128 bytes** into `memcpy` calls instead of register/load-store instructions.
       - Shrink hot types to `<= 128` bytes (by packing fields, narrowing indices, or boxing cold payloads) and eliminate redundant moves.
     - Historical result: in `rustc`'s new trait solver, shrinking a hot vector element from 136 bytes to 104 bytes and cutting 2/3 of its moves eliminated `memcpy` dominance and cut wall-time by **40%** on the two worst-affected crates.
     - Limits: the 128-byte threshold is target/ABI-dependent; verify generated IR/assembly to confirm scalar/SIMD load-stores replace `memcpy` without adding heap-allocation overhead.
     - Source: Nicholas Nethercote — How to speed up the Rust compiler in July 2026.
   - **Case 7: Eliminate no-op virtual dispatch on visitor hooks — Clippy (July 2026)**
     - Signal: profiler flamegraphs show high call overhead in AST/HIR visitor traits where most concrete implementations leave the majority of visitor methods as empty defaults.
     - Experiment:
       - Avoid dynamic dispatch (`&dyn LintPass` / trait objects) for methods that are no-ops on a given pass, or track per-pass bitmasks / registration tables so the driver invokes only hooks actually overridden by each pass.
     - Historical result: eliminating no-op virtual dispatch calls for Clippy lint visitor methods yielded **10–30%** runtime reductions across Clippy benchmarks.
     - Limits: adds registration bookkeeping; worthwhile only when visitor fan-out is high and most hooks are empty.
     - Source: Nicholas Nethercote — July 2026 compiler performance report.

### Simplify numeric hot paths and expose vectorization

   - **Case 8: Specialize integer image arithmetic — image-rs fast_blur**
     - Signal: profiles of integer image data show float conversion, rounding, clamping, or division dominating the inner loop.
     - Experiment:
       - Use a sufficiently wide integer accumulator for the u8 path.
       - Preserve rounding behavior with a proven integer formulation.
       - Precompute division information when the denominator is constant across a pass; replace per-element division with a proven multiply-and-shift formulation where valid.
       - Select the accumulator through types so the float path remains appropriate for float images.
     - Historical result: up to 5.9× faster for u8 images; one x86_64 benchmark went from 51.1 ms to 8.6 ms. Integer accumulation alone gave about 1.83×.
     - Correctness conditions: establish accumulator bounds and reciprocal validity; retain a fallback for oversized kernels and check output equivalence.
     - Sources: [r/rust discussion](https://www.reddit.com/r/rust/comments/1td4ew7/), [implementation and benchmarks](https://apas.tel/blog/optimizing-image-rs-blur).
   - **Case 9: Process uniform chunks — Hamming distance**
     - Signal: a byte-wise loop performs the same independent operation on every element.
     - Experiment:
       - Assert equal input lengths, then use `chunks_exact(8)` (or `as_chunks::<8>()`) on both byte slices.
       - Load each chunk through `u64::from_ne_bytes`, XOR the words, and sum `count_ones()`.
       - Handle the remaining bytes separately.
       - Inspect generated code to verify the intended compiler optimization; compare on the target architecture before introducing handwritten SIMD.
     - Historical result: on one Linode machine, a 1,024-bit comparison took 16 ns versus 80 ns for the naive loop. On the author's M2 Max, naive implementations were much closer.
     - Limits: results depend on CPU features and input length. Increasing chunk width to u128 helped some small M2 benchmarks but regressed others.
     - Sources: [r/rust discussion](https://www.reddit.com/r/rust/comments/1hk0bry/), [complete implementation and results](https://emschwartz.me/unnecessary-optimization-in-rust-hamming-distances-simd-and-auto-vectorization/).
   - **Case 10: Opt into scoped float reassociation and FMA — NoiseLang Monte Carlo (algebraic_*)**
     - Signal: float reductions (sums, dot products, polynomials) serialize across loop iterations or require manual multi-accumulator unrolling because strict IEEE 754 rounding blocks LLVM reordering and FMA fusion.
     - Experiment:
       - Replace strict `+`, `-`, `*`, `/` in associative reductions and polynomial loops with Rust 1.98's `algebraic_add`, `algebraic_sub`, `algebraic_mul`, and `algebraic_div` (setting LLVM `reassoc`, `contract`, `arcp`, and `nsz` flags locally instead of module-wide `-ffast-math`).
       - Keep strict operators wherever rounding order is load-bearing (Kahan compensated summation, Cody-Waite range reduction, or threshold comparisons before `floor`/`ceil`).
       - Inspect generated assembly to compare compiler-selected SIMD lane width and fused multiply-add emission (`fmla` / `vfmadd`) against manual unrolling.
     - Historical results:
       - On Apple M4 Pro, NoiseLang's `power_sums` (Σx and Σx²) rose from 1.9B elements/s (naive strict) and 6.3B elements/s (8 handwritten lanes) to 10.4B elements/s (16 compiler-vectorized lanes using `fmla.2d`, ~1.65× faster than manual unrolling).
       - End-to-end NoiseLang benchmarks improved substantially (e.g., 64-uniform correlation fell from 104.2 ms to 24.2 ms; `rand::rotation(64)` fell from 15,908 ms to 4,231 ms).
     - Limits: outputs are non-deterministic/not bit-identical across architectures or compiler versions (though valid floats, never UB). Never use on hashes, checksums, or error-compensating formulas where real-number identities cancel out the correction term.
     - Sources: Manu Martínez-Almeida's NoiseLang write-up, r/rust discussion.
   - **Case 11: Separate accuracy-critical boundaries from algebraic inner loops — SSD & Audio DSP**
     - Signal: element-wise distance kernels (SSD, Euclidean distance, FIR filters) stall on serial float dependency chains over medium/large buffers, while already-parallel element-wise transforms show no gain.
     - Experiment:
       - Apply `algebraic_sub`, `algebraic_mul`, and `algebraic_add` inside the inner slice loop while keeping strict IEEE addition at chunk/outer accumulation boundaries.
       - Benchmark across buffer sizes (e.g., 64 to 512+ frames) to locate the crossover point where vector setup amortizes.
     - Historical results:
       - In Python⇒Speed's SSD benchmark, `ssd_optimized` cut elapsed time from 628.7 µs to 371.1 µs and reduced retired instructions per element from 4.5 to 1.0.
       - In Rust 1.98 audio DSP benchmarks, 512-frame dot products sped up by 6.94× and 64-tap FIR filters by 3.51×, while element-wise gain/mixing saw ~1.00× (already vectorized under strict rules).
     - Limits: operations without cross-iteration dependencies (gain, mixing) do not benefit from `algebraic_*`.
     - Sources: Python⇒Speed: Faster floating point math with Rust's new API, Classmethod Rust 1.98 Audio DSP benchmarks.
   - **Case 12: Combine as_chunks autovectorization with runtime multiversioning — 2026 Rust SIMD**
     - Signal: portable release builds without `-C target-cpu=native` fall back to baseline SSE2 on x86_64, or large/branchy loop bodies cause LLVM's autovectorizer to bail out silently.
     - Experiment:
       - Slice inputs with `slice::as_chunks::<N>()` to strip bounds checks and expose fixed-width lanes.
       - Use `#[multiversion::multiversion(targets = "simd")]` or capability-token crates (`fearless_simd`, `pulp`) to compile specialized AVX2/AVX-512/NEON paths with runtime dispatch.
       - Verify assembly (`cargo-show-asm`) to confirm vector instruction emission.
     - Historical results: 2026 ecosystem benchmarks show `as_chunks` + runtime multiversioning recovers most of the gap to explicit intrinsics on x86_64 in safe, portable Rust.
     - Limits: autovectorization breaks easily if loop bodies grow too large; multiversioning multiplies binary size and compile time across target feature sets.
     - Sources: Sergey Davidoff: The state of SIMD in Rust in 2026, Laura Esteves: The state of SIMD in Rust in 2026.

### Reduce coordination, contention, and async overhead

   - **Case 13: Batch instrumentation and separate per-thread counters — hotpath-rs**
     - Signal: channel sends, thread unparking, or cache coherence dominate otherwise small operations.
     - Experiment:
       - Accumulate measurements per thread and send them in batches.
       - Bound or flush batches according to acceptable reporting delay and memory use.
       - Check whether independent per-thread counters share cache lines; separate them using padding/alignment appropriate to the target.
       - For async allocation attribution, instrument individual future polls rather than leaving a thread-local measurement frame active across an `await`.
     - Historical results:
       - Batching reduced average measurement overhead from about 500 ns to 80 ns.
       - `#[repr(align(64))]` on per-thread allocation statistics reduced an eight-thread allocation benchmark from about 3,700 ms to 500 ms.
     - Limits: the allocation benchmark was deliberately extreme; 64 bytes was appropriate to the example, not a universal cache-line guarantee. Poll instrumentation fixed measurement correctness rather than demonstrating a separate runtime speedup.
     - Sources: [r/rust discussion](https://www.reddit.com/r/rust/comments/1tb7n30/), [profiler engineering write-up](https://hotpath.rs/blog/rust-performance-profiling).
   - **Case 14: Make independent work share immutable data — Rust AoC 2024**
     - Signal: iterations are independent except for avoidable mutation of shared state.
     - Experiment:
       - Keep the common grid immutable and put iteration-specific state in each task.
       - Try Rayon parallel iteration, measuring thread-pool and reduction overhead.
       - Keep caches local when a synchronized shared cache costs more than repeated local work.
       - When a small set of modes changes arithmetic or tracking requirements, try const generics so specialization can remove unnecessary work.
     - Historical results: one grid problem improved from 29.75 s to 4.09 s after refactoring and parallelizing. Const generics improved another problem's part 1 by 79% and part 2 by 13.5%.
     - Limits: Rayon helped only five of 25 days. State whether pool startup is included, and do not extrapolate puzzle-specific gains to general services.
     - Sources: [r/rust discussion](https://www.reddit.com/r/rust/comments/1hp68dc/), [author's optimization notes](https://nindalf.com/posts/optimising-rust/).
   - **Case 15: Tune async batch writes and compression together — Rigatoni**
     - Signal: a Rust ingestion pipeline spends time serializing, transferring, or scheduling many small writes.
     - Experiment:
       - Benchmark serialization, compression, batch size, timeout, and concurrent write count separately.
       - Compare compressed output with uncompressed output end to end, including CPU and transfer cost.
       - Sweep concurrency; stop increasing it when contention or queueing outweighs overlap.
     - Historical result: the author reported ZSTD S3 writes 14% faster than GZIP and 33% faster than uncompressed JSON. Additional concurrent writes had diminishing returns.
     - Limits: the S3 benchmark used LocalStack. Recheck real network latency, object sizes, CPU, and memory before choosing production settings. The post's sample configuration is not a universal optimum.
     - Sources: [r/dataengineering benchmark post](https://www.reddit.com/r/dataengineering/comments/1pbgg5e/comprehensive_benchmarks_for_rigatoni_cdc/), [project benchmark report](https://valeriouberti.github.io/rigatoni/performance).
   - **Case 16: Remove cache-scan pauses and then optimize the Rust service — Discord**
     - Signal: tail latency correlates with tracing-GC scans of a large live cache; smaller caches reduce pauses but increase database misses.
     - Historical method:
       - Port the bounded Read States service to Rust, releasing cache entries on eviction without tracing-GC scans.
       - Profile the Rust version and switch its LRU backing map from HashMap to BTreeMap for memory savings.
       - Reduce copies and replace the metrics library with one using better concurrency.
       - Increase cache capacity only after measuring memory use and miss rate.
     - Historical result: the Rust port eliminated periodic latency spikes; subsequent tuning improved CPU, memory, and latency. The article does not supply one portable speedup multiplier.
     - Limits: this was one service, with the initial port completed in 2019. It is not a current benchmark of Go versus Rust, and BTreeMap is not universally faster or smaller for every workload.
     - Sources: [r/programming discussion](https://www.reddit.com/r/programming/comments/eyuebc/why_discord_is_switching_from_go_to_rust/), [Discord engineering article](https://discord.com/blog/why-discord-is-switching-from-go-to-rust).
   - **Case 17: Transfer buffer ownership for io_uring & kTLS — Luna HTTP**
     - Signal: high-throughput network proxies show syscall overhead dominating epoll-based I/O on large payloads, while Rust's borrow-based AsyncRead/AsyncWrite traits risk use-after-free if a cancelled/leaked future drops a buffer still held by the kernel.
     - Experiment:
       - Adopt an ownership-passing completion interface (io_uring / tokio-uring style) where buffer ownership moves into the I/O future until kernel completion, paired with kernel TLS (kTLS) offload and registered fixed buffers.
       - Measure CPU cycles and P99 latency separately across small and large request sizes, testing custom vs. general allocators (mimalloc).
     - Historical result: Luna used fewer CPU cycles than Hyper on large HTTP/1 and HTTP/2 requests (including with TLS/kTLS), but regressed on small requests due to allocator and ring setup overhead.
     - Limits: Linux-specific (io_uring); requires rethinking trait boundaries around owned buffers and validating small-message latency before replacing epoll runtimes.
     - Source: Amos — Rust + io_uring + kTLS: How Fast Can We Make HTTP?.
   - **Case 18: Offload data-parallel kernels to GPUs via MIR aliasing & LLVM Offload — Upstream Rust (August 2026)**
     - Signal: compute-bound array kernels spend significant time copying buffers between host and GPU or fail to fuse transfers because host pointer aliasing cannot be proven statically.
     - Experiment:
       - Evaluate upstream Rust GPU offloading (`extern "gpu-kernel"` / `core::intrinsics::offload`) targeting NVPTX or AMDGPU.
       - Rely on Rust's borrow checker (`&` / `&mut` `noalias` guarantees) so LLVM Offload can fuse consecutive host-device transfers and hoist transfers out of loops automatically without manual CUDA/HIP pointer annotations.
     - Historical result: 2026 research benchmarks showed safe upstream Rust GPU kernels matching hand-optimized CUDA and HIP C++ performance while retaining memory safety.
     - Limits: requires nightly/upstream offload toolchain support and supported GPU backends; transfer amortization still depends on arithmetic intensity and kernel launch overhead.
     - Source: Drehwald et al. — Offloading Rust to GPUs via LLVM Offload (August 2026).

### Optimize compiler execution, pass pipelines, and toolchain construction

   - **Case 19: Change compiler build settings and remove repeated work — rustc, March 2024**
     - Target: how fast rustc compiles programs.
     - Historical methods and separate mean wall-time reductions:
       - Build Linux rustc with one codegen unit: 1.57%.
       - Mark generated Debug::fmt implementations inline: 1.33%.
       - Add a cache to avoid repeated hash-table lookups: 1.20%.
     - Apply selectively:
       - In a Rust application, benchmark codegen-unit changes against runtime, binary size, and build-time costs.
       - Add caching only when repeated work is measured and cache invalidation and memory costs are understood.
       - Use profiling and generated code to justify inlining; excessive inlining can increase instruction-cache pressure.
     - Limits: the historical codegen-unit change increased the time needed to build rustc itself. The reported reductions cannot be added or assumed to apply to another program.
     - Sources: [r/rust discussion](https://www.reddit.com/r/rust/comments/1b7i7r5/), [compiler performance report](https://nnethercote.github.io/2024/03/06/how-to-speed-up-the-rust-compiler-in-march-2024.html).
   - **Case 20: Compact compiler data structures and remove frequent overhead — LLVM 23**
     - Target: compiler execution, not generated application runtime (landed in rustc September 2026).
     - Historical methods:
       - Improve hash tables through linear probing, better deletion, compact occupancy bits, and better hashing.
       - Allocate dominator-tree nodes with a bump allocator and avoid unnecessary per-node allocations.
       - Replace pointer-keyed hash maps with dense block numbers where valid.
       - Move vector-growth code out of the hot path and reduce metadata lookup indirection.
     - Historical result: the report describes a 6.75% improvement in its stage2-O3 compile-time-tracker configuration; the DenseMap change accounted for a separately measured 1.27% improvement.
     - Limits: preserve the tracker's actual metric when reproducing a claim rather than relabeling it as wall time. Check Rust's bundled LLVM version and benchmark Rust workloads separately.
     - Sources: [r/cpp discussion](https://www.reddit.com/r/cpp/comments/1vvj5e4/compiletime_improvements_in_llvm_23/), [technical report](https://aengelke.net/llvm23-ct.html).
   - **Case 21: PGO for secondary toolchain binaries & incremental cache promotion — rustc / rustdoc / Clippy (July–Sept 2026)**
     - Target: developer inner-loop latency across docs, linting, and incremental rebuilds.
     - Historical methods:
       - Include secondary tools (rustdoc, clippy) in PGO training corpora rather than training PGO solely on rustc builds.
       - Optimize how incremental compilation promotes disk-cached queries into memory and deduplicate trait-impl sorting work.
       - Evaluate alternative debug backends (cranelift, experimental TPDE) and parallel linkers (wild) for -O0 clean builds.
     - Historical results:
       - Across July–September 2026, rustc-perf recorded a 5.59% mean wall-time reduction (with rustdoc dropping 37.92%) followed by another 4.57% mean reduction across 629 benchmarks.
       - Enabling PGO for Clippy (#159642) cut wall time by up to 18%, and incremental cache-promotion changes (#153122) reduced instruction counts by up to 6%.
     - Limits: applies to toolchain execution; TPDE (10–20× faster -O0 codegen) and crate slicing remain experimental roadmap items.
     - Sources: Nicholas Nethercote: July 2026 report, September 2026 report, Rust 2026 Fast Builds Roadmap.
   - **Case 22: Combine compiler profiling and binary layout optimization — Clang toolchain**
     - Target: execution speed of the compiler and related tools.
     - Historical method: build Clang using mimalloc, profile-guided optimization (PGO), link-time optimization (LTO), and LLVM BOLT.
     - Historical result: one r/cpp author reported Clang 1.8–1.85× faster than their system compiler with the combination. Their wider build improvements also involved dependency packaging, modules, and linking changes.
     - Transferable experiment:
       - Gather profiles from representative workloads.
       - Evaluate PGO and LTO; where supported, evaluate BOLT's post-link layout optimization.
       - Measure individual changes and the combination, including startup, binary size, and maintenance cost.
       - For Rust-produced binaries, establish target/platform support and Rust-specific profiling procedures before applying this idea.
     - Limits: this anecdote does not isolate BOLT, PGO, LTO, or allocator contributions and does not prove the same gain for Rust. C++ modules are not a Rust optimization technique.
     - Source: [author's r/cpp post and methodological discussion](https://www.reddit.com/r/cpp/comments/1wet7rn/how_i_speed_up_my_overall_build_times_by_4x_and/).
   - **Case 23: Guardrailed iterative kernel search & strict-numerical fusion — Automated Optimization**
     - Signal: a hot kernel lags state-of-the-art libraries or memory bandwidth, and ad-hoc tuning risks introducing unsafe UB, breaking floating-point determinism, or mistaking IR instruction counts for runtime speed.
     - Experiment:
       - Lock down hard invariants before searching: zero unsafe (or strict Miri/Alive2 bounds), deterministic execution, default target CPU flags unless portable multiversioning is explicit, and an automated Criterion harness against SOTA baselines.
       - When strict bitwise float equivalence is required across architectures, use canonical pairwise reductions while searching over storage layouts (CSR, DIA, matrix-free), traversal decompositions, SIMD widths, and kernel fusion across barriers.
       - Remember from empirical -O3 pass studies that IR instruction count does not reliably predict runtime, and -O3 exhibits non-monotonic phase transitions (6.6–9.7% pass regressions on PolyBench/C); always validate finalists on target hardware counters.
     - Historical results:
       - Guardrailed safe-Rust search achieved 2× to 32× speedups over established Rust crates across UMAP, GBDTs, word clouds, and template engines without `-C target-cpu=native`.
       - Bitwise-identical sparse-solver schedule search (`simd_lanes` + kernel fusion) achieved ~1.51× on Intel Xeon 4114 (17.48 ms to 11.58 ms) and ~1.70× on Apple M4 (3.40 ms to 2.00 ms) with identical verification hashes.
     - Limits: automated search results combine algorithmic and layout changes; verify on held-out inputs to prevent overfitting.
     - Sources: Max Woolf: Writing Rust code that's faster than SOTA libraries, Multi-Dimensional Per-Pass Empirical Study of LLVM -O3 (arXiv:2606.31238), The Secret to High-Performance C++ (Schedule Search).
   - **Case 24: Specialize runtime loop-invariant branches & lambdas via embedded LLVM JIT — HPC Simulation (November 2026)**
     - Signal: ahead-of-time (`-O3`) compute kernels suffer branch divergence or indirect call overhead from runtime configuration flags and user-supplied closures/lambdas that stay constant throughout a simulation run.
     - Experiment:
       - Embed LLVM JIT specialization at simulation startup to inspect kernel IR, fold runtime-constant conditionals, and inline virtual/closure callbacks directly into the hot loop before execution.
       - Keep entry-block `alloca` placement clean and avoid high-in-degree basic blocks so SROA/Mem2Reg and register allocation stay fast.
     - Historical result: presented at LLVM-HPC2026, runtime IR specialization of C++ lambdas and loop-invariant conditionals cut multiphysics GPGPU iteration times by up to **35%** while reducing AOT build times.
     - Limits: JIT compilation latency must be amortized over long simulation runs; introduces runtime LLVM dependency and code-signing/memory-protection considerations.
     - Source: Kuron — Zero-Overhead Polymorphism on GPGPUs with LLVM JIT (SC26 / LLVM-HPC2026).

## Verified code generation ("vericoding") and proof-guided synthesis

Use this workflow when synthesizing new kernels, parsers, data structures, or concurrent state machines from a formal specification—or migrating unsafe/high-risk Rust/C modules—so correctness and invariant preservation are machine-checked rather than left to best-effort generation alone.

1. **Separate specification, synthesis, and proof checking:**
   - Validate the specification first (via property-based/randomised tests and deliberately broken output mutations) before synthesizing code or proofs; a green proof against a vacuous spec proves nothing.
   - Distinguish auto-active verifiers (Verus, Creusot, Dafny) from model checkers (Kani) and interactive proof assistants / functional translation (Aeneas + Lean 4, Lean-MLIR).
2. **Match the tool to the verification boundary:**
   - **Kani + Miri:** panic/overflow/UB freedom and bounded loop checks in unsafe or SIMD kernels with minimal annotation overhead.
   - **Verus:** full functional contracts (`requires`/`ensures`), termination (`decreases`), ghost state, and custom unsafe/concurrent invariants.
   - **Creusot:** deductive verification over safe Rust using Pearlite specs (`@` models, `^` final borrow prophecies) discharged via Why3.
   - **Charon + Aeneas -> Lean 4:** annotation-free safe Rust lifted to pure Lean 4 functions for interactive mathematical proofs.
   - **Z3 / Lean-MLIR / Alive2:** bitvector arithmetic, rewrite laws, and Rust-to-LLVM IR refinement.
3. **Run a staged synthesis loop (Spec -> Synthesize & Verify -> Audit TCB -> Lower & Measure):**
   - See [vericoding and formal proof harnesses](references/vericoding-and-proofs.md) for copy-pasteable starter templates, bug-class routing, and trusted-computing-base (TCB) audit checklists.

## Apply optimizations as verified, mechanical batches

When many rewrites are applied by tooling (codemods, scripted batches), keep the original optimized artifact as the fixed reference and verify every rewritten unit against it, not only against the previous rewrite.

- Check the identity law before rewriting: lifting the code into units and regenerating it must reproduce it exactly.
- Keep generation deterministic: the same inputs and tool versions must give byte-identical output; rerun once to check.
- Pair each verifier with a deliberately broken variant that it must refuse (a canary). A verifier that accepts it is not checking that code; see the Alive2 loop-unrolling finding in the proof reference.
- Leave binary-only effects (PGO block layout, BOLT, LTO inlining) to recompilation; spell only semantics in source.

## Hand off a result another agent can reproduce

- Record the target operation, baseline revision, hardware/toolchain, inputs, and exact commands.
- Record the measured bottleneck and the case that motivated the experiment.
- Describe the actual implementation change and required semantic constraints.
- Include before/after absolute measurements, relative change, variability, and correctness checks.
- State which costs were included and which effects remain unisolated.
- Distinguish reproduced results from historical claims and proposed experiments.
- Keep source links beside their claims. Recheck current tool documentation before relying on version-specific flags or APIs.

## Appendix: Hyper-Optimized Rust Crates & Strategies (2026 Ecosystem)

- **fearless_simd** — Cross-platform SIMD (x86_64, AArch64): capability tokens + `kernel!` macros mixing portable SIMD with raw intrinsics; feature-gates intrinsic wrappers to avoid macro expansion bloat.
- **pulp / macerator** — Dynamic SIMD multiversioning: dispatches generic kernels across runtime-detected AVX-512 / AVX2 / NEON without `-C target-cpu=native` (trades higher monomorphization compile time for portable peak throughput).
- **archmage** — Zero-overhead SIMD tokens: pairs zero-sized CPU feature proof tokens with `safe_unaligned_simd` to eliminate unsafe load/store boilerplate.
- **zerocopy** — In-place memory casting: proves alignment, layout, and absence of uninitialized padding at compile time (`FromBytes` / `IntoBytes`), verified with Miri and Kani; list `zerocopy` and `zerocopy-derive` separately in Cargo.toml to parallelize builds.
- **rkyv** — Zero-copy deserialization: encodes relative pointers directly in buffers for zero-allocation in-place reads (best when schemas are fixed).
- **memchr / aho-corasick** — Substring & multi-pattern search: runtime-dispatched `#[target_feature]` routines with zero proc-macro dependencies for fast distro builds and compile times.
- **masstree (Rust port)** — Concurrent ordered map: pairs cache-line-aware trie/B-tree nodes with mimalloc (`--features mimalloc`) to eliminate allocator contention on small concurrent node allocations (r/rust discussion).
- **sseer** — Streaming SSE parser: replaces combinator parsing and per-line `String` allocations with `memchr` scanning over `bytes::Bytes` slices (reported at 585× fewer allocations and 1.5–4.3× higher throughput than eventsource-stream).
