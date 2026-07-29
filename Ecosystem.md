# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Package | Relation |
|---------|----------|
| **SynapticDistill.jl** (this) | Online training glue / rules / surrogates |
| **neuromod** / SNN runtimes | Neuron models — bring via `model_step` |
| **synaptic-mesh** | Topology & delays (Rust) — different layer |
| **SpikeStream.jl** | Spike feature extraction |
| **TemporalFocus / NeuroPulse.jl** | Relevance routing |
| **silicon-bridge** | FPGA Q8.8 / UART packaging |
| **plasticity-lab** | Training experiments (consumer) |
| **hybrid-fusion** | ANN↔SNN orchestration patterns |

IPC, teachers, and hardware should stay in application crates; connect through injected callbacks.

## Related

- [Hybrid Distillation](Hybrid-Distillation)
- [Architecture](Architecture)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `e986a66` (main, v0.2.0)*
*Devin DeepWiki: commit `e986a66` · [SynapticDistill.jl](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/SynapticDistill.jl?branch=main)*

