---
title: 'AI Research-Practice Mapping'
description: 'An automated pipeline that collects 20k records from arXiv and GitHub, clusters them semantically, and uses a RAG system to explore gaps between AI research and open-source practice.'
tags: ['Python', 'FAISS', 'sentence-transformers', 'scikit-learn', 'UMAP', 'Pandas']
repoUrl: 'https://github.com/maincsna/ai-research-practice-mapping'
featured: true
publishDate: '2025-12-11'
---

## Overview

A data curation pipeline that systematically maps the relationship between AI research (arXiv papers) and AI practice (GitHub repositories). The system collects, cleans, embeds, clusters, and analyzes 20,520 records — 9,637 papers and 10,883 repos — organized into 20 semantic clusters to reveal where research outpaces practice and vice versa.

## Pipeline

1. **Acquisition** — arXiv API (4 CS categories, 7 keyword filters, checkpointing, retry with backoff) and GitHub API (topic search + URL extraction from paper abstracts, separate rate-limit tracking for core vs. search endpoints)
2. **Processing** — text cleaning, unified schema mapping, embedding with `all-MiniLM-L6-v2` (384-dim), K-Means clustering (K=20)
3. **Analysis** — temporal trends, cluster composition, TF-IDF keyword extraction, research-practice gap identification (>70% single-source threshold)
4. **RAG** — FAISS vector store with cosine similarity search, optional GPT-3.5 answer generation, curated subset prioritizing linked papers and high-star repos

## Key Findings

- **RL theory** is 99% papers / 1% repos — prolific research with almost no shared implementations
- **Transformer implementations** are 99.9% GitHub — the community has thoroughly built the canonical architectures
- Practice-heavy clusters average repo creation dates of 2018–2020 (mature tools); research-heavy clusters are dominated by 2025 papers (current frontier)

## Reproducibility

Fixed random seeds, 36 provenance JSON records, checkpoint-based resumable collection, a full data dictionary, and `citation.cff` / `codemeta.json` for formal citation.
