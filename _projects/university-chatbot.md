---
title: "University Chatbot"
summary: "An assistant for university FAQs, built with a fine-tuned LLM and retrieval."
description: "QLoRA fine-tuning and retrieval-augmented generation for university FAQ answering."
featured: true
blurb: "An assistant for university FAQs that has to stay close to what the university actually says. I turned SharePoint content into more than 600 question and answer pairs, fine-tuned LLaMA 2 and DeepSeek with QLoRA, and added FAISS retrieval for facts that change."
order: 3
github: https://github.com/berfinito/Chatbot
---

## Problem

Students ask the same questions about deadlines, modules and policy. A general language model will answer them fluently and may invent the policy, which is worse than no answer. The assistant had to stay close to what the university actually says.

## Approach

There was no ready-made dataset, so I built one: content scraped from SharePoint became more than 600 question and answer pairs.

I fine-tuned LLaMA 2 and DeepSeek with QLoRA, which keeps memory needs low enough for a single GPU. Fine-tuning teaches tone and domain vocabulary, but it is a poor place to store facts that change. For those I added retrieval: documents are chunked, embedded and searched with FAISS, and the matching passages go into the prompt.

## Results

I compared four variants on retrieval and generation quality, to separate what fine-tuning contributed from what retrieval contributed:

- domain-adapted
- domain-adapted, then trained on question and answer pairs
- question and answer training with retrieval
- domain adaptation, question and answer training and retrieval together

The result was deployed to Hugging Face Spaces.

## What I learned

Fine-tuning and retrieval solve different problems, and the data preparation took more care than either. A few hundred pairs is a small set, so I would not trust the assistant on questions far from the source pages without a larger evaluation.
