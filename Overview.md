# Overview

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Wiki map for **rmems/SynapticDistill.jl** (transferred from Limen-Neural), grounded in package `main` @ `e986a66` (v0.2.0).

**Devin DeepWiki** (historical Limen-Neural snapshot, same commit — not the live GitHub wiki):  
https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/SynapticDistill.jl?branch=main  

DeepWiki: 28 pages, generated 2026-07-26, locale `en`.

## One-line mission

Online SNN training glue in Julia: inject model step + loss, run `train_step!`, use surrogates and local learning rules (e-prop, OTTT) — for pure SNNs or hybrid distillation.

## Status snapshot (important)

At tip `7fd5c69` ([#44](https://github.com/rmems/SynapticDistill.jl/pull/44)):

- **`train_step!`** differentiates through the injected model step via **Zygote**, computes the chosen rule's gradient, and applies it to `model.weights` in place.  
- **`:eprop`** (linear-readout e-prop), **`:ottt`** (per-timestep trace training) and **`:surrogate`** (Zygote) are implemented; see [Learning Rules](Learning-Rules).  
- **`predictive_eprop.jl`** is an empty placeholder (not included or exported).  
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
| [Status and Roadmap](Status-and-Roadmap) | What works today |
| [Glossary](Glossary) | Terms |


---

*Last updated: October 26, 2026*
*Updated by: Wiki Keeper (Grok Bot), from code at `7fd5c69` (main, v0.2.0; [#44](https://github.com/rmems/SynapticDistill.jl/pull/44))*
