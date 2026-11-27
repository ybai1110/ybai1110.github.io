---
layout: page
title: Federal Court Transcript Corpus
description: Reconstructing courtroom dialogue and speaker roles from the RECAP archive.
# img: assets/img/recap_transcripts.webp
importance: 2
category: research
---

As a research assistant in the Linguistic Mechanisms Lab at UC Davis, advised by Prof. Rob Voigt, I build data pipelines for studying dialogue in U.S. federal court transcripts.

### Corpus and speaker attribution

I built a Python pipeline over CourtListener's RECAP archive to parse 29,336 transcripts across 94 federal courts. Integrating docket metadata produced 10.7 million structured records for legal NLP research.

Speaker attribution uses witness oaths, examiner bylines, and dialogue context. These rules resolved speaker names for 6.58 million records and assigned questioner or respondent roles to 1.83 million records.

### Reconstructing courtroom dialogue

Multi-column OCR and interrupted speech can obscure the order of courtroom questions and answers. I used line-number patterns and character-level source spans to correct reading order and speaker-turn boundaries.

In a matched evaluation of 25 transcripts from 17 courts, valid question-answer turn pairs increased from 18,315 to 34,617, and interruption markers increased from 839 to 1,425. I checked reconstructed sequences against 91 exact source anchors and audited the parser across the corpus to verify that OCR cleanup preserved turn order and speaker metadata.

### Status

Manuscript in preparation, co-first author. The project is targeting submission to ACL 2027.
