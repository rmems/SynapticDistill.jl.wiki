# Status and Roadmap

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Honest map of **main @ `7fd5c69`** vs aspirational docs.

| Area | Status |
|------|--------|
| Injected `ModelStep` / `forward_fn` | **Working** (PR #23) |
| Zygote loss/grad through model step | **Working** |
| `SpikeBatch` / `TrainingState` | **Working** |
| Surrogate helpers | **Working** + tests |
| `:eprop` (linear-readout e-prop, applied to `model.weights`) | **Working** + tests |
| `:ottt` (per-timestep when `logits` is `n_out × T`) | **Working** + tests |
| `:surrogate` (Zygote through the model step) | **Working** |
| Full recurrent e-prop (per-synapse eligibility vectors) | **Not implemented** |
| Predictive e-prop | **Placeholder file only** |
| Real Optimisers.jl integration | **Not present**; `default_optimizer` is in-place SGD |
| Library FPGA export API | **Not public**: `scripts/spikenaut_train.jl` is standalone and does not `using SynapticDistill` |
| Julia CI | **Present** (1.12) |

DeepWiki pages may describe intended architecture more fully than the current code; prefer this wiki + source for “what works today.”

## Related

- [Learning Rules](Learning-Rules)
- [Training Pipeline](Training-Pipeline)


---

*Last updated: October 26, 2026*
*Updated by: Wiki Keeper (Grok Bot), from code at `7fd5c69` (main, v0.2.0; [#44](https://github.com/rmems/SynapticDistill.jl/pull/44))*
