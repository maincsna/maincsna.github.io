---
title: 'Mapping the Gap Between AI Research and Practice'
description: 'Building an automated pipeline that collects 20,000 records from arXiv and GitHub, clusters them semantically, and uses a RAG system to explore where research outpaces practice — and vice versa.'
pubDate: 'Feb 28 2026'
heroImage: '../../assets/blog-placeholder-1.jpg'
---

One of the things that struck me during my coursework at UIUC was how disconnected the AI research world can feel from the open-source ecosystem. A paper drops on arXiv, gets hundreds of citations, and sometimes nobody publishes a usable implementation. Meanwhile, GitHub is full of mature, well-starred repositories covering techniques that the academic literature barely discusses anymore. I wanted to quantify that gap.

The result is [ai-research-practice-mapping](https://github.com/maincsna/ai-research-practice-mapping) — a Python pipeline that collects AI papers from arXiv and AI repositories from GitHub, unifies them into a common schema, clusters them semantically, and exposes the combined dataset through a RAG (Retrieval-Augmented Generation) system. The final dataset contains **20,520 records**: 9,637 arXiv papers and 10,883 GitHub repositories organized into 20 semantic clusters.

## The Pipeline at a Glance

The system is split into four stages, each runnable independently:

1. **Acquisition** — collect raw data from arXiv and GitHub APIs
2. **Processing** — clean text, generate embeddings, cluster
3. **Analysis** — visualize temporal trends, cluster composition, and research-practice gaps
4. **RAG** — build a FAISS vector store and query it semantically

Everything is driven by a single `config.yaml` file, so changing date ranges, keyword filters, or clustering parameters doesn't require touching code.

## Data Acquisition

### arXiv

The arXiv collector queries across four CS categories — Machine Learning, Computation & Language, Computer Vision, and Artificial Intelligence — filtering by keywords like "transformer," "diffusion model," "reinforcement learning," and "large language model." It builds a compound query string that combines category filters, date ranges, and keyword matches.

Two engineering challenges stood out. First, arXiv's API has a hard pagination limit at 10,000 results — requesting a higher offset returns an HTTP 500. The collector detects this and gracefully stops rather than crashing. Second, the API is rate-limited, so the collector spaces requests 3 seconds apart and retries with exponential backoff (up to 100 retries) when it hits transient failures.

Every batch of results is checkpointed to disk, so if the process is interrupted after collecting 8,000 papers, it picks up from where it left off.

One useful detail: the collector scans each paper's abstract for GitHub URLs using a regex pattern. These links become inputs to the GitHub collection phase, connecting research to its corresponding implementations.

### GitHub

The GitHub collector uses two search strategies:

1. **Topic-based** — searches for repos tagged with topics like `machine-learning`, `deep-learning`, `transformers`, and `diffusion-models`, filtered to Python/Jupyter Notebook repos with at least 10 stars
2. **URL-based** — fetches the specific repositories linked from arXiv paper abstracts

This two-phase approach ensures the dataset captures both the broader open-source AI ecosystem and the specific repos that researchers themselves link to. Repos are deduplicated by ID across all search strategies.

The GitHub API has separate rate limits for its core and search endpoints. The collector monitors both independently and pauses when either approaches its limit, then resumes automatically when the window resets.

## Processing: From Raw Text to Clusters

### Cleaning and Unification

Raw arXiv papers and GitHub repos have completely different schemas — different column names, different text formats, different metadata. The cleaner standardizes everything into a unified schema:

| Unified Column | arXiv Source | GitHub Source |
|---|---|---|
| `title` | Paper title (cleaned) | Repo name (cleaned) |
| `description` | Abstract (cleaned) | Repo description (cleaned) |
| `date` | Published date | Created date |
| `categories` | arXiv categories | Language + topics |

Text cleaning strips URLs, special characters, and excessive whitespace, then lowercases everything. Records with fewer than 50 characters of text after cleaning are discarded.

### Embeddings

Each record's `text` field (title + description concatenated) is embedded using `sentence-transformers/all-MiniLM-L6-v2`, producing 384-dimensional vectors. This model is small enough to run on a CPU in reasonable time but captures semantic similarity well enough for clustering.

The key design decision here was to embed arXiv papers and GitHub repos into the **same vector space** using the same model. This is what allows the clustering step to group them together — a paper about "attention mechanisms in vision transformers" lands near a GitHub repo implementing the same concept, even though one is an academic abstract and the other is a README.

### Clustering

I used K-Means with 20 clusters. The choice of K was guided by domain intuition — AI has roughly that many distinct subfields at the level of granularity I wanted (RL, NLP, computer vision, diffusion models, etc.). HDBSCAN is also supported as an alternative for cases where you don't want to specify K upfront.

For visualization, the 384-dimensional embeddings are reduced to 2D using UMAP. The resulting scatter plots, colored by cluster ID and by source (arXiv vs. GitHub), give an immediate visual sense of which regions of the embedding space are dominated by research vs. practice.

## What the Clusters Revealed

The most interesting output is the research-practice gap analysis. For each of the 20 clusters, the pipeline computes the percentage of records from arXiv vs. GitHub. Clusters where one source exceeds 70% are flagged.

### Research-heavy clusters (papers far outpacing implementations)

- **Reinforcement learning theory** — 99.0% arXiv (687 papers, 7 repos). RL policy research is prolific but very few implementations are shared.
- **LLM research** — 98.7% arXiv (1,194 papers, 16 repos). The volume of LLM papers dwarfs the number of open-source implementations.
- **Multimodal vision and reasoning** — 97.1% arXiv. This fast-moving area generates papers much faster than repos appear.
- **Medical image segmentation** — 88.7% arXiv. Likely due to data privacy constraints limiting what can be open-sourced.
- **Adversarial attacks and LLM safety** — 87.4% arXiv. Security research with understandably cautious code release.

### Practice-heavy clusters (implementations outpacing formal research)

- **Jupyter notebooks and ML tutorials** — 99.9% GitHub (avg. repo year: 2019). Educational content lives almost entirely on GitHub.
- **Transformer implementations in PyTorch** — 99.9% GitHub (avg. repo year: 2020). The community has thoroughly implemented the canonical architectures.
- **Deep learning with Keras/TensorFlow** — 99.1% GitHub (avg. repo year: 2018). Mature framework ecosystems with extensive example code.
- **Deep RL implementations** — 97.7% GitHub. Interesting contrast with the research-heavy RL theory cluster — the *implementations* that do exist are well-maintained, but they cover a narrow slice of what's published.

### The temporal dimension

A striking pattern emerged in the temporal data. Practice-heavy clusters have older average repo creation dates (2018–2020), suggesting these are mature, well-established tools. Research-heavy clusters are dominated by 2025 papers, reflecting the current frontier. The gap isn't just topical — it's temporal. Research moves fast; open-source implementations follow with a lag.

## The RAG System

The final stage builds a retrieval-augmented generation system over the dataset. It uses FAISS with inner-product search (L2-normalized embeddings make this equivalent to cosine similarity) and the same `all-MiniLM-L6-v2` model for query embedding.

The RAG subset is curated rather than random — it prioritizes arXiv papers that link to GitHub repos and GitHub repos with above-median star counts. This keeps the retrieval focused on high-signal records.

Queries like *"What recent diffusion model papers have GitHub implementations?"* return ranked results with relevance scores. The system supports an optional LLM layer (GPT-3.5) for generating natural-language answers from retrieved documents, but the retrieval-only mode is useful on its own for exploration.

## Reproducibility

This was a data curation course project, so reproducibility was a first-class concern:

- Fixed random seed (`42`) everywhere — arXiv sampling, K-Means initialization, UMAP
- **36 provenance records** — JSON files logging every pipeline run with timestamps, parameters, and record counts
- Checkpoint files for both collection stages, so interrupted runs resume cleanly
- A `DATADICTIONARY.md` documenting every column in every output file
- `citation.cff` and `codemeta.json` for formal citation metadata

## What I Learned

Building this project reinforced a few things:

**API rate limits require real engineering.** Both arXiv and GitHub impose limits that are easy to hit when collecting at scale. Naive retry logic isn't enough — you need checkpoint-based resumption, separate rate-limit tracking for different API endpoints, and graceful degradation when hard limits (like arXiv's 10K offset cap) are reached.

**Unified schemas unlock cross-source analysis.** The decision to map arXiv papers and GitHub repos into the same schema and embedding space was what made the gap analysis possible. Without it, they're just two separate datasets.

**Clustering is as much art as science.** The choice of K, the embedding model, and the dimensionality reduction method all affect what patterns emerge. I tried several configurations before settling on one that produced interpretable clusters aligned with recognizable AI subfields.

The full source code, data, and results are available on [GitHub](https://github.com/maincsna/ai-research-practice-mapping).
