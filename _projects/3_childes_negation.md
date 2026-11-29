---
layout: page
title: Cross-Linguistic Modeling of Negation
description: Reproducible CHILDES analysis and Bayesian growth models of children's negation.
img: assets/img/projects/childes-negation-poster.png
importance: 3
category: research
---

In the Language Logic Learning Lab at UC Davis, advised by Prof. Masoud Jasbi, I study how children acquire negation in English, Spanish, French, Mandarin Chinese, German, and Japanese.

{% include figure.liquid path=page.img alt="BUCLD 51 poster: Onset Age of Production for Negation Words Across Six Languages" caption="BUCLD 51 remote poster; abstract accepted. Select the image to inspect the poster." class="img-fluid rounded" avoid_scaling=true zoomable=true %}

[Open the full-size poster]({{ page.img | relative_url }}).

### Data and annotation rules

I built a reproducible R pipeline using childesr to process 33.8 million CHILDES tokens from 2,854 children. The pipeline standardizes batch ingestion, Feather caching, and exclusion auditing.

I defined inclusion and disambiguation rules to separate discourse negation from sentential negation. Mixed utterances contribute to both categories, while fixed expressions without a negative meaning are excluded.

### Modeling development

For the BUCLD analysis, I fit three-parameter Bayesian Gompertz growth curves in brms (Stan) to cumulative relative word frequencies for children aged 10 to 72 months. The parameters describe onset lag, maximum growth rate, and asymptote, with onset estimates and 95% credible intervals reported separately for discourse and sentential negation.

Across all six languages, cumulative production trajectories follow nonlinear S-shaped growth curves, and children begin producing a wide range of negative morphemes between 12 and 24 months. Together with recent experimental findings, these corpus-derived estimates provide converging evidence that negation emerges in comprehension and production during the second year of life.

### Status

Abstract accepted for a BUCLD 51 remote poster (2026). First-author manuscript in preparation.
