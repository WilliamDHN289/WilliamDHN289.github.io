---
title: "Hierarchical Bayesian Linear Modeling with Gibbs Sampling"
collection: portfolio
permalink: /projects/hierarchical-bayesian-gibbs/
excerpt: 'A hierarchical linear model with inverse-Wishart, multivariate-normal, and inverse-gamma priors to reduce bias in multi-group regression, with posterior expectations approximated by a hand-derived Gibbs sampler.'
date: 2023-11-01
daterange: 'November 2023 – December 2023'
context: 'Course project'
institution: 'CUHK-Shenzhen'
supervisor: 'Prof. Fangda Song'
stack: 'R / Python, MCMC, Gibbs sampling, conjugate priors'
---

* Built a **hierarchical linear model** with inverse-Wishart, multivariate-normal, and inverse-gamma priors to reduce bias in multi-group regression, letting groups borrow strength from one another instead of being fit independently.
* Approximated posterior expectations of the coefficients via **Gibbs sampling**, and validated the result against a baseline linear model using posterior/prior density plots.

Deriving each full conditional by hand is the part that pays off later: it makes clear exactly which modeling assumption is doing the shrinkage.
