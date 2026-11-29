# SynapticDistill.jl

![A broad mesh of neural connections narrows into a compact student mesh and a row of quantized memory cells](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/SynapticDistill.jl?branch=main)

**Modular online training for spiking neural networks in Julia — E-prop, OTTT, and more.**

**Version:** 0.2.0 | **Julia:** 1.8+ (CI: 1.12) | **License:** MIT OR Apache-2.0

Framework-agnostic training utilities for pure SNNs or hybrid teacher–student setups. Callers inject a **model step** and **loss**; the package orchestrates a single `train_step!` and provides surrogate helpers plus e-prop, OTTT and surrogate update rules that write `model.weights` in place.

## Core philosophy

| Principle | Meaning |
|-----------|---------|
| Bring any model step | No global `forward` — inject `(model, spikes::SpikeBatch) -> output` |
| Bring any loss | Pure SNN MSE or distillation CE from a frozen teacher outside the package |
| Apply any rule | `:eprop`, `:ottt`, `:surrogate`; extend with new rules |
| Update only the SNN | Hybrid teachers stay frozen in caller code |

## Public API

| Symbol | Role |
|--------|------|
| `SpikeBatch` | Spike trains + optional times/targets |
| `TraceBatch` | Eligibility-trace container |
| `TrainingState` | loss, metrics, traces, gradients |
| `ModelStep` | Abstract type for typed callables |
| `train_step!` | One online step (Zygote through model step + loss) |
| `surrogate_heaviside` / `surrogate_sigmoid` / `surrogate_exponential` | Surrogate ∂spike/∂v |

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Wiki map + DeepWiki outline |
| [Getting Started](Getting-Started) | Install and examples |
| [Architecture](Architecture) | Modules and pipeline |
| [Data Structures](Data-Structures) | SpikeBatch / TrainingState |
| [Training Pipeline](Training-Pipeline) | `train_step!` contract |
| [Learning Rules](Learning-Rules) | e-prop / OTTT / surrogate rules |
| [Surrogate Gradients](Surrogate-Gradients) | Surrogate helpers |
| [Hybrid Distillation](Hybrid-Distillation) | Teacher–student pattern |
| [Examples and Scripts](Examples-and-Scripts) | examples/ + scripts/ |
| [Benchmarks](Benchmarks) | eprop tick harness |
| [Testing](Testing) | Unit suite |
| [CI and Quality](CI-and-Quality) | GHA |
| [Ecosystem](Ecosystem) | Sibling packages |
| [Glossary](Glossary) | Terms |
| [Status and Roadmap](Status-and-Roadmap) | What is / is not implemented |

## Quick start

```julia
using SynapticDistill, Statistics

mutable struct MySNN
    weights::Matrix{Float32}
end

model = MySNN(rand(Float32, 10, 10))
batch = SpikeBatch(Float32.(rand(0:1, 10, 100)), nothing, nothing)

model_step(model, spikes::SpikeBatch) = (logits = model.weights * vec(mean(spikes.spikes; dims=2)),)
mse_loss(output) = sum(output.logits .^ 2)

model, state = train_step!(model, batch, mse_loss; forward_fn=model_step, rule=:eprop)
```

See [`examples/pure_snn_training.jl`](https://github.com/rmems/SynapticDistill.jl/blob/main/examples/pure_snn_training.jl).

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: July 29, 2026*
*Package tip reference: `e986a66` (main, v0.2.0)*
*Devin DeepWiki: commit `e986a66` · [SynapticDistill.jl](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/SynapticDistill.jl?branch=main)*

## Latest documentation refresh

- [Library Q8.8 export](Examples-and-Scripts#library-q88-export)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/SynapticDistill.jl?branch=main)
- [Repository revision reviewed](https://github.com/rmems/SynapticDistill.jl/tree/a68c533f8166463e7d2b58cc42d33c9df54995c0)

*Wiki updates by Codex (OpenAI).*
