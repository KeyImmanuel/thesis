# Reading note — `zampetti2021satd`

**Zampetti, F., Fucci, G., Serebrenik, A., & Di Penta, M. (2021).** *Self-admitted technical
debt practices: a comparison between industry and open-source.* Empirical Software
Engineering, 26. https://doi.org/10.1007/s10664-021-10031-3

**Proposal role:** citation **[9]** — how self-admitted technical debt (SATD) is surfaced and
managed in practice, the setting the human-baseline track emulates (code review, comments).

## Problem
SATD — annotations developers leave (typically code comments) flagging incomplete features,
maintainability problems, or not-yet-ready code — but practices differ between industry and
open-source, and this is under-characterized.

## Method
Empirical comparison of SATD practices across **industry vs. open-source** projects.

## Key findings (per scope)
- Characterizes how, when, and why developers admit technical debt, and how those practices
  diverge between industry and OSS contexts.
- Frames SATD as a developer-driven signal of debt that conventional QA (review) surfaces.

## Relevance to the thesis
Justifies the **human-baseline** track's QA setting: structured development surfaces and
manages debt through review/annotations. Contrast with the AI-assisted track, where debt is
generated faster and less self-admitted — supporting the distinct-patterns hypothesis.

## Limitations
- SATD-comment lens: captures *admitted* debt, not the unannotated structural drift this
  thesis measures directly.
- General codebases; not front-end-specific.

*Source basis: verified abstract + Crossref metadata.*
