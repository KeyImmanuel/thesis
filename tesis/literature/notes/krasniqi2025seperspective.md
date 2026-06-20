# Reading note — `krasniqi2025seperspective`

**Krasniqi, R., Xu, H., & Vieira, M. (2025).** *SE Perspective on LLMs: Biases in Code
Generation, Code Interpretability, and Code Security Risks.* ACM Computing Surveys.
https://doi.org/10.1145/3774324

**Proposal role:** citation **[5]** — supports the gap claim that evaluation of AI-generated
code is skewed toward code generation, interpretability, and security concerns.

## Problem
A software-engineering survey of how LLMs behave across three high-stakes axes — code
generation bias, code interpretability, and code security risks.

## Method
Survey / structured literature synthesis (ACM Computing Surveys), consolidating the state of
the art across the three themes.

## Key findings (per title/scope)
- Maps biases that surface when LLMs generate code, the interpretability challenges of that
  code, and the security risks it carries.
- Frames the evaluation landscape as concentrated on generation correctness and security —
  the bias this thesis cites as the gap motivating a presentation-layer, structural focus.

## Relevance to the thesis
Evidence for Problem-Identification framing: prior AI-code evaluation over-indexes on
generation/security, leaving front-end *structural* maintainability under-examined.

## Limitations
- Survey, not primary empirical measurement.
- Backend/general code and security emphasis; no front-end structural metrics.

> ⚠️ *Source basis: title + venue/Crossref metadata only — the full abstract was not
> retrievable (publisher access wall). Verify the specific findings against the PDF in
> `literature/papers/` before quoting.*
