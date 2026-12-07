---
title: 'Harm Injection and Survival Analysis for AI Agents'
context: Team project (3 students) · CS 6983 Agentic AI, Northeastern University
summary: >-
  A safety layer inside the forward pass of a tool-using LLM agent. At every
  step, a ReAct agent on Qwen2.5-7B-Instruct reads its residual stream, scores
  it along a harm direction that abliteration cannot remove, and accumulates
  the score; once a gate fires, it steers the model for the rest of the task.
  We evaluate on AgentHarm against prompting and MechSuits baselines on an
  abliterated model. Our reproduction of MechSuits matches its detection
  results but not its steering results.
started: 2026-10-01
status: Pilot complete; full experiment in December 2026
tags: [ai safety, activation steering, llm agents]
links:
  repo: https://github.com/Teoman21/Final-project-Agentic-AI
featured: true
---
