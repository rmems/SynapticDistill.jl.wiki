# Learning Rules

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Rules in `train_step!`

`train_step!(…; rule=:eprop | :ottt | :surrogate)` computes the rule's gradient and then **applies** it to `model.weights` in place (`src/training.jl`, `src/utils.jl`). The model must have a `.weights` matrix for `:eprop` and `:ottt`.

| File | Function | Status (main @ `7fd5c69`) |
|------|----------|--------|
| `rules/eprop.jl` | `update_eprop!` | **Implemented**, exported. Linear-readout e-prop |
| `rules/ottt.jl` | `update_ottt!` | **Implemented**, exported. Per-timestep OTTT |
| `training.jl` | `rule=:surrogate` branch | **Implemented**. Zygote gradient through the injected model step |
| `rules/predictive_eprop.jl` | — | Empty placeholder; **not** included or exported |
| `rules/surrogate.jl` | surrogate helpers | **Implemented** — see [Surrogate Gradients](Surrogate-Gradients) |

`update_eprop!` and `update_ottt!` return `(gradients, traces)` and do not run the optimizer. Only `train_step!` writes `model.weights`.

## Presynaptic trace (shared)

Both rules filter the spike train (`n_pre × T`, rows matching `size(model.weights, 2)`) with a leaky trace:

`y[t] = λ · y[t-1] + pre[t]`

- `trace_lambda` (λ) defaults to `0.95`. On `:eprop` and `:ottt` it must be finite and in `[0, 1)`; anything else throws `ArgumentError` from `_presynaptic_traces` (λ = 1 would zero every gradient and λ > 1 would flip the update direction). `:surrogate` never reads `trace_lambda`, so it is not checked there, and the `traces` passed in are returned unchanged in `state.traces`.
- The averaged and per-timestep traces are scaled by `(1 − λ)` to stay on a firing-rate scale. The carried trace stays unscaled.
- Carry `state.traces` into the next call as `traces=` so the filter continues across steps (the rule reads `traces.traces.pre`).
- A spike batch that is a `T × n_pre` matrix is transposed automatically; a square `n_pre × n_pre` batch (with `n_pre > 1`) is rejected because the orientation is ambiguous.

## Learning signal

The learning signal is `∂L/∂logits`, taken with Zygote through `loss_fn` when the model step's output has a `.logits` field. If the output has no `.logits`, a uniform signal of ones is used. If `.logits` exists but can't be differentiated or has the wrong length, the step throws instead of silently applying an unrelated update.

## `:eprop`

Eligibility propagation for a **linear readout**: the weight gradient is `∂L/∂logits` outer-producted with the time-averaged trace (an `n_out × n_pre` matrix). This is not full recurrent e-prop: there is no per-synapse eligibility vector and no surrogate factor inside the rule (a surrogate, if any, lives in the caller's model step).

## `:ottt`

Online Spatio-Temporal Trace Training on the same trace: `ΔW = (1/T) Σₜ L[t] ⊗ y[t]`. When the model step emits `output.logits` as an `n_out × T` matrix, each timestep's `∂L/∂logits` is paired with that timestep's trace. A vector `logits` has no per-timestep signal, so the result equals `:eprop`; `state.traces` records `time_resolved = false` in that case.

## `:surrogate`

Uses the Zygote gradient of the loss with respect to the model (computed by `train_step!` for every rule). `state.gradients` is that Zygote `NamedTuple`; its `weights` field is what the optimizer gets.

## Traces returned

`state.traces` is a `TraceBatch` whose `traces` field is a `NamedTuple` with `pre` (carried trace), `eligibility` (the gradient), `rule`, and for `:ottt` also `time_resolved`. For `:surrogate`, the incoming `traces` are passed through unchanged.

```mermaid
flowchart LR
  S["SpikeBatch (n_pre × T)"] --> Y["leaky trace y[t] = λ·y[t-1] + pre[t]"]
  O["model_step output.logits"] --> L["∂L/∂logits via Zygote"]
  Y -->|"time mean × (1-λ)"| E[":eprop  L ⊗ ȳ"]
  Y -->|"per t × (1-λ)"| T[":ottt  (1/T) Σ L[t] ⊗ y[t]"]
  L --> E
  L --> T
  E --> G["n_out × n_pre gradient"]
  T --> G
```

## Related

- [Training Pipeline](Training-Pipeline)
- [Status and Roadmap](Status-and-Roadmap)


---

*Last updated: October 26, 2026*
*Updated by: Wiki Keeper (Grok Bot), from code at `7fd5c69` (main, v0.2.0; [#44](https://github.com/rmems/SynapticDistill.jl/pull/44))*
