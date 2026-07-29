# Status and Roadmap

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Honest map of **main @ `e986a66`** vs aspirational docs.

| Area | Status |
|------|--------|
| Injected `ModelStep` / `forward_fn` | **Working** (PR #23) |
| Zygote loss/grad through model step | **Working** |
| `SpikeBatch` / `TrainingState` | **Working** |
| Surrogate helpers | **Working** + tests |
| Full e-prop eligibility machinery | **Stub** |
| Full OTTT | **Stub** |
| Predictive e-prop | **Placeholder file only** |
| Real Optimisers.jl integration | **Placeholder** `default_optimizer` |
| Library FPGA export API | **Not public** — script helpers only |
| Julia CI | **Present** (1.12) |

DeepWiki pages may describe intended architecture more fully than the current code; prefer this wiki + source for “what works today.”

## Related

- [Learning Rules](Learning-Rules)
- [Training Pipeline](Training-Pipeline)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `e986a66` (main, v0.2.0)*
*Devin DeepWiki: commit `e986a66` · [SynapticDistill.jl](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/SynapticDistill.jl?branch=main)*

