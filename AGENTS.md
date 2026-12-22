> This repository's own agent rules. Self-contained: no rules are imported from outside this repository.

# AGENTS.md

Guidance for coding agents working in this repository.

## What this repository is

This is an **agent skill**, not a software project. There is no build, no
tests, and no dependencies. The content is documentation: one entry-point
skill file plus four reference workflows.

## Entry point

Read `SKILL.md` first. It contains the diagnostic routing table that maps a
profiler symptom to case studies, a reference document, and a first action.
Follow links from `SKILL.md` into `references/` only when the routing table
points there.

## Rules for edits

- Keep the YAML frontmatter in `SKILL.md` valid: `name` must stay
  `rust-llvm-performance`, and `description` must keep its trigger wording
  (when to load the skill).
- Do not convert author-reported performance numbers into verified claims.
  The only reproduced finding is the Alive2 loop-unrolling result in
  `references/proof-guided-optimization.md`; mark it as reproduced and keep
  the rest labeled as author-reported.
- Preserve the evidence hierarchy: application runtime, compiler execution,
  and compiler construction are three different targets. Do not mix them in
  one claim.
- Keep tables and cross-references intact: the routing table and the
  reference links are the skill's navigation surface.
- Match the existing voice: imperative, short sentences, one instruction per
  sentence (ASD-STE100 style).

## How agents should use the skill

1. Profile before reading anything else in this repo.
2. Use the routing table to pick a case and a first experiment.
3. Record a reproducible baseline before transforming code.
4. Verify correctness of rewrites and `unsafe` code with the harnesses in
   `references/vericoding-and-proofs.md`.
5. Report trade-offs per metric; do not hide a regression behind one
   aggregate score.
