# Data Structures

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Module:** `src/types.jl`

## `SpikeBatch`

```julia
struct SpikeBatch
    spikes::Any                                    # trains / matrices / nested vectors
    times::Union{Nothing, Vector{Float32}}
    targets::Any                                   # optional supervised / teacher targets
end
```

Flexible typing (`Any`) so callers can use dense `Float32` arrays, sparse formats, or custom containers. Timestamps optional when time is implicit in the array axis.

## `TraceBatch`

```julia
struct TraceBatch
    traces::Any
end
```

Container for eligibility traces used by local learning rules.

## `TrainingState`

```julia
mutable struct TrainingState
    loss::Float32
    metrics::Dict{Symbol, Any}
    traces::Union{Nothing, TraceBatch}
    gradients::Any
end
```

Constructed by `train_step!` after a step with `loss`, `traces` (the rule's `TraceBatch`) and `gradients`. `gradients` is the rule-specific gradient: an `n_out × n_pre` matrix for `:eprop` / `:ottt`, or the Zygote `NamedTuple` for `:surrogate`. It is not the weight delta; `train_step!` has already applied the update to `model.weights`.

## Related

- [Training Pipeline](Training-Pipeline)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `e986a66` (main, v0.2.0)*
*Devin DeepWiki: commit `e986a66` · [SynapticDistill.jl](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/SynapticDistill.jl?branch=main)*

