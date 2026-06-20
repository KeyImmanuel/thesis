# Reading note — `patcas2026llm`

**Patcas, T., & Motogna, S. (2026).** *An evaluation study of large language models for
addressing code quality issues.* Empirical Software Engineering.
https://doi.org/10.1007/s10664-026-10858-8

**Proposal role:** citation **[12]** — LLMs assessed against code-quality issues, tying the
non-functional-QA argument to static-analysis tooling (SonarQube) that this thesis also uses.

## Problem
LLMs can write code, but can they *fix* code-quality issues flagged by static analysis, and
how reliably across models?

## Method
Empirical evaluation of LLMs automatically resolving **SonarQube-identified** code-quality
issues; compares **six models** (GPT-4o, Gemini 2.0 Flash, Claude 3 Opus, Mistral Large,
Grok 3, DeepSeek V3).

## Key findings (per scope)
- High correctness for certain issue classes (e.g., Null Dereference, Resource Leak); most
  generated fixes are syntactically correct.
- Performance varies by issue type and model — quality outcomes are not uniform.

## Relevance to the thesis
Reinforces the non-functional-QA framing and connects to the thesis toolchain: SonarQube is
one of the planned analyzers (`analysis/quality/`). Useful evidence that LLM/code-quality
interaction is measurable with static analysis — but note this paper measures *fixing*, while
the thesis measures *drift from generation*.

## Limitations
- Issue-fixing task, not greenfield generation or front-end construction.
- No DOM/component-structure or longitudinal drift dimension.

*Source basis: verified abstract (search) + Crossref metadata.*
