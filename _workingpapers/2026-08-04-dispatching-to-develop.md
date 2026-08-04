---
title: "Dispatching to Develop: Worker Agency and Workforce Development in Gig Platforms"
collection: workingpapers
permalink: /workingpapers/dispatching-to-develop/
excerpt: 'How should a gig platform allocate exposure when the workers it dispatches can decline jobs and also *learn* from the jobs they take? We cast dispatch as a finite-horizon combinatorial semi-bandit under worker agency, prove that no policy can track the full-information dynamic optimum with sublinear regret, and design optimistic exposure policies (OUCB / SafeOUCB) that attain sublinear regret against an implementable planning oracle.'
date: 2026-08-04
authors: 'Haonan Deng and Wichinpong Park Sinchaisri (UC Berkeley, Haas School of Business)'
venue: 'SSRN Working Paper'
pages: 71
status: 'Major revision at <i>Manufacturing &amp; Service Operations Management</i> (MSOM); accepted at the 2026 INFORMS Revenue Management &amp; Pricing (RMP) Section Conference'
paperurl: 'https://doi.org/10.2139/ssrn.7151739'
doi: '10.2139/ssrn.7151739'
citation: 'Deng, Haonan and Sinchaisri, Wichinpong Park. (2026). &quot;Dispatching to Develop: Worker Agency and Workforce Development in Gig Platforms.&quot; <i>SSRN Working Paper</i>. https://doi.org/10.2139/ssrn.7151739'
---

**Haonan Deng** and **Wichinpong Park Sinchaisri**
<br />University of California, Berkeley &middot; Haas School of Business, Operations and Information Technology Management Group

*71 pages &middot; posted 4 August 2026 &middot; [SSRN / DOI: 10.2139/ssrn.7151739](https://doi.org/10.2139/ssrn.7151739)*

**Status.** Major revision at *Manufacturing & Service Operations Management* (MSOM). Accepted at the 2026 INFORMS Revenue Management & Pricing (RMP) Section Conference.

Overview
======

Gig platforms decide, batch after batch, which workers to expose to which jobs. Those decisions do two things at once: they fulfill service today, and they move workers along a learning curve that determines what the workforce can do tomorrow. The complication is agency — the platform proposes, but the worker disposes. Exposure is an offer, not an assignment, and workers accept endogenously.

This paper formalizes that setting as a **finite-horizon combinatorial semi-bandit under worker agency**. In each period the platform selects an exposure batch; workers accept or decline; completed assignments both generate reward and develop the workers who take them.

Our first result is negative. Against the full-information dynamic optimum, **no policy can achieve sublinear regret**: an agent who does not know the workers' development curves must sometimes pay a per-period price that never vanishes. This impossibility result motivates a benchmark that a learning agent can actually chase. We construct the **Finite-Horizon Planning Oracle (FHPO)** and design two exposure policies against it:

* **OUCB** — an optimistic policy that assigns exposure using upper confidence bounds on worker development headroom, and
* **SafeOUCB** — a reliability-constrained variant that protects service quality while it develops the pool.

Both attain **sublinear FHPO-score regret**. To make headroom estimation robust to the noise in real completion data, we combine self-normalized confidence bounds with regularized least squares, and we characterize the **Pareto frontier** trading the size of the eligible worker pool against realized reward gain.

Empirical evaluation
======

We build an end-to-end simulation and evaluation pipeline calibrated on **1M+ completed orders and 5,000+ shoppers** from a U.S. retail-delivery platform, and benchmark the policies across **24 worker pools × 10 random seeds**. Selective, headroom-targeted exposure lifts reward and cuts the **market-failure rate from 9.4% to 8.3%** relative to the baseline dispatch policy — the platform develops its workforce without giving up service today.

Takeaway
======

Treating dispatch as pure allocation leaves value on the table. When exposure is understood as an *investment* in worker capability — and when the platform respects that workers choose whether to accept — a modest amount of optimism, targeted at the workers with the most room to grow, pays for itself within the horizon.

*This page is a summary. Please see the [SSRN posting](https://doi.org/10.2139/ssrn.7151739) for the full abstract and paper.*
