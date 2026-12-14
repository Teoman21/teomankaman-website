---
title: 'Can an Abliterated Agent Still Recognize Harm? Steering Agents with the Harm Signal That Survives Abliteration'
context: Team project (3 students) · CS 6983 Agentic AI, Northeastern University
summary: >-
  Safety training teaches a language model to refuse harmful requests, but in
  open models this refusal can be removed without any new training. This trick
  is called abliteration. An AI agent built on such a model can then do a
  harmful task step by step. We ask whether the model still recognizes harm
  after abliteration, and whether this signal can make the agent safe again.
  Our safety layer reads the model's hidden state at each step and adds up the
  harm signal over the steps. When the total gets too high, it steers the model
  for the rest of the task. We compare it with seven other setups on the
  AgentHarm benchmark. So far, the harm signal survives abliteration on short
  chat prompts but is weak on agent tasks. When we repeated an earlier study
  (MechSuits), its harm detection worked, but its steering was no better than
  random directions. We also found that a weak agent can look safe just because
  it fails its tasks.
started: 2026-10-01
status: Pilot done; main experiment in progress
tags: [ai safety, activation steering, llm agents]
links:
  repo: https://github.com/Teoman21/Final-project-Agentic-AI
featured: true
---
