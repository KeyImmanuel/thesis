# Reading note — `xu2025productivity`

**Xu, Medappa, Tunc, Vroegindeweij, Fransoo (2025).** *AI-Assisted Programming Decreases the
Productivity of Experienced Developers by Increasing the Technical Debt and Maintenance
Burden.* arXiv:2510.10165. Also presented at WITS 2025, CIST 2025, SCECR 2025.

**Proposal role:** citation **[1]** — empirical evidence that AI-assisted programming can
*decrease* productivity for experienced developers by raising the maintenance/rework burden
and technical debt.

## Problem
Prior work shows GenAI (e.g., GitHub Copilot) increases developer productivity but is unclear
on the *quality* of the code produced and the cost of maintaining it. If quality declines as
volume grows, technical debt accumulates and experienced developers absorb the rework.

## Method
Observational analysis of developer activity in Open Source Software (OSS) projects before vs.
after the introduction of GitHub Copilot. Distinguishes **core (experienced)** from
**peripheral (less-experienced)** developers. Technical debt / maintenance burden is
operationalized as code requiring additional rework to meet repository standards, plus the
review load shifted onto core developers.

## Key findings
- Productivity does increase overall — but the gain is driven mainly by **peripheral**
  developers.
- Code written after AI adoption needs **more rework** to satisfy repository standards →
  signal of rising technical debt.
- The rework burden lands on **core** developers: they review **6.5% more code** yet show a
  **19% drop** in their own original-code productivity.
- Headline tension: short-term productivity gains can mask a growing maintenance burden on a
  shrinking pool of experts.

## Relevance to the thesis
Directly motivates the thesis premise — AI-assisted coding shifts cost from generation to
maintenance, and the burden concentrates on experienced developers. Supports framing
"AI-generated legacy code" and the velocity-vs-debt trade-off. Note: this study is on **OSS
backend/general** activity, not the **presentation layer** — which is precisely the gap
([5]/[6]) this thesis targets. Useful as the strongest "AI raises debt" anchor, but its
technical-debt proxy (rework-to-standard) differs from this thesis's ISO/IEC 25010 structural
metrics, so cite for *motivation*, not for *method*.

## Limitations
- Observational (pre/post Copilot), not a controlled experiment — confounds possible.
- "Technical debt" is proxied by rework/review volume, not direct code-quality measurement.
- General OSS contribution activity; no front-end-specific or DOM/component-level analysis.
