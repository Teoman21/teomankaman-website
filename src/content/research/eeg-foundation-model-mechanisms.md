---
title: 'Do EEG Transformers Have Circuits? Mechanistic Interpretability of CBraMod and LaBraM with a GPT-2 Reference'
context: Joint project with a classmate · CS 7150 Deep Learning, Northeastern University
summary: >-
  EEG foundation models are usually compared only by their accuracy. We ask
  whether two models with the same accuracy also work the same way inside. We
  fine-tune CBraMod and LaBraM in the same way on motor imagery, a task where a
  person only imagines moving their hands or feet. Both models reach about 62–63%
  accuracy. Then we switch off or swap parts of each model and watch how the
  output changes. The two models work differently. In CBraMod, one early part,
  the first feed-forward network, carries almost all of the class information.
  In LaBraM, the attention heads matter much more, but as a group, not one by
  one. We use GPT-2 as a reference, because its circuit is already known. The
  main results also hold on 20 test subjects that we kept aside.
started: 2026-11-01
status: Paper draft in progress
tags: [mechanistic interpretability, eeg, transformers]
links:
  repo: https://github.com/andrew2719/cbramod-head-interp
  website: https://andrew2719.github.io/cbramod-head-interp/
featured: true
---
