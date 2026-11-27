---
layout: page
title: PaperRAG
description: Paper discovery, cited question answering, and reproducible retrieval evaluation.
# img: assets/img/paperrag.webp
importance: 1
category: engineering
---

PaperRAG is my independent project for finding research papers and answering questions with paragraph-level citations. Built with Python, LangGraph, FastAPI, and Streamlit, it uses the QASPER corpus to evaluate retrieval and answer generation.

[View the code on GitHub](https://github.com/ybai1110/PaperRAG)

### Retrieval and backend

The system routes requests to paper discovery, question answering, or clarification. BM25 searches paper titles and abstracts first. For questions about a selected paper, evidence retrieval combines BM25 and latent semantic analysis. Generated citations are checked against retrieved evidence, and the system can abstain when evidence is insufficient.

I built the data pipeline to map QASPER annotations to stable paragraph IDs, producing 79,965 paragraphs and 5,049 questions with a frozen corpus fingerprint. A 16-paper LRU cache reuses retrieval state for repeated questions about a selected paper.

### Evaluation

The evaluation harness separates raw open-domain, paper-anchored, paper-oracle, and evidence-oracle conditions. I reproduced a 100-question validation benchmark across 281 papers with a matching corpus fingerprint.

In a separate 43-question held-out study within individual papers, hybrid retrieval increased nDCG@10 from 0.366 to 0.383 at approximately 12 times the retrieval latency of BM25. This comparison measures the retrieval quality and latency tradeoff within that study, rather than overall answer quality.

After caching, median evidence retrieval latency fell 97.7% to 99.4% across two test papers, with all 42 paired evidence rankings unchanged.
