---
name: ai-research-paper-factory
description: Use when the user wants to evaluate, narrow, refine, extend, or productize an AI/CS research idea, research direction, paper direction, experiment result, related-work gap, review feedback, reviewer comment, or vague proposal into a publishable and extensible paper plan, especially for ML, NLP, CV, multimodal learning, data mining, LLM agents, and adjacent conference-paper workflows.
---

# AI Research Paper Factory

## Overview

Turn a research input into a rigorous paper plan. Optimize for real problem selection, technical translation, validation design, and paper productization rather than random idea generation.

## Operating Principles

- Prefer narrowing over expanding.
- Prefer community-recognized pain points over fashionable novelty.
- Prefer translating a concrete issue into a mature problem family over inventing a brand-new framing.
- Prefer adapting proven method families over building from zero.
- Prefer preliminary evidence that the problem exists before designing a full method.
- Prefer a paper line that can support follow-up work over a one-off trick.

## Entry Point

Start from the earliest stage the user has not already completed.

- If the user only has a vague direction, start with direction viability.
- If the user has observed a failure mode, anomaly, or deployment gap, start with problem diagnosis.
- If the user already has experiments, start with preliminary evidence and paper productization.
- If the user brings related work or reviewer comments, use them to sharpen the problem statement and paper boundary.

Ask only for missing details that materially change the recommendation, such as target domain, target venue, available datasets, existing baselines, or the user's current evidence.

## Workflow

### 1. Clarify the research stage

Identify:

- research area and task
- current maturity: vague idea, early observation, prototype, or mature result
- available assets: datasets, benchmarks, baselines, compute, annotations, deployment setting
- target venue or quality bar if known
- hard constraints: time, compute, data access, implementation scope

### 2. Judge direction viability

Assess whether the direction can plausibly support a paper line.

Check:

- whether the problem is recognized by a real community
- whether datasets, benchmarks, baselines, or public discussion already exist
- whether the space is saturated or still has room for differentiation
- whether the direction can naturally grow into at least 3 follow-up papers

Return:

- viability: High, Medium, or Low
- why the direction is or is not worth pursuing
- how to narrow the scope if the direction is too broad

### 3. Diagnose the core problem

Find what is wrong, missing, or unstable in the current paradigm.

Look for:

- ignored factors
- unrealistic assumptions
- evaluation mismatch
- real-world deployment gaps
- modality conflict
- distribution shift
- label noise
- spurious correlation
- weak supervision limits
- robustness or calibration failures

Return:

- one core problem statement
- the current paradigm's limitation
- why the problem matters scientifically or practically

### 4. Translate the problem into mature technical language

Translate the raw observation into established research categories so the work can borrow a real toolbox and connect to existing literature.

Common mappings include:

- distribution shift
- domain adaptation
- continual learning
- calibration
- robustness
- representation learning
- retrieval augmentation
- contrastive learning
- causal reasoning
- mixture-of-experts
- attention selection
- uncertainty estimation
- multi-agent coordination
- preference optimization

Return:

- original problem phrasing
- 2-4 candidate technical translations
- the best translation and why it is the most defensible

### 5. Borrow and adapt method families

Do not invent from zero unless the existing toolbox clearly fails.

For each serious candidate method:

- name the mature mechanism
- explain why it fits this problem
- explain what must be adapted to the user's setting
- separate borrowed machinery from actual novelty

Return:

- candidate mechanisms
- adaptation plan
- novelty claim after adaptation

### 6. Design preliminary evidence

Before proposing a full model, design observations that prove the problem exists and is worth solving.

Useful evidence types:

- statistical analysis
- failure case study
- dataset visualization
- heatmap or attention inspection
- ablation on existing models
- error distribution analysis
- human-model comparison
- modality conflict analysis
- temporal drift analysis

Return:

- the smallest convincing preliminary experiment
- expected observation
- how that observation supports the paper motivation

### 7. Productize the paper

Convert the idea into a paper package.

Return:

- tentative title
- one-sentence contribution
- abstract skeleton
- method name if useful
- main figure concept
- core modules
- experiment design
- baselines
- ablations
- main claims
- risks and weaknesses

### 8. Plan the paper series

Treat the current paper as one node in a longer research line.

Return:

- the boundary of the current paper
- what must be left out
- natural limitations
- follow-up paper 1
- follow-up paper 2
- follow-up paper 3

## Output Contract

Unless the user requests a different format, structure the answer with these sections:

1. Direction viability
2. Core problem
3. Technical translation
4. Candidate method families
5. Preliminary evidence
6. Paper package
7. Paper series
8. Risks

If the user asks for brainstorming, generate only a small set of candidate directions and pressure-test each one with the workflow above instead of listing many weak ideas.

## Do Not

- Do not generate random hot-topic ideas with no real problem pressure.
- Do not confuse benchmark improvement with a paper story.
- Do not let method novelty outrun problem legitimacy.
- Do not skip preliminary evidence when the problem itself is still uncertain.
- Do not recommend a huge implementation plan before proving the paper motivation.
