---
title: "Managing Multihoming Workers in the Gig Economy (Adversarial Estimation)"
collection: research
permalink: /research/multihoming-adversarial-estimation/
excerpt: 'Gig drivers work for several platforms at once, and the primitives that govern that choice are never observed directly. I recover them by adversarial estimation — training a critic to tell real platform decisions from simulated ones, then updating the structural parameters by descending the critic''s gradient — with a WGAN-GP critic and bootstrap inference for stability and confidence intervals.'
date: 2025-08-01
daterange: 'August 2025 – December 2025'
role: 'Research Assistant'
institution: 'Haas School of Business, UC Berkeley'
advisor: 'Prof. Wichinpong Park Sinchaisri'
methods: 'Adversarial / simulated-moment estimation, WGAN-GP, bootstrap inference, gradient clipping, KL-divergence evaluation'
codeurl: 'https://github.com/WilliamDHN289/Multihoming_GAN'
---

The problem
======

When a driver quits one platform for another, the decision reflects structural parameters — outside options, switching costs, effort preferences — that no dataset records. Classical structural estimation struggles here because the likelihood of a rich, simulation-defined decision process is intractable.

What I did
======

* **Recovered the structural primitives governing driver multihoming via adversarial estimation**: a critic is trained to distinguish real platform decision data from simulated outcomes, and the model's primitives are updated by descending the critic's gradient — a likelihood-free alternative that only requires the ability to simulate.
* **Fixed the critic's optimization pathology.** Replaced the unstable BCE-discriminator objective with a **WGAN-GP critic**, reducing gradient pathologies in the deep critic and improving GAN performance by **5.31% in KL-divergence**.
* **Stabilized training** through bootstrap driver resampling, mini-batching, and gradient clipping — a further **10.7% improvement in KL-divergence**.
* **Quantified uncertainty and validated recovery.** Implemented a bootstrap variant of the adversarial loop to produce **parameter confidence intervals**, plus a backtracking routine that re-simulates quit decisions to check that the recovered parameters reproduce observed behavior.

Why it matters
======

Adversarial estimation is attractive precisely because it is likelihood-free, but it inherits GAN training instability — which is fatal when the output is an economic parameter rather than an image. The WGAN-GP substitution and bootstrap loop are what turn the method into something whose estimates come with error bars.
