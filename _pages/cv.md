---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Download: [**Academic CV (PDF)**](/files/Haonan_Deng_CV.pdf) &nbsp;·&nbsp; [**Engineering resume (PDF)**](/files/Haonan_Deng_Resume.pdf)

Berkeley, CA · [121090096_dhn@berkeley.edu](mailto:121090096_dhn@berkeley.edu) · [LinkedIn](https://www.linkedin.com/in/williamdhn) · [GitHub](https://github.com/WilliamDHN289)

Education
======
* **University of California, Berkeley** — *MS, Industrial Engineering & Operations Research*, Aug 2025 – May 2026
  * Focus: Optimization, Machine Learning, Stochastic Modeling
* **The Chinese University of Hong Kong, Shenzhen (CUHKSZ)** — *BSc, Data Science and Big Data Technology*, Sep 2021 – May 2025
  * Visiting Student, University of California, Berkeley

Working Papers
======
* **Dispatching to Develop: Worker Agency and Workforce Development in Gig Platforms**, with Wichinpong Park Sinchaisri. [SSRN](https://doi.org/10.2139/ssrn.7151739), 2026.
  * Major revision at *Manufacturing & Service Operations Management* (MSOM)
  * Accepted at the 2026 INFORMS Revenue Management & Pricing (RMP) Section Conference

Research Experience
======

**Learning-Aware Bandit Models for Strategic Worker Dispatch** — *Research Assistant, Haas School of Business (advised by Prof. Park Sinchaisri)*, Sep 2025 – Present
* Formulated gig-platform dispatch as a finite-horizon combinatorial semi-bandit under worker agency, where the platform selects an exposure batch, workers accept endogenously, and assignments both fulfill service and move workers along a learning curve.
* Proved a linear-regret impossibility result against the full-information dynamic optimum, then designed a Finite-Horizon Planning Oracle (FHPO) benchmark and the optimistic OUCB / reliability-constrained SafeOUCB exposure policies, establishing sublinear FHPO-score regret.
* Built the end-to-end simulation and evaluation pipeline calibrated on 1M+ completed orders and 5,000+ shoppers from a U.S. retail-delivery platform; benchmarked policies over 24 worker pools × 10 seeds, cutting the market-failure rate from 9.4% to 8.3% and lifting reward under selective, headroom-targeted exposure.
* Engineered noise-robust estimation of worker development headroom via self-normalized confidence bounds and regularized least squares, and derived the Pareto frontier trading eligible-pool size against reward gain.

**AI Agent for Aviation Safety Analysis (NLP + LLMs)** — *Research Assistant, UC Berkeley (advised by Prof. Gabriel Gomes and Woolpert Inc.)*, Sep 2025 – May 2026
* Architected a five-stage NLP pipeline ingesting 3,500+ unstructured NTSB accident-report PDFs: PyPDF2 text extraction, section parsing, field imputation, feature encoding, and mechanism-cluster matching.
* Trained per-field TF-IDF + SGD classifiers to recover 12+ missing structured attributes, and combined UMAP dimensionality reduction with HDBSCAN clustering and geo-KMeans to build historical accident-mechanism clusters, improving data specificity from 30% to 95%.
* Implemented semantic cluster assignment with MiniLM sentence embeddings and cosine similarity, using outcome-language stripping to prevent label leakage into the mechanism match.
* Deployed the full pipeline as a CPU-only, Dockerized FastAPI + uvicorn service with a single-page UI and NDJSON streaming that surfaces each inference stage live.

**Managing Multihoming Workers in the Gig Economy (Adversarial Estimation)** — *Research Assistant, Haas School of Business (advised by Prof. Park Sinchaisri)*, Aug 2025 – Dec 2025
* Recovered the structural parameters governing gig-driver multihoming via adversarial estimation, training a critic to distinguish real platform decision data from simulated outcomes and updating primitives by descending the critic's gradient.
* Replaced the unstable BCE-discriminator objective with a WGAN-GP critic, reducing gradient pathologies in the deep critic and improving GAN performance by 5.31% in KL-divergence.
* Stabilized training and improved KL-divergence by a further 10.7% through bootstrap driver resampling, mini-batching, and gradient clipping; implemented a bootstrap variant of the adversarial loop for parameter confidence intervals and a backtracking routine that re-simulates quit decisions to validate recovered parameters.

**Real-Time Bidding & Channel Allocation for Advertising** — *Research Assistant, CUHKSZ (advised by Prof. Xiaoying Tang, with Tencent Inc.)*, Aug 2024 – May 2025
* Modeled multi-channel ad-retrieval merging as a cooperative game and built a Shapley-value online algorithm quantifying each channel's marginal contribution, improving total revenue by 7.5% across distributed benchmarks.
* Implemented and compared six candidate-retrieval channels over sparse user–item interaction matrices to score channel contributions.
* Developed a second-price multi-slot auction simulation with budget-constrained and CPA-constrained bidding strategies to evaluate allocation policies, achieving up to 8.2% revenue gains in the production-quality bidding system.

**Heuristic for Constrained Assortment Optimization (Max-H)** — *Research Assistant, CUHKSZ (advised by Prof. Guillermo Gallego)*, Oct 2023 – May 2024
* Designed and implemented the Max-H heuristic for assortment optimization under variants of the Nested Logit Model, with LP/MIP formulations in PuLP and Gurobi and utility sampling via Gumbel random variables.
* Benchmarked Max-H against closed-form optima and brute-force baselines under nest-level and overall cardinality constraints across 1,000+ synthetic instances, achieving a <5% optimality gap where no optimal solution is known.

Industry Experience
======

**Astrabreeze, Inc.** — *Machine Learning Research Intern*, Jul 2026 – Sep 2026 (expected)
* Formalized deadline-constrained retrieval of currently-valid personal facts (misattribution / staleness / lateness taxonomy) and designed a keyed temporal supersession mechanism with two proved correctness guarantees.
* Built a 240-query controlled update benchmark; on synthetic corpora, supersession eliminated stale-fact exposure (66.2% → 0) and current/superseded co-injection (52.5% → 0), and raised clean retrieval from .283 to .875.
* Benchmarked 7 retrieval arms under identical corpus and deadline budgets: .875 clean vs .758 for validity-filtered BM25 and ≤.212 for every validity-agnostic lexical, dense, and hybrid baseline.

**Baidu, Inc.** — *Data Development Intern*, Oct 2024 – Jan 2025
* Processed and cleaned 10GB+ of SFT text data on a Hadoop–Spark cluster, integrating it into ERNIE's security domain; automated distributed text labeling with trained models via Linux shell scripts on cloud servers, scaling to 100K+ documents.
* Built an n-gram + cosine-similarity data-enrichment pipeline that boosted mining precision by 10.4% on 500K+ samples, and designed statistical experiments assessing data quality (logical coherence, vocabulary entropy, domain specificity).
* Trained a multi-class text-genre classifier on ERNIE-3.0 using prompt engineering and pseudo-labeling, reaching 75% accuracy (F1 = 0.76) on 20K evaluation samples.

**Geely Automobile Holdings Limited** — *Algorithm Engineering Intern*, Jun 2024 – Aug 2024
* Processed 100+ time-series data streams from EV charging stations using linear and spline interpolation for missing values, persisted to a cloud SQL database.
* Built a 30-minute-interval simulation model with 48 dynamic parameters capturing charging curves and station load, and optimized it under 10 hard and 3 soft constraints via exhaustive search, improving charging efficiency by 30%.

**Shenzhen Bominwell Robotics Co., Ltd.** — *Business Analysis Intern*, Jun 2023 – Aug 2023
* Analyzed 50K+ historical sales and after-sales records with Python (pandas, NumPy) and time-series clustering to model demand volatility and product-lifecycle trends.

Selected Course Projects
======
* **Frequency Response Analysis of a Waveguide via a Helmholtz Solver** (Prof. Per-Olof Persson, UC Berkeley), Jan 2024 – May 2024 — Delaunay refinement mesher and finite-element Helmholtz solver in Julia, with a frequency sweep to locate resonance. [Details](/projects/helmholtz-waveguide-solver/)
* **Background Extraction from Video via SVD** (Prof. Andre Milzarek, CUHKSZ), Nov 2023 – Dec 2023 — leading singular components via power iteration to reconstruct the low-rank static background. [Details](/projects/background-extraction-svd/)
* **Hierarchical Bayesian Linear Modeling with Gibbs Sampling** (Prof. Fangda Song, CUHKSZ), Nov 2023 – Dec 2023 — inverse-Wishart / multivariate-normal / inverse-gamma priors with a hand-derived Gibbs sampler. [Details](/projects/hierarchical-bayesian-gibbs/)

Conference Presentations
======
* **2026 INFORMS Revenue Management & Pricing (RMP) Section Conference** — *Dispatching to Develop: Worker Agency and Workforce Development in Gig Platforms* (accepted).

Skills
======
* **Languages & Core:** Python (proficient), C++, Java, Julia, SQL, Go, Linux Shell, R, Swift
* **Machine Learning:** PyTorch, TensorFlow/Keras, scikit-learn; LLMs (GPT-4, LLaMA, ERNIE), GANs (WGAN-GP), reinforcement learning & bandits, NLP (TF-IDF, sentence embeddings, UMAP/HDBSCAN), RAG and information retrieval (BM25F, graph-based retrieval), prompt engineering, feature engineering, model evaluation
* **Optimization & OR:** Gurobi, PuLP, CVXOPT; linear/integer programming, combinatorial bandits, assortment & revenue optimization, Shapley-value allocation, simulation
* **ML Infrastructure & Systems:** ML pipelines, distributed computing (Spark, Hadoop), Docker, FastAPI, CI/CD, Airflow, CUDA, Git, on-device / low-latency inference, observability & monitoring
* **Data & Cloud:** AWS/GCP, SQL databases, data ingestion & transformation, A/B experimentation, unit testing, object-oriented design
