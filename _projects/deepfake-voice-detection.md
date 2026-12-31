---
title: "Deepfake Voice Detection"
summary: "A classifier that separates real speech from synthetic speech, built on Whisper."
description: "Detecting AI-generated speech with a Whisper-based classifier and a CNN baseline."
featured: true
blurb: "A team project on telling real speech from synthetic speech. We built a CNN baseline on mel spectrograms, then adapted Whisper with LoRA adapters and tried 8-bit quantisation. The detector runs as a Gradio app where anyone can test a clip."
order: 2
image: /assets/img/projects/deepfake-cnn-baseline-confusion-matrix.png
image_alt: "Confusion matrix of the CNN baseline on 400 test clips"
image_caption: "CNN baseline, not the final model"
github: https://github.com/berfinito/DeepFakeAudioDetection
demo: https://huggingface.co/spaces/refikbklm/fake-audio-detector
---

## Problem

Synthetic voices are now convincing enough that listening is not a reliable test. A detector has to cope with recordings it has not heard, in more than one language, and run cheaply enough to be usable.

## Approach

This was a team project by three people; we shared the data labelling, the model code and the training. We started with a small convolutional network on mel spectrograms as a baseline, to see how far the raw acoustic picture would go on its own.

The main model adapts Whisper for audio classification. Fine-tuning every weight is expensive, so we trained LoRA adapters on the attention projections, and tried 8-bit quantisation to make inference lighter. The model is deployed as a Gradio app, where anyone can upload a clip.

## Results

{% include figure.html src="/assets/img/projects/deepfake-cnn-baseline-confusion-matrix.png" alt="Confusion matrix of the CNN baseline on 400 test clips: 159 and 136 correct, 36 and 69 wrong" caption="The CNN baseline on 400 test clips, about 74% correct. This is not the final model." %}

## Limitations

The only confusion matrix published so far is for the baseline, so I make no claim here about the final model's accuracy. Performance on voice generators outside the training data is the question I would test next.
