# Overview

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Wiki map for **rmems/SynapticDistill.jl** (transferred from Limen-Neural), grounded in package `main` @ `e986a66` (v0.2.0).

**Devin DeepWiki** (historical Limen-Neural snapshot, same commit — not the live GitHub wiki):  
https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/SynapticDistill.jl?branch=main  

DeepWiki: 28 pages, generated 2026-07-26, locale `en`.

## One-line mission

Online SNN training glue in Julia: inject model step + loss, run `train_step!`, use surrogates and (evolving) local learning rules — for pure SNNs or hybrid distillation.

## Status snapshot (important)

At tip `e986a66`:

- **`train_step!`** differentiates through the injected model step via **Zygote** and records loss/gradients in `TrainingState`.  
- **`:eprop` / `:ottt` rule bodies are placeholders** (log + dummy paths; not production-complete).  
- **`predictive_eprop.jl`** is an empty placeholder (not exported).  
- **FPGA / Q8.8 export** lives in **`scripts/spikenaut_train.jl`**, not the package public API.

See [Status and Roadmap](Status-and-Roadmap).

## DeepWiki → GitHub page map

| DeepWiki theme | GitHub wiki |
|----------------|-------------|
| Overview / getting started / architecture | Home, Overview, Getting Started, Architecture |
| Data structures | Data Structures |
| Training pipeline / train_step! | Training Pipeline |
| Learning rules / surrogates | Learning Rules, Surrogate Gradients |
| Hybrid MoE / examples / scripts | Hybrid Distillation, Examples and Scripts |
| Benchmarks / tests / license | Benchmarks, Testing, CI |
| Glossary | Glossary |

## Page map

| Page | Purpose |
|------|---------|
| [Home](Home) | Intro |
| [Getting Started](Getting-Started) | Install |
| [Architecture](Architecture) | Layout |
| [Data Structures](Data-Structures) | Types |
| [Training Pipeline](Training-Pipeline) | train_step! |
| [Learning Rules](Learning-Rules) | Rules |
| [Surrogate Gradients](Surrogate-Gradients) | Surrogates |
| [Hybrid Distillation](Hybrid-Distillation) | Teacher–student |
| [Examples and Scripts](Examples-and-Scripts) | Repo tools |
| [Benchmarks](Benchmarks) | Perf harness |
| [Testing](Testing) / [CI and Quality](CI-and-Quality) | Quality |
| [Ecosystem](Ecosystem) | Siblings |
| [Status and Roadmap](Status-and-Roadmap) | Honesty about stubs |
| [Glossary](Glossary) | Terms |


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `e986a66` (main, v0.2.0)*
*Devin DeepWiki: commit `e986a66` · [SynapticDistill.jl](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/SynapticDistill.jl?branch=main)*

