# AI Research Digest — 2026-12-19

> Note: search snippets were thin this week. Publication dates are inferred from arXiv ID ranges (2612.xxxxx = December 2026), not confirmed from submission pages. No qualifying alignment/critique-loop paper from the last 7 days was found (2612.04113 on reward optimisation hiding violations is dated too early), and no Wider Field item qualified (the main candidate, OpenAI's math claim, is already in the covered list).

**[Prompting / In-Context Learning]** — A study of 20 LLMs on bandit and rock-paper-scissors tasks with shifting environments (non-stationarity) found that every frontier model suffers negative transfer from obsolete context. Earlier in-context examples keep pulling behaviour toward outdated patterns after the task has changed.
*For your build:* Layer 2 should age out or down-weight stale RAG examples, and Layer 1 should say explicitly that the latest example takes precedence over earlier ones. Layer 3 could flag outputs that match a superseded pattern.
Source: https://arxiv.org/abs/2612.16519

**[Prompting / In-Context Learning]** — Tabular-Language Predictor lets an LLM learn from labelled tabular rows by encoding them into a few input tokens, instead of serialising every row into the prompt, which quickly exceeds the context window. It makes many-example in-context learning feasible on structured data.
*For your build:* Layer 2 example banks could be stored as compact learned encodings instead of verbatim text. That would let many more examples fit per query.
Source: https://arxiv.org/html/2612.11190v1

**[AI in Education]** — Three randomised studies found that LLM-generated feedback targeting the student's specific misconception improved short-term problem-solving over correctness-only feedback. It performed about as well as teacher-written feedback (p = .824, no significant difference).
*For your build:* Layer 3's critique should name the specific misconception, not just mark right or wrong. Layer 1 can instruct the model to diagnose the misconception first. Teacher-written feedback can serve as Layer 2 exemplars. Caveat: the arXiv ID suggests this may postdate today's date, so treat the date as unverified.
Source: https://arxiv.org/html/2612.21169v1
