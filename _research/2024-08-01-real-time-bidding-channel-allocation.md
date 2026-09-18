---
title: "Real-Time Bidding & Channel Allocation for Advertising"
collection: research
permalink: /research/real-time-bidding-channel-allocation/
excerpt: 'When several retrieval channels jointly produce an ad candidate set, which channel deserves credit for the revenue? I modeled multi-channel ad-retrieval merging as a cooperative game and built a Shapley-value online algorithm for marginal contribution, improving total revenue by 7.5%, alongside a second-price multi-slot auction simulator for budget- and CPA-constrained bidding.'
date: 2024-08-01
daterange: 'August 2024 – May 2025'
role: 'Research Assistant'
institution: 'CUHK-Shenzhen, in collaboration with Tencent Inc.'
advisor: 'Prof. Xiaoying Tang'
methods: 'Cooperative game theory, Shapley value, online algorithms, second-price multi-slot auctions, recommender retrieval'
codeurl: 'https://github.com/WilliamDHN289/Resource-Allocation-for-Advertisement-Retrieving-Channel'
---

The problem
======

An ad-serving system retrieves candidates through many parallel channels and merges them into a single slate. Because the channels overlap, per-channel attribution based on last-touch or fixed weights is arbitrary — and the merge weights that follow from bad attribution leave revenue on the table.

What I did
======

* **Modeled multi-channel ad-retrieval merging as a cooperative game** and built a **Shapley-value online algorithm** quantifying each channel's marginal contribution, improving total revenue by **~7.5%** across distributed benchmarks.
* **Implemented and compared six candidate-retrieval channels** over sparse user–item interaction matrices in order to score channel contributions on a common footing.
* **Built a second-price multi-slot auction simulation** with budget-constrained and CPA-constrained bidding strategies to evaluate allocation policies, achieving up to **8.2% revenue gains** in the production-quality bidding system.

Why it matters
======

The Shapley formulation gives the merge step a principled, axiomatic basis instead of hand-tuned weights, and the auction simulator makes it possible to test a bidding policy against budget and CPA constraints before it ever touches live traffic.
