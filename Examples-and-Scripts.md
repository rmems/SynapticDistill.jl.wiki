# Examples and Scripts

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Examples (package demos)

| File | Focus |
|------|--------|
| `examples/pure_snn_training.jl` | Injected step + MSE-style loss |
| `examples/hybrid_moe_training.jl` | Teacher targets in loss (hybrid pattern) |

```bash
julia --project=. examples/pure_snn_training.jl
```

## Scripts (standalone tools)

| File | Role |
|------|------|
| `scripts/spikenaut_train.jl` | Standalone LIF / online loop sketch + **Q8.8 `.mem` export helpers** for FPGA |

Script-level export is **not** the library public API — prefer [silicon-bridge](https://github.com/Limen-Neural/silicon-bridge) for production FPGA packaging.

## Related

- [Benchmarks](Benchmarks)
- [Hybrid Distillation](Hybrid-Distillation)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `e986a66` (main, v0.2.0)*
*Devin DeepWiki: commit `e986a66` · [SynapticDistill.jl](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/SynapticDistill.jl?branch=main)*

