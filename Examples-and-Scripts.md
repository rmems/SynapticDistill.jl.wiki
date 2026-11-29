# Examples and Scripts

![Wiki hero](assets/hero-16x9.jpg)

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

Script-level export is **not** the library public API — prefer [silicon-bridge](https://github.com/rmems/silicon-bridge) for production FPGA packaging.

## Related

- [Benchmarks](Benchmarks)
- [Hybrid Distillation](Hybrid-Distillation)

---

*Last updated: July 29, 2026*
*Package tip reference: `e986a66` (main, v0.2.0)*
*Devin DeepWiki: commit `e986a66` · [SynapticDistill.jl](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/SynapticDistill.jl?branch=main)*

## Library Q8.8 export

`export_q88_mem` writes threshold, neuron-major hidden weight, and decay images in signed Q8.8. Supplying output weights also writes the optional class-major readout image. The codec truncates toward zero and saturates at the signed 16-bit bounds. It emits four uppercase hexadecimal digits per word, with one word per line. The library export does not emit `parameters.json`. Fixtures compare output bytes with silicon-bridge.

[README.md](https://github.com/rmems/SynapticDistill.jl/blob/a68c533f8166463e7d2b58cc42d33c9df54995c0/README.md) | [Project.toml](https://github.com/rmems/SynapticDistill.jl/blob/a68c533f8166463e7d2b58cc42d33c9df54995c0/Project.toml)
