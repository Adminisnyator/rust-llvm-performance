# Zero-copy, branchless, algebraic float and size-specific Rust optimization

Use this reference when profiles identify copying, materialization, branch
misprediction, serial float reductions, or a small compute/memory kernel. Change
the measured cost while preserving API behavior, ownership and resource
constraints. No technique below implies a speedup without measurement on the
selected target.

## Remove copies before making copies faster

- Map the data path: producer, parser/transform, queue, serialization and consumer.
  Count copies and allocations across the complete operation, including wrapper,
  FFI and kernel boundaries. Name which copy is removed; a borrowed API alone is
  not evidence of an end-to-end zero-copy path.
- Try borrowed slices/strings, ranges into an owned input, streaming parsers,
  buffer reuse and direct output serialization before adding shared ownership.
  A tiny borrowed result can retain a huge input; compare retained bytes and
  lifetime against copying just that result.
- Keep hot stack/vector elements under LLVM's inline move threshold (128 bytes
  on standard targets). Values larger than 128 bytes lower to `memcpy` calls on
  moves; shrinking structs or boxing cold fields below that boundary eliminates
  hidden `memcpy` traffic.
- Use scatter/gather I/O such as `IoSlice`/vectored writes when it avoids building
  a contiguous intermediate buffer. Advance correctly after partial writes and
  preserve cancellation/backpressure behavior. Scatter/gather does not itself
  prove the kernel performs no copies.
- For high-throughput Linux networking or storage, evaluate completion-based
  `io_uring` with registered fixed buffers, `O_DIRECT`, and `kTLS` offload.
  Pass buffer ownership into the I/O future until completion rather than
  borrowing across `.await` points so cancellation cannot cause use-after-free.
  Benchmark small vs. large payloads separately—ring setup can regress tiny requests.
- For shared or asynchronous buffers, define the owner, mutation permission,
  recycling point and completion condition. A successful submission is not
  necessarily permission to reuse memory. Measure reference-count traffic,
  pinned pages, queue depth, peak memory and slow-consumer retention.
- Consider mmap/shared memory or platform transfer APIs only when the workload
  and existing boundaries support them. Verify actual fallback/copy behavior,
  completion semantics and buffer lifetime against that platform's documentation.
  Do not bypass routing, authorization or descriptor ownership to avoid a copy.
- Reinterpreting bytes as `&T` requires valid alignment, layout, lifetime, bit
  patterns and aliasing, plus the format's endian rules. Use `zerocopy`
  (`FromBytes`/`IntoBytes`) or `bytemuck` to prove layout invariants statically.
  Zero-copy does not make packed fields, uninitialized padding or arbitrary wire
  bytes valid Rust values.

```rust
use std::io::{IoSlice, Write};
use zerocopy::{FromBytes, Immutable, IntoBytes, KnownLayout};

// Statically proven zero-copy wire header: no padding, explicit endianness
#[repr(C)]
#[derive(FromBytes, IntoBytes, KnownLayout, Immutable, Clone, Copy)]
pub struct PacketHeader {
    pub magic: [u8; 4],
    pub payload_len_be: [u8; 4],
}

pub fn parse_and_forward<W: Write>(
    wire_bytes: &[u8],
    out: &mut W,
) -> std::io::Result<usize> {
    // Zero-copy prefix cast: verifies alignment and buffer length at runtime
    let (hdr, rest) = PacketHeader::ref_from_prefix(wire_bytes)
        .map_err(|_| std::io::Error::from(std::io::ErrorKind::InvalidData))?;
    let payload_len = u32::from_be_bytes(hdr.payload_len_be) as usize;
    let payload = rest
        .get(..payload_len)
        .ok_or_else(|| std::io::Error::from(std::io::ErrorKind::UnexpectedEof))?;

    // Vectored write avoids allocating a contiguous staging buffer
    let bufs = [IoSlice::new(hdr.as_bytes()), IoSlice::new(payload)];
    out.write_vectored(&bufs)
}
```

## Compare branches, branchless candidates, and scoped algebraic floats

- Measure the branch distribution, predictability and work skipped by each path.
  Compare realistic and shuffled/adversarial inputs; a predictable branch can be
  cheaper than unconditional arithmetic, loads or both expensive alternatives.
- Inspect optimized IR and target assembly: `if` can become `csel`/`cmov`, while
  a source-level selection can still become a branch. Preserve the compiler/CPU
  flags and check instruction count, dependency depth and register pressure.
