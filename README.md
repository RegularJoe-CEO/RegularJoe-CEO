<div align="center">

# Eric Waller

### Founder of [LuxiEdge](https://luxiedge.com)

**Deterministic computing, measured in public.**

I build numerical and AI systems for work where a result should be reproducible—not merely close—when execution conditions change.

[![LuxiEdge](https://img.shields.io/badge/LuxiEdge-Visit%20the%20site-111827?style=for-the-badge)](https://luxiedge.com)
[![Email](https://img.shields.io/badge/Email-e%40ewaller.com-0891B2?style=for-the-badge)](mailto:e@ewaller.com)
[![X](https://img.shields.io/badge/X-%40RegularJoe__Ceo-111827?style=for-the-badge)](https://x.com/RegularJoe_Ceo)

</div>

---

## What I am building

LuxiEdge began with a practical obsession: remove unnecessary numerical work, reduce data movement, and make the path through a computation explicit. Determinism emerged from that work and became the organizing principle.

Today I am building deterministic numerical systems across AI inference, quantitative computing, scientific workloads, and GPU primitives. The commercial engines remain private. The measurements, evaluation binaries, hashes, receipts, limitations, and reproducibility artifacts are published where they can be checked.

> **The standard:** state exactly what was tested, preserve the evidence, and publish the loss when the incumbent wins.

## Start here

| Project | What you can inspect |
|---|---|
| **[LuxiDemo](https://github.com/RegularJoe-CEO/LuxiDemo)** | The public evidence room for LuxiEdge: evaluation binaries, checksums, receipts, benchmark methodology, raw run artifacts, and scoped claims. |
| **[Qwen2-7B inference results](https://github.com/RegularJoe-CEO/LuxiDemo/blob/main/BENCHMARKS.md)** | Batch-invariant inference on an NVIDIA H100, with matched comparisons against vLLM and SGLang, plus determinism and correctness evidence. |
| **[Art of Fugue](https://github.com/RegularJoe-CEO/Art-of-Fugue)** | A small cross-platform demonstration of floating-point drift—and the deterministic alternative. Start here for the problem in its simplest form. |
| **[Deterministic PairHMM](https://github.com/RegularJoe-CEO/Deterministic-PairHMM)** | A methods note, DOI, evaluation binary, and recorded CPU/GPU evidence for configuration-stable score reduction. |
| **[Attention V2 Benchmarks](https://github.com/RegularJoe-CEO/attention-v2-benchmarks)** | Frozen H100/H200 artifacts and a public verifier. It includes the cases where the experimental approach wins and where Flash wins decisively. |

## Current technical focus

- **Deterministic LLM inference** — the same prompt produces bit-identical tested results across batch sizes and repeated runs, without accepting the usual deterministic-mode performance penalty.
- **Deterministic numerical computing** — portable execution policies, canonical reductions, exact output receipts, and evidence that travels with the result.
- **Quantitative and risk workloads** — reproducible books, scenarios, statistics, and risk-state computation.
- **GPU speed** — less data movement, fewer unnecessary trips through memory, and fused work, measured against the tools people already use.
- **Scientific computing** — reproducible reductions and numerical behavior in genomics, orbital mechanics, and related workloads.

## Open-source contribution

I also contribute focused fixes upstream when the problem belongs in the public ecosystem.

- **[rust-bio PR #688](https://github.com/rust-bio/rust-bio/pull/688)** — fixed a PairHMM global-banding origin bug that could score exact matches as impossible; merged September 2026.
- **[mamba2-context-parallel](https://github.com/RegularJoe-CEO/mamba2-context-parallel)** — public work on context-parallel state handling, numerical symmetry, device selection, and validation.
- **[ocaml-vcd-parser](https://github.com/RegularJoe-CEO/ocaml-vcd-parser)** — a focused hardware-trace parsing project.

## Projects from real life

These projects belong here on purpose. I build tools for businesses, family, learning, cooking, energy, and whatever problem is close enough to touch.

| Project | Why it exists |
|---|---|
| **[Rylee’s Lost Creek Ranch](https://github.com/RegularJoe-CEO/rylees-lost-creek-ranch)** | A fourth-grade math adventure built for my family, with ranch jobs, progress tracking, and curriculum-aligned practice. |
| **[Recipe Tables](https://github.com/RegularJoe-CEO/recipe-tables)** | Turns recipes into clean tabular cooking plans, supports scaling and substitutions, and exports shareable PDFs. |
| **[Free EUR Predictor](https://github.com/RegularJoe-CEO/Free-EUR-Predictor)** | A free, physics-informed early EUR forecasting tool for unconventional wells. |
| **[Recipe Cards](https://github.com/RegularJoe-CEO/recipe-cards)** | A simple public home for useful recipes and the artifacts produced by Recipe Tables. |

## A note on access

Some repositories are open-source projects. Others publish evaluation binaries and evidence while the commercial implementation remains proprietary. Each repository states its own scope, license, hardware, and limitations.

If you want to evaluate LuxiEdge against a real workload, bring the workload and the incumbent. We will define the kill bar before the run.

<div align="center">

**[luxiedge.com](https://luxiedge.com) · [e@ewaller.com](mailto:e@ewaller.com) · [@RegularJoe_Ceo](https://x.com/RegularJoe_Ceo)**

</div>
