# AI Research Digest — 2026-11-28

> Note: search snippets carried no explicit publication dates. Recency is inferred from arXiv ID prefixes (2611 = November 2026) and aggregator dates; items marked (date unverified) should be checked.

**[Prompting / In-Context Learning]** — "The ROI of Small Examples" treats prompt construction under a fixed token budget as a resource-allocation problem, binning candidate demonstrations by length and building prompts from same-length examples. Across two QA benchmarks and six instruction-tuned LLMs, shorter demonstrations were generally the most effective use of prompt space, with gains saturating earlier on Natural Questions.
*For your build:* In Layer 2, prefer more short, tightly edited RAG examples over a few long ones, and cap example length per slot so the Layer 1 system prompt keeps its share of the token budget.
Source: https://arxiv.org/abs/2611.24971

**[Prompting / Critique-Loop Methods]** — "Revisiting LLMs as Context Engineers" frames context optimisation as an LLM loop that rewrites the context text from textual feedback rather than gradient updates, in the line of APE and OPRO. It compares variants using a fixed number of in-context examples, including retrieval-based reuse of demonstrations (only the abstract-level setup was visible, so headline results are unconfirmed).
*For your build:* Layer 3's critique could target the Layer 1 prompt and Layer 2 example selection instead of only the output, so critiques accumulate into prompt edits that you review.
Source: https://arxiv.org/pdf/2611.30494v1

**[AI in Education / Expert Knowledge Transfer]** (date unverified, COLM 2026 paper, arXiv 2611.14828) — The paper studies diversity in educational generation, using 3,021 inline feedback comments written by 61 experienced US middle and high school ELA teachers. Its findings suggest LLM outputs converge on a few dominant instructional forms rather than the range experts show.
*For your build:* Expect Layer 2 to flatten expert style; include varied expert examples per case and have Layer 3 check for homogeneity of feedback.
Source: https://arxiv.org/pdf/2611.14828

## Wider Field
**[GPT-6 designs proteins with general reasoning tools]** — Per aggregator reports (not checked against the primary preprint), OpenAI published a preprint saying its GPT-6 family can design protein structures and sequences using general reasoning and coding tools, without calling specialised biology models. An internal model matched or beat specialised models on many of 14 tasks, though full structure prediction stayed harder.
*Why it might matter later:* If general reasoning models can displace specialist scientific models, domain-specific tooling may become a thin layer of tool access and verification rather than bespoke models.
Source: https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-november-25-2026/