- Check eager evaluation. `condition.then_some(expression)` evaluates the
  expression even when false; `condition.then(|| expression)` is lazy. A masked
  result does not legalize an out-of-bounds load, invalid shift, division by zero,
  overflow or an unwanted side effect that already occurred.
- For floating-point reductions and polynomial chains (Rust 1.98+), prefer
  scoped `algebraic_add`, `algebraic_sub`, `algebraic_mul`, `algebraic_div`, and
  `algebraic_rem` over module-wide `-ffast-math` or manual multi-accumulator
  unrolling. These attach LLVM fast-math flags (`reassoc`, `contract`, `arcp`,
  `nsz`) locally so LLVM can vectorize reductions across wider lanes and fuse
  multiply-adds (`fmla` / `vfmadd`).
  - Keep strict IEEE operators where rounding order is load-bearing (Kahan
    compensated summation, Cody-Waite range reduction, boundary checks before
    `floor`/`ceil`, or bit-identical cross-platform hashes).
- Preserve integer signedness, width and checked/wrapping/saturating behavior;
  do not rely on debug/release overflow differences. Use bitvector checks for
  arithmetic rewrites and test boundaries. Branchless is not a constant-time
  guarantee: memory access patterns and generated instructions still matter.
- Compare CPU cycles/instructions and branch misses when available, alongside
  elapsed time, code size and memory traffic. Fewer branches alone is not the
  acceptance metric.

```rust
// Scoped algebraic floats (Rust 1.98+): vectorizes + fuses FMA in the inner loop
// while preserving strict IEEE rounding at chunk boundaries.
pub fn dot_product_scoped(a: &[f32], b: &[f32]) -> f64 {
    assert_eq!(a.len(), b.len());
    let (a_chunks, a_rem) = a.as_chunks::<64>();
    let (b_chunks, b_rem) = b.as_chunks::<64>();

    let mut total = 0.0_f64;
    for (ac, bc) in a_chunks.iter().zip(b_chunks.iter()) {
        let mut lane_acc = 0.0_f32;
        for i in 0..64 {
            // Compiler may reassociate and emit FMA within this 64-element block
            lane_acc = lane_acc.algebraic_add(ac[i].algebraic_mul(bc[i]));
        }
        // Strict IEEE accumulation across chunks bounds ULP drift
        total += lane_acc as f64;
    }
    for (&x, &y) in a_rem.iter().zip(b_rem.iter()) {
        total += (x as f64) * (y as f64);
    }
    total
}
```

## Select algorithms by actual work size and target features

- Establish a distribution of lengths, alignments, overlap and match positions.
  Compare the existing optimized library with scalar, word/SIMD and bulk paths;
  beating a deliberately naive loop is insufficient evidence for replacing libc.
- Expose fixed-width chunks to LLVM using `slice::as_chunks::<N>()` (or
  `chunks_exact`) to eliminate bounds checks inside the main loop, and process
  the remainder slice separately.
- For portable binaries without `-C target-cpu=native`, pair chunked kernels
  with runtime feature dispatch (`#[multiversion::multiversion]`, `fearless_simd`,
  or `pulp`) so `x86_64` targets execute AVX2/AVX-512 instead of falling back to
  baseline SSE2. Keep loop bodies small and branch-free so LLVM's autovectorizer
  does not bail out.
- Small calls may favor little setup and compact code. Larger inputs may justify
  vector loops, unrolling or batching. Choose thresholds from measured crossover
  regions on the supported CPU; do not turn one machine's threshold into a
  universal constant. Measure mixed workloads as well as individual sizes.
- Include zero/tiny lengths, just below/at/above vector and dispatch boundaries,
  unaligned addresses, cache-resident and streaming buffers, and saturated memory
  bandwidth. Report small-call latency and bulk throughput separately. Account
  for instruction-cache cost, extra reads/writes and thread coordination.
- Respect `memcpy` non-overlap and `memmove` overlap contracts. SIMD/tail loads
  must stay within valid extents. A string scan that stays within a mapped page
  may still read beyond its Rust allocation or past initialized data; guard-page
  tests do not prove object-bound or initialization safety.
- When implementing raw object-representation copies, preserve uninitializedness.
  Use sound raw-copy/`MaybeUninit` modeling rather than assuming arbitrary FFI
  padding contains initialized integers or SIMD values. Ordinary valid `&[u8]`
  slices have a different contract from arbitrary C object representations.
