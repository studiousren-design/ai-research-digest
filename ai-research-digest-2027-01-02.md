# AI Research Digest — 2027-01-02

**[RAG / In-Context Learning]** — RAMP (Retrieval-Augmented Modular Prompt Tuning) pairs a learned continuous prompt with retrieved few-shot examples for low-resource data-to-text generation. It beats both 0-shot and 1-shot prompting across three runs, though coverage dipped with some backbones (Flan-T5 but not LED).
*For your build:* Layer 2 retrieval of examples works best when paired with a stable Layer 1 framing; test whether retrieved examples help on all dimensions or trade off coverage against fluency, and log per-metric results rather than a single score.
Source: https://arxiv.org/html/2612.30538v1

**[Alignment / Critique Loops]** — Self-Critic RL trains a model on structured rubric critiques, either critic-only or jointly with generation. Critic-only training improved answer quality at serving time and matched DPO on MT-Bench (beating it on MT-Bench Coding); the joint variant matched GRPO in domain and beat it out of domain.
*For your build:* Supports structuring the Layer 3 critique as an explicit rubric (scored criteria) rather than free-form feedback, and suggests critique skill itself transfers to better generation.
Source: https://arxiv.org/abs/2612.49345

**[Alignment / Critique Loops]** — "Learning From Its Own Critique" studies critique-based self-distillation in multi-turn RL with a simulator (single-seed). It hurt an 8B policy slightly (−2.4) but helped a 32B policy (+1.8), concluding rich feedback alone is insufficient and benefit depends on the learner's capacity to use it.
*For your build:* Layer 3 critique may only help if the generating model is strong enough to act on it; A/B test critique on/off per model size before assuming the loop adds value.
Source: https://arxiv.org/pdf/2612.45732

**Wider Field** — Omitted: nothing in this week's searches clearly qualified as a paradigm-shifting development.

*Note: searches returned mostly snippets without explicit publication dates; arXiv 2612.* IDs indicate December 2026 submissions, and the critique paper was reported as posted days before the search. Priority 3 (education) yielded nothing verifiably recent.*
