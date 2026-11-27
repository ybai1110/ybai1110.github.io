---
layout: page
title: PaperRAG
description: Scientific paper QA system with FastAPI, LangGraph, and controlled retrieval ablations.
# img: assets/img/paperrag.png
importance: 1
category: engineering
---

**PaperRAG** is an independent scientific paper question-answering system built with **LangGraph**, **FastAPI**, and **Streamlit**, evaluated on the QASPER benchmark (79,965 paragraphs and 5,049 questions).

[View Repository on GitHub](https://github.com/ybai1110/PaperRAG)

### Motivation

RAG systems over academic papers often look plausible in ad-hoc demos while quietly failing to cite actual evidence or justify the latency cost of heavier retrieval stacks. I built PaperRAG to pair a clean backend architecture with repeatable, controlled ablations.

### Architecture & Engineering

- **Retrieval & Orchestration:** Implemented modular BM25 and hybrid retrieval pipelines orchestrated through LangGraph and served via FastAPI.
- **Connectors & Caching:** Added an arXiv metadata connector, a 16-paper LRU cache, and automated API and regression tests.
- **Backend Infrastructure:** Actively containerizing and refactoring the persistence layer with Docker Compose, PostgreSQL, and Alembic migrations.

### Evaluation Results

- **Validation Audit:** Audited 100 QASPER validation questions (88 paper-dependent) under a 4-condition evaluation protocol.
- **BM25 vs. Hybrid Retrieval (43 held-out questions):** Hybrid retrieval improved nDCG@10 from `0.366` to `0.383` at roughly `12x` latency, quantifying the accuracy-latency trade-off.
- **Retrieval Depth (5 vs. 10 passages):** Expanding top-k from 5 to 10 increased gold-evidence hit rate from `55.4%` to `70.3%` across 74 questions. In a 17-question GPT-4o-mini pilot, citation-supported answers rose from `3` to `10` at approximately `1.8x` input tokens.
