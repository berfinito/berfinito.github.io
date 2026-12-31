---
title: "Dialect Word Mining and Knowledge Graph"
summary: "Coursework on mining vocabulary from Turkish, Kurmanji and Zazaki speech into one graph."
description: "Mining vocabulary from Turkish, Kurmanji and Zazaki speech and linking it in a 900-node graph."
featured: true
blurb: "Coursework on mining vocabulary from Turkish, Kurmanji and Zazaki speech. I transcribed Common Voice recordings, compared Whisper with Wav2Vec2 and linked the words into a 900-node graph. The weak results for Kurmanji and Zazaki were the most instructive part."
image: /assets/img/projects/dialect-knowledge-graph-900-nodes.png
image_alt: "Network of 900 words in three coloured clusters, one per language"
order: 4
github: https://github.com/berfinito/dialectalwordmining
---

This was a coursework project for the Advanced Machine Learning module, separate from my [dissertation](/projects/multidialectal-nlp/): it looks at which words come out of speech recognition and compares Whisper with Wav2Vec2, where the dissertation measures a full pipeline with topics and evaluation.

## Problem

What does each language's vocabulary look like once it has been through a speech recogniser, and how much of it is real?

## Approach

I transcribed Common Voice recordings, counted the words in each language and compared them with the reference transcripts. For Kurmanji I also tried fine-tuning Wav2Vec2 on a small sample. NetworkX links words that occur together; for drawing I kept 300 per language.

{% include figure.html src="/assets/img/projects/dialect-knowledge-graph-900-nodes.png" alt="Network of 900 words in three coloured clusters, one per language, with links between them" caption="900 words and 7,709 links, coloured by language." %}

## Results

| Language | Whisper WER | Wav2Vec2 WER |
|---|---|---|
| Turkish | 27.6% | 41.9% |
| Kurmanji | 134.2% | not comparable |
| Zazaki | 104.8% | not comparable |

## Limitations

A word error rate above 100% means the output was mostly wrong: for Kurmanji and Zazaki, Whisper tended to write Turkish words. Those two clusters describe what the model heard rather than the languages themselves, which is the main thing I took into the dissertation.
