---
layout: page
title: Cross-Linguistic Modeling of Negation
description: Reproducible CHILDES analysis and Bayesian growth models of children's negation.
# img: assets/img/childes_negation.webp
importance: 3
category: research
---

In the Language Logic Learning Lab at UC Davis, advised by Prof. Masoud Jasbi, I study how children acquire negation across six languages.

### Data and annotation rules

I built a reproducible R pipeline using childesr to process 33.8 million CHILDES tokens from 2,854 children. The pipeline standardizes batch ingestion, Feather caching, and exclusion auditing.

I defined inclusion and disambiguation rules to separate discourse negation from sentential negation. Mixed utterances contribute to both categories, while fixed expressions without a negative meaning are excluded.

### Modeling development

I fit Bayesian Gompertz growth curves in brms (Stan) to estimate onset ages and 95% credible intervals. The analysis places the emergence of negators within 12 to 24 months, with discourse negation generally preceding sentential negation.

### Status

Abstract accepted for a BUCLD 51 remote poster (2026). First-author manuscript in preparation.
