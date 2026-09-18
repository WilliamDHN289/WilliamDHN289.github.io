---
title: "An AI Agent for Aviation Safety Analysis (NLP + LLMs)"
collection: research
permalink: /research/aviation-safety-ai-agent/
excerpt: 'A five-stage NLP pipeline that turns 3,500+ unstructured NTSB accident-report PDFs into structured, clustered accident mechanisms — recovering missing fields with per-field classifiers, building mechanism clusters with UMAP + HDBSCAN, and serving the whole thing as a CPU-only Dockerized FastAPI application with live streaming inference.'
date: 2025-09-01
daterange: 'September 2025 – May 2026'
role: 'Research Assistant'
institution: 'UC Berkeley'
advisor: 'Prof. Gabriel Gomes and Woolpert Inc.'
methods: 'TF-IDF + SGD classifiers, MiniLM sentence embeddings, UMAP, HDBSCAN, geo-KMeans, FastAPI, Docker'
codeurl: 'https://github.com/WilliamDHN289/NTSB_reader'
---

The problem
======

Aviation safety knowledge is locked inside prose. NTSB accident reports are narrative PDFs with inconsistent structure and large gaps in their structured fields, which makes it hard to ask the question investigators actually care about: *what other accidents happened for the same underlying reason as this one?*

What I did
======

* **Architected a five-stage NLP pipeline** ingesting **3,500+ unstructured NTSB accident-report PDFs**: PyPDF2 text extraction → section parsing → field imputation → feature encoding → mechanism-cluster matching.
* **Recovered missing structure.** Trained per-field TF-IDF + SGD classifiers to impute **12+ missing structured attributes**, raising usable data specificity from **30% to 95%**.
* **Built accident-mechanism clusters** by combining UMAP dimensionality reduction with HDBSCAN clustering and geo-KMeans, producing historical mechanism groupings rather than surface-level topic bins.
* **Prevented label leakage.** Implemented semantic cluster assignment with MiniLM sentence embeddings and cosine similarity, applying *outcome-language stripping* so that words describing the consequence of an accident cannot leak into the match on its mechanism.
* **Shipped it as a service.** Deployed the pipeline as a **CPU-only, Dockerized FastAPI + uvicorn** application with a single-page UI and NDJSON streaming that surfaces each inference stage live, making the analysis interactive rather than batch.

Why it matters
======

The leakage-control step is what makes the retrieval trustworthy: without it, the model matches accidents that *ended* alike rather than accidents that *began* alike. Running CPU-only and in a container means safety analysts can run it on ordinary infrastructure, which is usually the binding constraint on whether a research pipeline gets used at all.
