# Reading note — `sun2026qa`

**Sun, X., Ståhl, D., Sandahl, K., & Kessler, C. (2026).** *Quality Assurance of LLM-generated
Code: Addressing Non-Functional Quality Characteristics.* arXiv:2511.10271 (also *Journal of
Systems and Software*).

**Proposal role:** citation **[4]** — argues QA for LLM-generated code must shift toward
non-functional characteristics; uses the ISO/IEC 25010 model (the thesis's instrument).

## Problem
LLM code-generation research focuses on functional correctness while neglecting non-functional
quality (security, maintainability, performance) — the attributes that drive long-term health.

## Method
Three complementary approaches: (1) literature review of **109 papers**; (2) **two industry
workshops** with multi-organizational practitioners; (3) **empirical evaluation** of
LLM-generated patches using three models, guided by the **ISO/IEC 25010** quality model.

## Key findings
- Academic literature emphasizes security, performance efficiency, and maintainability;
  **practitioners prioritize maintainability and readability**, warning that generated code
  accelerates technical-debt accumulation.
- **Prompt-based optimization** of non-functional quality is **unstable** in real settings;
  improving one quality dimension often costs another.
- A misalignment exists among academic priorities, industry needs, and model behavior →
  integrated QA mechanisms are needed in LLM code pipelines.

## Relevance to the thesis
Strongest methodological cousin: it applies ISO/IEC 25010 to LLM-generated code and validates
the proposal's core premise that QA must target non-functional/maintainability attributes.
Supports the choice of maintainability sub-characteristics as dependent variables.

## Limitations
- Patch-level (issue-fixing) evaluation, not greenfield front-end construction.
- Not presentation-layer-specific; no DOM/component-structure metrics.

*Source basis: verified abstract (arXiv) + Crossref metadata.*
