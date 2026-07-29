# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```bash
julia --project=. -e 'using Pkg; Pkg.test()'
```

## Themes (`test/runtests.jl`)

- Package load / exported symbols present  
- Surrogate gradients non-negative / known values at threshold  
- `train_step!` with function and `ModelStep` subtype callables  
- Validation errors when `forward_fn` missing  

## Related

- [Surrogate Gradients](Surrogate-Gradients)
- [CI and Quality](CI-and-Quality)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `e986a66` (main, v0.2.0)*
*Devin DeepWiki: commit `e986a66` · [SynapticDistill.jl](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/SynapticDistill.jl?branch=main)*

