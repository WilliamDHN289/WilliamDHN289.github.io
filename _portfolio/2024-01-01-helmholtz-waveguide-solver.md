---
title: "Frequency Response Analysis of a Waveguide via a Helmholtz Solver"
collection: portfolio
permalink: /projects/helmholtz-waveguide-solver/
excerpt: 'A finite-element Helmholtz solver built from scratch in Julia — including a simplified Delaunay refinement mesher for a two-slit waveguide domain — swept across frequencies to locate resonance.'
date: 2024-01-01
daterange: 'January 2024 – May 2024'
context: 'Course project'
institution: 'UC Berkeley'
supervisor: 'Prof. Per-Olof Persson'
stack: 'Julia, finite element method, unstructured mesh generation'
---

* Implemented a **simplified Delaunay refinement algorithm** in Julia to generate an unstructured triangular mesh over a two-slit waveguide domain.
* Built a **finite-element Helmholtz solver** on that mesh, swept the excitation frequency to locate optimal resonance parameters, and visualized the resulting frequency response.

Writing both the mesher and the solver — rather than calling a PDE library — is what made the relationship between mesh quality and solution accuracy near the slits visible instead of theoretical.
