---
title: "Max-H: A Heuristic for Constrained Assortment Optimization"
collection: research
permalink: /research/max-h-assortment-optimization/
excerpt: 'Assortment optimization under the Nested Logit Model becomes intractable once cardinality constraints are imposed at both the nest and overall level. I designed and implemented the Max-H heuristic, benchmarked it against closed-form optima and brute force over 1,000+ synthetic instances, and achieved a <5% optimality gap in regimes where no optimal solution is known.'
date: 2023-10-01
daterange: 'October 2023 – May 2024'
role: 'Research Assistant'
institution: 'CUHK-Shenzhen'
advisor: 'Prof. Guillermo Gallego'
methods: 'Nested Logit Model, LP/MIP formulations (PuLP, Gurobi), Gumbel utility sampling, heuristic design and benchmarking'
codeurl: 'https://github.com/WilliamDHN289/Max-H-Heuristic-Simulation'
---

The problem
======

Choosing what to display is a revenue decision. Under the Nested Logit Model, the unconstrained assortment problem admits clean structure — but real retailers face shelf limits, so the problem picks up cardinality constraints at the nest level *and* overall, and the clean structure disappears.

What I did
======

* **Designed and implemented the Max-H heuristic** for assortment optimization under variants of the Nested Logit Model, with LP/MIP formulations in **PuLP** and **Gurobi** and utility sampling via **Gumbel random variables**.
* **Benchmarked rigorously**: compared Max-H against closed-form optima where they exist and brute-force baselines elsewhere, under both nest-level and overall cardinality constraints, across **1,000+ synthetic instances**.
* **Achieved a <5% optimality gap** in the constrained regimes where no optimal solution is known.

Why it matters
======

The value of a heuristic is only as good as the evidence for it. Anchoring Max-H against exact optima where they are computable is what makes the sub-5% gap credible in the regimes where they are not.
