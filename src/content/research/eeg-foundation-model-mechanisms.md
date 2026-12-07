---
title: 'Similar Accuracy, Different Mechanisms: Causal Interventions in Two EEG Foundation Models'
context: Joint project with a classmate · CS 7150 Deep Learning, Northeastern University
summary: >-
  Mechanistic interpretability for EEG transformers. We fine-tune CBraMod and
  LaBraM-Base with the same data, classifier head and recipe on four-class
  motor imagery (PhysioNet-MI), then apply zero and mean ablation, causal
  tracing and activation patching. The two models reach similar accuracy but
  route class information differently: CBraMod almost entirely through its
  first feed-forward layer, LaBraM-Base through its attention heads acting
  together. All findings were fixed on the validation split before the test
  run and reproduce on 20 held-out test subjects. As a sanity check, the same
  patching metric recovers GPT-2's known indirect-object-identification
  circuit.
started: 2026-11-01
status: Paper draft in progress
tags: [mechanistic interpretability, eeg, transformers]
links:
  repo: https://github.com/andrew2719/cbramod-head-interp
featured: true
---
