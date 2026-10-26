# Training Pipeline

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Module:** `src/training.jl`

## `ModelStep`

Abstract type for typed callables:

```julia
struct MyStep <: ModelStep end
(::MyStep)(model, spikes::SpikeBatch) = ...
```

Plain `Function`s and other callables with methods are also accepted.

## `train_step!`

```julia
train_step!(model, spikes::SpikeBatch, loss_fn;
            forward_fn = nothing,
            rule::Symbol = :eprop,
            optimizer = default_optimizer(),
            kwargs...)

train_step!(model, spikes, loss_fn, model_step; rule=:eprop, kwargs...)
```

| Argument | Contract |
|----------|----------|
| `model` | User SNN / trainable object |
| `spikes` | `SpikeBatch` |
| `loss_fn` | `output -> Number` (must be scalar) |
| `forward_fn` / positional step | `(model, spikes::SpikeBatch) -> output` (**required**) |
| `rule` | `:eprop` (default), `:ottt`, or `:surrogate` |
| `optimizer` | `(W, G) -> …` that **mutates `W` in place** (default SGD, lr `0.001`). The return value is ignored |
| `traces` | Optional `TraceBatch` from the previous step |
| `trace_lambda` | Trace leak, default `0.95`; must be finite and in `[0, 1)` on `:eprop`/`:ottt`; ignored (unchecked) by `:surrogate`, which passes `traces` through unchanged |

**Returns:** `(model, TrainingState)`.

### Behavior today (`7fd5c69`)

1. Validate `forward_fn` is callable (`ArgumentError` if missing / not callable).  
2. `Zygote.withgradient(model)` around `loss_fn(model_step(m, spikes))`; the model step's output is kept for the rule.  
3. Loss must be a number; it is coerced to `Float32`.  
4. Branch on `rule`: `:eprop` calls `update_eprop!`, `:ottt` calls `update_ottt!`, `:surrogate` uses the Zygote gradient. See [Learning Rules](Learning-Rules).  
5. Apply the update: the weight gradient (the rule matrix, or the Zygote `NamedTuple`'s `weights` field) is converted to `Float32`, reshaped to `size(model.weights)`, and passed to `optimizer(model.weights, G)`.  
6. Return `(model, TrainingState(loss, traces, gradients))`.

`state.gradients` is the rule-specific gradient (a matrix for `:eprop`/`:ottt`, a Zygote `NamedTuple` for `:surrogate`), not the weight delta and not the exact object passed to the optimizer. A custom optimizer that returns new parameters instead of mutating `W` has no effect.

`default_optimizer(lr=0.001)` is a small in-place SGD closure (`W .-= lr .* G`), not Optimisers.jl.

Unknown `rule` → `error("Unknown training rule: …")`.

## Related

- [Learning Rules](Learning-Rules)
- [Status and Roadmap](Status-and-Roadmap)


---

*Last updated: October 26, 2026*
*Updated by: Wiki Keeper (Grok Bot), from code at `7fd5c69` (main, v0.2.0; [#44](https://github.com/rmems/SynapticDistill.jl/pull/44))*
