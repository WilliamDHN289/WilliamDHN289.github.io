---
title: "Learning-Aware Bandit Models for Strategic Worker Dispatch"
collection: research
permalink: /research/learning-aware-bandit-dispatch/
excerpt: 'Dispatch on a gig platform is not just allocation — every assignment also trains the worker who takes it. I model exposure as a finite-horizon combinatorial semi-bandit under worker agency, prove a linear-regret impossibility result against the full-information optimum, and design optimistic policies (OUCB / SafeOUCB) with sublinear regret against an implementable planning oracle.'
date: 2025-09-02
daterange: 'September 2025 – Present'
role: 'Research Assistant'
institution: 'Haas School of Business, UC Berkeley'
advisor: 'Prof. Wichinpong Park Sinchaisri'
methods: 'Combinatorial semi-bandits, regret analysis, self-normalized confidence bounds, regularized least squares, large-scale simulation'
paperurl: 'https://doi.org/10.2139/ssrn.7151739'
---

**Working paper:** *Dispatching to Develop: Worker Agency and Workforce Development in Gig Platforms* (with Park Sinchaisri) — [SSRN](https://doi.org/10.2139/ssrn.7151739). Major revision at *Manufacturing & Service Operations Management* (MSOM); accepted at the 2026 INFORMS Revenue Management & Pricing (RMP) Section Conference. See the [working paper page](/workingpapers/dispatching-to-develop/).

The problem
======

A gig platform chooses, in every period, which workers to expose to which jobs. Standard dispatch models treat this as matching supply to demand. But two things break that framing. First, the platform *proposes* and the worker *disposes* — exposure is an offer, and acceptance is endogenous. Second, an assignment is also a training episode: a worker who completes a hard job gets better at hard jobs. Dispatch is therefore simultaneously a service decision and an investment decision, made under uncertainty about how much room each worker has left to grow.

What I did
======

* **Formalized the model.** Cast platform dispatch as a *finite-horizon combinatorial semi-bandit under worker agency*: the platform selects an exposure batch, workers accept endogenously, and completed assignments both fulfill service and move workers along a learning curve.
* **Established what is impossible.** Proved a **linear-regret impossibility result** against the full-information dynamic optimum — no learning policy can close that gap — which forces the question of what benchmark is actually attainable.
* **Built an attainable benchmark and policies.** Designed the **Finite-Horizon Planning Oracle (FHPO)** and two exposure policies against it: the optimistic **OUCB** and the reliability-constrained **SafeOUCB**, establishing **sublinear FHPO-score regret** for both.
* **Made estimation noise-robust.** Engineered estimation of each worker's *development headroom* using self-normalized confidence bounds and regularized least squares, and derived the **Pareto frontier** trading eligible-pool size against reward gain.
* **Validated at scale.** Built the end-to-end simulation and evaluation pipeline, calibrated on **1M+ completed orders and 5,000+ shoppers** from a U.S. retail-delivery platform, and benchmarked policies over **24 worker pools × 10 seeds** — cutting the market-failure rate from **9.4% to 8.3%** while lifting reward under selective, headroom-targeted exposure.

Why it matters
======

The result is a concrete answer to a question platforms face daily: how much service should you risk today to build the workforce you will need next quarter? The Pareto frontier turns that trade-off into a dial an operator can actually set, and SafeOUCB shows the development gains do not require accepting worse reliability.
