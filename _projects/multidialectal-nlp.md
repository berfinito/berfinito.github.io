---
title: "Multidialectal NLP Pipeline"
summary: "My MSc dissertation: a pipeline from speech to knowledge graphs for Turkish, Kurmanji and Zazaki."
description: "MSc dissertation: speech recognition, topic modelling and knowledge graphs for Turkish, Kurmanji and Zazaki."
featured: true
home: true
order: 1
image: /assets/img/projects/nlp-pipeline-overview.png
image_alt: "Seven-stage pipeline from speech data through ASR, preprocessing, text analysis and knowledge graphs to evaluation and case studies"
github: https://github.com/berfinito/MultidialectalKnowledgeExtraction
report: /assets/thesis.pdf
---

{% include figure.html src=page.image alt=page.image_alt caption="Speech and written sources pass through recognition and cleaning before topics, keywords and graphs are built." %}

## Problem

Turkish has large corpora and a settled orthography. Kurmanji and Zazaki have very little data and inconsistent spelling, and I found no end-to-end path from speech to a knowledge graph covering all three.

## Approach

I used Common Voice v22 for speech, and Wikipedia dumps and the Zazagorani corpus for text.

**One decoding policy per language.** Turkish runs on Whisper medium with the language forced to Turkish: large-v2 gained little on word error, did worse on character error and took much longer. Kurmanji and Zazaki run on large-v2 with automatic language detection, where it was clearly better than medium.

**Bias prompts.** I tested whether prompting the decoder with words from the target language would steer it. The gains were small and did not repeat reliably, so the final runs leave prompts off.

**CTranslate2.** I converted the models to run under faster-whisper with reduced-precision weights. It was quicker but not stable enough, so the evaluation stayed on the standard implementation.

On the text side, BERTopic replaced LDA, which did poorly on short utterances. KeyBERT and YAKE extract keywords, and NetworkX builds co-occurrence graphs weighted by PMI and TF-IDF.

{% include figure.html src="/assets/img/projects/nlp-turkish-full-pmi-graph.png" alt="Turkish knowledge graph with a dense central cluster surrounded by a ring of weakly connected terms" caption="Turkish terms linked by PMI: a dense core with a wide fringe of loosely attached words." %}

## Results

Turkish was recognised most accurately and Zazaki least. Orthographic drift mattered: where text mixed Latin and Hawar spelling conventions, character error rose with it. The effect fell mostly on Kurmanji and Zazaki, and carried through into topics and graphs.

<div class="figure-row">
{% include figure.html src="/assets/img/projects/nlp-turkish-top15-tfidf.png" alt="Turkish top-15 TF-IDF keyword graph" caption="Turkish" %}
{% include figure.html src="/assets/img/projects/nlp-kurmanji-top15-tfidf.png" alt="Kurmanji top-15 TF-IDF keyword graph" caption="Kurmanji" %}
{% include figure.html src="/assets/img/projects/nlp-zazaki-top15-tfidf.png" alt="Zazaki top-15 TF-IDF keyword graph" caption="Zazaki" %}
</div>

## Limitations

There were no parallel recordings across the three languages, so one case study was redesigned around themes, and a machine translation study was deferred for lack of a corpus. Both gaps limit how much the comparison between the three languages can claim.
