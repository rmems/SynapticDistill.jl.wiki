# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Module layout

```text
SynapticDistill.jl/
├── src/
│   ├── SynapticDistill.jl   # module entry, exports
│   ├── types.jl             # SpikeBatch, TraceBatch, TrainingState
│   ├── training.jl          # ModelStep, train_step!, validate_model_step
│   ├── utils.jl
│   └── rules/
│       ├── surrogate.jl     # exported surrogates
│       ├── eprop.jl         # update_eprop! (linear-readout e-prop)
│       ├── ottt.jl          # update_ottt! (per-timestep OTTT)
│       └── predictive_eprop.jl  # empty placeholder (not included)
├── examples/
├── scripts/                 # standalone tools (e.g. spikenaut_train)
├── benchmarks/
└── test/
```

## Train-step data flow

```mermaid
flowchart TD
  B[SpikeBatch] --> M["model_step(model, batch)"]
  M --> O[output]
  O --> F["loss_fn(output) → scalar loss"]
  F --> Z["Zygote.withgradient(model)"]
  Z --> R{rule}
  R -->|:eprop| E["update_eprop!(…) → n_out × n_pre"]
  R -->|:ottt| T["update_ottt!(…) → n_out × n_pre"]
  R -->|:surrogate| S[Zygote gradient NamedTuple]
  E --> A["apply_weight_update!: optimizer(model.weights, G) in place"]
  T --> A
  S --> A
  A --> St["TrainingState(loss, traces, gradients)"]
```

The package does **not** own neuron models, datasets, IPC, or teacher LLM execution — inject those at the boundary.

## Related

- [Training Pipeline](Training-Pipeline)
- [Data Structures](Data-Structures)


---

*Last updated: October 26, 2026*
*Updated by: Wiki Keeper (Grok Bot), from code at `7fd5c69` (main, v0.2.0; [#44](https://github.com/rmems/SynapticDistill.jl/pull/44))*
