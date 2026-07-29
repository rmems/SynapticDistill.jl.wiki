# Learning Rules

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Exported symbols

Public training entry: `train_step!(…; rule=:eprop | :ottt)`.

Internal helpers (included, not all re-exported):

| File | Function | Status |
|------|----------|--------|
| `rules/eprop.jl` | `update_eprop!` | Placeholder (dummy gradients / prints) |
| `rules/ottt.jl` | `update_ottt!` | Placeholder |
| `rules/predictive_eprop.jl` | — | Empty placeholder; **not** exported |
| `rules/surrogate.jl` | surrogates | **Implemented** — see [Surrogate Gradients](Surrogate-Gradients) |

## Intended e-prop shape (docs / stub comments)

- Maintain per-synapse eligibility traces with decay `trace_lambda` (default `0.95f0` in stub kwargs).  
- Learning signal from loss / error.  
- Gradient ∝ learning_signal × eligibility.  

## Intended OTTT shape

- Presynaptic / postsynaptic traces.  
- Updates correlated with a global learning signal (loss).  

## Related

- [Training Pipeline](Training-Pipeline)
- [Status and Roadmap](Status-and-Roadmap)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `e986a66` (main, v0.2.0)*
*Devin DeepWiki: commit `e986a66` · [SynapticDistill.jl](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/SynapticDistill.jl?branch=main)*