- In a libc/runtime implementation, inspect for compiler-generated calls back to
  the very primitive being implemented. Idiom recognition or lowering a helper
  to `memcpy`/`memset` can create recursion. Check supported optimization modes,
  codegen and link maps; do not assume release-only inlining establishes safety.

```rust
// Size-threshold dispatch + fixed-width `as_chunks` with zero bounds checks
pub fn hamming_distance(a: &[u8], b: &[u8]) -> u64 {
    assert_eq!(a.len(), b.len());

    // Small inputs avoid wider chunk setup overhead
    if a.len() < 32 {
        return a
            .iter()
            .zip(b.iter())
            .map(|(&x, &y)| (x ^ y).count_ones() as u64)
            .sum();
    }

    let (a_chunks, a_tail) = a.as_chunks::<8>();
    let (b_chunks, b_tail) = b.as_chunks::<8>();

    let mut total: u64 = a_chunks
        .iter()
        .zip(b_chunks.iter())
        .map(|(ac, bc)| {
            let wa = u64::from_ne_bytes(*ac);
            let wb = u64::from_ne_bytes(*bc);
            (wa ^ wb).count_ones() as u64
        })
        .sum();
    for (&x, &y) in a_tail.iter().zip(b_tail.iter()) {
        total += (x ^ y).count_ones() as u64;
    }
    total
}
```

## Formally verifying zero-copy layouts and SIMD/unsafe kernels

- **Zero-copy wire & buffer casting:** Use `zerocopy` (`FromBytes`, `IntoBytes`,
  `KnownLayout`, `Immutable`) so layout, alignment, and absence of uninitialized
  padding are checked at compile time rather than by manual `unsafe` pointer casts.
- **Bounded-loop & `unsafe` slice kernels:** Run **Kani** harnesses over
  hand-written SIMD/word-chunked kernels (`as_chunks`, custom `memchr`/parser
  loops, and tail handlers) to prove all pointer offsets stay within allocated
  bounds and no integer overflow or panic occurs for lengths `0..=N` (see
  [vericoding and formal proof harnesses](vericoding-and-proofs.md)).
- **Custom lock-free / ring-buffer ownership:** Model state transitions and
  buffer-recycling invariants in **Verus** (tokenized state machines) or
  **Creusot** (ghost permissions) when building zero-copy async queues or
  `io_uring` buffer pools where ownership crosses threads or kernel boundaries.

## Measure the complete trade-off

Keep outputs observable and compare equivalent work. Reuse the existing harness
and shared build state. Separate startup, allocation and validation/checksum work
from the timed kernel when that matches the real operation, and state exclusions.
Repeat samples with recorded CPU affinity/frequency conditions where available;
do not change machine policy silently or invent missing hardware counters.

```rust
// Criterion benchmark harness preventing dead-code elimination via black_box
use criterion::{black_box, criterion_group, criterion_main, BenchmarkId, Criterion, Throughput};

fn bench_hamming(c: &mut Criterion) {
    let mut group = c.benchmark_group("hamming_distance");
    for size in [16_usize, 64, 1024, 16_384] {
        let a = vec![0xAA_u8; size];
        let b = vec![0x55_u8; size];
        group.throughput(Throughput::Bytes(size as u64));
        group.bench_with_input(BenchmarkId::from_parameter(size), &size, |bencher, _| {
            bencher.iter(|| hamming_distance(black_box(&a), black_box(&b)));
        });
    }
    group.finish();
}

criterion_group!(benches, bench_hamming);
criterion_main!(benches);
```

If profiling identifies useful PGO targets, train with representative sizes,
branch distributions, alignment and concurrency. Preserve raw profiles and use
matching LLVM profile tools. Benchmark the final profile-use build against the
optimized baseline, including held-out inputs to expose overfitting. Record
throughput, latency, CPU work, allocations, peak/retained memory and code size.
Correctness, ABI compatibility and resource limits remain acceptance conditions.

Primary references:

- [Rust IoSlice](https://doc.rust-lang.org/std/io/struct.IoSlice.html)
- Rust slice::as_chunks
- Rust f32::algebraic_add
- [Rust raw-copy contract](https://doc.rust-lang.org/std/ptr/fn.copy_nonoverlapping.html)
- [Rust MaybeUninit](https://doc.rust-lang.org/std/mem/union.MaybeUninit.html)
- [rustc profile-guided optimization](https://doc.rust-lang.org/rustc/profile-guided-optimization.html)
