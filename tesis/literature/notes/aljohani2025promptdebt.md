# Reading note — `aljohani2025promptdebt`

**Aljohani, A., & Do, H. (2025).** *PromptDebt: A Comprehensive Study of Technical Debt Across
LLM Projects.* arXiv:2509.20497 (also Proc. EASE 2025).

**Proposal role:** citation **[2]** — the empirical basis for "Prompt Debt" / LLM-specific
technical debt across programming projects.

## Problem
LLM-integrated software accumulates a new, under-studied form of self-admitted technical debt
(SATD) tied to how models are invoked (prompts, hyperparameters, framework glue), not just
conventional code debt.

## Method
Large-scale mining of **93,142 Python files** across major LLM APIs; classify LLM-specific
SATD by source and type.

## Key findings
- **54.49%** of SATD instances stem from OpenAI integrations; **12.35%** from LangChain.
- **Prompt design is the primary source** of LLM-specific SATD (~6.61% prompt
  configuration/optimization), followed by hyperparameter tuning and framework integration.
- Instruction-based prompts (38.60%) and few-shot prompts (18.13%) are most debt-prone.

## Relevance to the thesis
Anchors the "Prompt Debt" concept the proposal leans on, and shows AI-assisted development
introduces *distinct* debt categories — supporting the hypothesis of distinct drift patterns.

## Limitations
- Python / backend-API ecosystems, **not front-end** — the gap this thesis targets.
- SATD detected from code comments; misses non-annotated structural debt (which this thesis
  measures directly via ISO/IEC 25010 metrics — see [[melo2022requirements]], [[zampetti2021satd]]).

*Source basis: verified abstract + arXiv metadata.*
