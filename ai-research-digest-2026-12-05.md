# AI Research Digest — 2026-12-05

> Note: Search coverage was thin this run (8-search cap; the index returned mostly older papers). Only 2 stories could be reasonably placed within the last 7 days, so only 2 are included rather than padding with older or unverifiable items. Dates are inferred from arXiv ID ranges, not confirmed submission dates.

**[Prompting / RAG]** — "Evaluating Aviation Safety Knowledge Extraction with SmolLM2: From Zero-Shot to Retrieval-Grounded Prompting" compares zero-shot prompting against retrieval-grounded prompting on a small language model for domain-specific safety knowledge extraction. It illustrates how much retrieved domain context can lift a small model in a specialist field. (Date inferred from arXiv ID 2611.34432, i.e. late November; not confirmed.)
*For your build:* Layer 2 (RAG examples) is where the gain should come from: test your pipeline with a small model plus retrieved expert examples against a larger model with Layer 1 alone, to measure how much of the quality comes from retrieval versus the system prompt.
Source: https://arxiv.org/pdf/2611.34432

**[Expert knowledge transfer / Critique loop]** — "SVIPE: Sequentially Verified Prior Elicitation" uses a closed loop of a Querying Agent, an Expert Agent and a Verifier Agent, where each knowledge claim from the Expert Agent must pass a calibrated evidence threshold before it updates the prior. It is about Bayesian inference, but the pattern is a verified loop for eliciting expert knowledge from an LLM.
*For your build:* Layer 3 (critique loop) could adopt a gate: only let a claim or example enter Layer 2 once the critic has passed it against an explicit evidence threshold, instead of accepting every critique-approved output.
Source: https://arxiv.org/pdf/2612.05696

**Wider Field** — Omitted: nothing in this week's results clearly qualified as a paradigm shift, and the only candidate news items came from low-quality, conflicting aggregator sources.
