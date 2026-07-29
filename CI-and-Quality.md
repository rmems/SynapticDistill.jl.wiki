# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Workflow: `.github/workflows/ci.yml`

| Axis | Value |
|------|--------|
| Julia | **1.12** (matrix) |
| OS | `ubuntu-latest` |
| Steps | checkout → setup-julia → cache → instantiate → `julia-runtest` |

Triggers: push/PR to `main`. Concurrency cancels in-progress runs on the same ref.

Local:

```bash
julia --project=. -e 'using Pkg; Pkg.instantiate(); Pkg.test()'
```


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `e986a66` (main, v0.2.0)*
*Devin DeepWiki: commit `e986a66` · [SynapticDistill.jl](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/SynapticDistill.jl?branch=main)*

