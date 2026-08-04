---
title: "Background Extraction from Video via SVD"
collection: portfolio
permalink: /projects/background-extraction-svd/
excerpt: 'Separating a static background from moving foreground by treating a video as a matrix: reshape frames into columns, extract the dominant singular components by power iteration, and reconstruct the low-rank background.'
date: 2023-11-02
daterange: 'November 2023 – December 2023'
context: 'Course project'
institution: 'CUHK-Shenzhen'
supervisor: 'Prof. Andre Milzarek'
stack: 'Python, NumPy, power iteration, low-rank matrix approximation'
---

* Reshaped video frames into column vectors to form a data matrix, then computed its **leading singular value and singular vectors using power iteration** rather than a black-box SVD routine.
* Reconstructed the **low-rank background** from the dominant singular components, recovering the static background image and, by subtraction, the moving foreground.

The appeal of this problem is how little machinery it needs: the observation that a static scene is a rank-one story and everything else is the residual does most of the work.
