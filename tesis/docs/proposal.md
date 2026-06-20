# Thesis Proposal — Master of Informatics

**Research Project Title:** Code Structure Drift in AI-Assisted Front-End Development:
A Comparative Analysis of Technical Debt

| Field | Value |
|-------|-------|
| Submitted by | Key Immanuel |
| Student ID | 203012510039 |
| Concentration | Software Engineering |
| E-mail | keyimmanuelki@student.telkomuniversity.ac.id |
| Supervisor (I) | Dana Sulistyo Kusumo, ST, MT, Ph.D. |
| Supervisor (II) | — |
| Submitted Date | — |

> Source of truth converted from `Pengajuan Proposal Thesis V2 - Key Immanuel.docx`.
> All citations `[1]`–`[12]` are resolved; PDFs are archived in `literature/papers/`
> (see `INDEX.md` and `literature/bibliography/references.bib`).
> **Revision v2** (2026-06-20): title changed per supervisor feedback (architectural → code structure drift);
> stale SRS/backend paragraph removed; crossover experiment design adopted; longitudinal
> measurement axis added.
> **Revision v3** (2026-06-20): small-N scope reframing; terminology sweep; DOM construct
> justified; scope boundaries added.

## Topic Summary

Modern software engineering faces a constant conflict between rapid feature velocity and
long-term code quality, accelerated by the emergence of "Vibe Coding" — the iterative use of
Large Language Models (LLMs) for code generation. While this practice speeds up product
development, recent studies indicate that AI-assisted programming can actually decrease
developer productivity by increasing the maintenance burden and accumulating technical debt
[1]. Comprehensive analyses have identified widespread "Prompt Debt" across various
programming languages, highlighting that practitioners require specific guidelines to
maintain development flow without incurring unsustainable technical debt [2][3]. To ensure
long-term software health, quality assurance methodologies for LLM-generated code must shift
their focus toward non-functional characteristics [4][12].

However, a critical review of existing studies reveals a distinct gap: the majority of
evaluations on AI-generated code are heavily skewed toward backend logic or general security
vulnerabilities [5]. They lack empirical, hands-on analysis regarding the specific
degradation of front-end code structure, where balancing velocity with debt reduction remains
a primary challenge for legacy and modern systems alike [6].

This research directly responds to these shortcomings by shifting the evaluation focus to the
presentation layer. It provides a hands-on, longitudinal comparative empirical analysis
examining how code structure drift accumulates over successive feature additions, specifically
its impact on DOM complexity, state management redundancy, and component structure. By
evaluating AI-generated code against structured human-developed baselines using ISO/IEC 25010
maintainability standards, this study aims to characterize patterns of "AI-generated code
structure debt" and deliver a structured mitigation framework for sustainable Vibe Coding
practices (delivered as a practitioner-oriented proposal; validation is out of scope for
this study).

## Background

Modern software engineering faces a constant conflict between rapid feature delivery and
long-term code quality, leading to the accumulation of "Technical Debt," a concept that links
design shortcuts to delayed future costs [7], and which the literature has increasingly sought
to identify and measure systematically [8]. This issue is increasingly critical in front-end
development, which sits directly on top of browser behavior and accessibility requirements.
Recent studies indicate that AI-assisted programming can actually decrease the productivity
of experienced developers by increasing the maintenance burden and technical debt [1]. The
emergence of "Vibe Coding" — the iterative use of LLMs for code generation — has accelerated
product development for Minimum Viable Products (MVPs), yet it has also introduced widespread
"Prompt Debt" across various programming languages [2]. Consequently, practitioners of Vibe
Coding require specific guidelines to maintain flow while avoiding unsustainable technical
debt [3].

While this speed offers advantages, it often triggers a substantial code structure drift —
a progressive degradation of code readability and structural integrity over successive feature
additions — which may alter the trajectory of technical debt if not managed by strict Quality
Assurance focusing on non-functional characteristics [4]. Current research gaps show a bias
toward backend systems and security vulnerabilities [5], often relying on theoretical
benchmarks rather than real-world product evaluations. In the front-end domain, balancing
feature velocity with debt reduction remains a primary challenge for legacy and modern systems
alike [6].

This research addresses these deficiencies by performing a hands-on, longitudinal evaluation
of presentation-layer code structure drift. In this domain, front-end code structure extends
beyond visual design; its integrity is crucial, as code-level debt frequently manifests
through brittle component composition, inconsistent state management, and bloated module
structure. Specifically, this study examines how code structure drift accumulates across
feature iterations, measuring its impact on DOM complexity, state management redundancy, and
component structure. By comparing AI-generated code against structured human-developed
baselines and measuring them using ISO/IEC 25010 maintainability standards, this study aims
to characterize "AI-generated code structure debt" and provide a mitigation framework for
sustainable Vibe Coding practices.

### Problem Identification

1. How does the rate and pattern of code structure drift in front-end codebases generated
   through AI-assisted development compare to that observed in codebases developed under
   conventional structured quality standards?
2. What are the dominant forms of front-end code structure drift resulting from AI-assisted
   coding practices, and how do they impact long-term maintainability?

## Objective and Hypotheses

Drawing from the identified literature gaps concerning front-end code degradation, this study
seeks to systematically address the maintenance burden introduced by AI-assisted programming.

**Objectives:**

1. To longitudinally measure and compare the rate and pattern of code structure drift between
   AI-assisted front-end codebases and human-developed baselines, capturing structural metrics
   at each feature-addition checkpoint under a crossover experiment design.
2. To identify and categorize the dominant forms of front-end code structure drift
   (specifically DOM complexity, state management redundancy, and component structure)
   resulting from AI-assisted coding practices.
3. To develop an empirical evaluation metric catalog and a structured mitigation framework to
   help development teams manage front-end code structure drift and maintain long-term software
   quality. *(Scope boundary: the mitigation framework is delivered as an evidence-grounded
   practitioner proposal based on observed drift patterns; its effectiveness is not empirically
   validated within this study — validation is left as future work.)*

**Hypothesis:** Practices of AI-assisted coding ("Vibe Coding") in front-end development
produce a higher rate of code structure drift and characteristically distinct patterns of
technical-debt accumulation compared to conventional structured development methodologies,
observable through longitudinal metric trajectories captured across successive feature
additions in a controlled comparative case study.

**Concept & Method Justification:** Front-end code structure debt heavily impacts client-side
performance and browser behavior. Quality assurance for LLM-generated code must shift toward
non-functional characteristics to remain sustainable. By utilizing the ISO/IEC 25010 standard,
abstract code structure drift is translated into sharp, measurable sub-characteristics —
specifically modularity, reusability, and analyzability — allowing for a precise, objective
measurement of DOM complexity and component-level structural degradation over time.

### Distinctions from Previous Approaches

**Previous methods and concepts:** Prior research and evaluations on AI-assisted code quality
have been heavily skewed toward backend logic, algorithmic efficiency, or general security
vulnerabilities. These approaches primarily relied on theoretical, static benchmarks that
failed to account for the unique maintenance burdens of client-side systems.

**Proposed method and concept:** This study shifts the paradigm by conducting a specialized,
longitudinal presentation-layer evaluation that tracks code structure drift across feature
iterations, not merely at a single endpoint. Unlike previous studies that only identify
general "Prompt Debt" or broad front-end challenges, this research introduces a hands-on
crossover empirical comparison against a controlled, structured human baseline — where the
same developers build both tracks on different apps, eliminating developer-identity confounds.
Furthermore, it moves beyond mere problem identification by actively delivering a practical
mitigation framework tailored to govern long-term software health in AI-assisted front-end
pipelines.

## Research Method

The study is a **longitudinal crossover experiment**. The development process (structured
human-developed track vs. AI-assisted "Vibe Coding" track) is the only independent variable.
The dependent variables are ISO/IEC 25010 maintainability metrics capturing code structure
drift (DOM complexity, component structure, state-management redundancy, and code quality),
measured at every feature-addition checkpoint to reveal the *trajectory* of drift, not only
its endpoint. The crossover design — where each developer completes both tracks on different
applications in counterbalanced order — controls for developer-skill confounds that would
undermine a between-subjects design. The functional specification, target app scope, and
front-end technology stack (React + TypeScript) are kept identical across both tracks.

### 1. Reference tracing

A systematic literature review establishes the theoretical foundation, tracing recent studies
from reputable databases (IEEE Xplore, ACM Digital Library, Scopus) focusing on:

- The emergence of "Vibe Coding," LLMs in software engineering, and the concept of "Prompt Debt."
- Front-end architectural patterns, state-management paradigms, and presentation-layer technical debt.
- Software quality-assurance frameworks, specifically the ISO/IEC 25010 standard for maintainability.

### 2. Requirement identification

Metric mapping aligned with ISO/IEC 25010, focusing on four sub-characteristics — Modularity,
Reusability, Analyzability, and Testability [10][11]. (Full instrument: `analysis/catalog.md`.)

- **DOM Complexity (secondary / output proxy):** maximum DOM depth per page; average/total
  DOM node count per page; average branching factor (children per node).
  *Rationale for inclusion:* DOM complexity is a rendered artifact rather than raw source
  structure; however, in React it directly mirrors source-level structural choices — component
  nesting depth and conditional rendering in JSX translate 1:1 into DOM depth and node
  count. It is therefore treated as a **secondary proxy metric** that corroborates the
  primary source-code metrics below, not as an independent source-structure measure.
- **Component Structure & Reusability:** number of unique components; duplicated component
  ratio (similar JSX/templating blocks); component size distribution (SLOC per component);
  component cohesion proxy (ratio of props used vs. internal state).
- **State Management Redundancy:** number of duplicated/parallel state stores (e.g., excessive
  `useState`/`useReducer` for the same data); prop-drilling depth (max props chain across
  components); ratio of global vs. local state usage.
- **Code Quality & Maintainability:** cyclomatic complexity per component; duplicated-code
  percentage (SLOC duplicate %); linter rule violations (structural code-quality rules); test
  coverage (Unit/RTL); bundle size per page and initial-load cost.

### 3. Design process

A **longitudinal crossover experiment** with two development tracks operating on identical
functional specifications. A mixed-methods approach combines quantitative static analysis
(drift trajectories over feature iterations) with qualitative expert code review.

- **Target applications:** two medium-scale applications in the same domain — an Admin
  Dashboard (App 1) and a Data Listing/Detail Page (App 2) — to enable the crossover
  assignment and ensure generalizability.
- **Functional specifications:** ~8–12 features added incrementally, including mock
  authentication, CRUD list/detail views, filters, modal forms, table with pagination, and
  simple charts. Features are added in the same order in both tracks to align measurement
  checkpoints.
- **Crossover assignment (counterbalanced):**

  | Developer | App 1 | App 2 |
  |-----------|-------|-------|
  | Developer A | Human Baseline | AI-Assisted |
  | Developer B | AI-Assisted | Human Baseline |

  This ensures each developer contributes to both conditions, removing developer-skill
  as a confound. Order effects (carryover/learning) are managed by counterbalancing and
  using a different app per condition.

- **Track definitions:**
  - *Human Baseline:* experienced front-end developer (React + TypeScript) following
    industry standards, style guides, and code reviews — the setting in which self-admitted
    technical debt is conventionally surfaced and managed [9]; independent refactoring permitted.
  - *AI-Assisted:* same developer (different app) applying Vibe Coding using a pinned LLM
    version (model ID, date, and settings recorded); all prompts, responses, and manual
    modifications logged in the structured prompt diary.

### 4. Implementation process

- **Tooling:**
  - Static analysis: SonarQube, ESLint (custom rules), TypeScript compiler.
  - DOM & bundle: Puppeteer (DOM serializer), Google Lighthouse.
  - Dependency graph: Madge (import-graph analysis).
  - Duplication detection: jscpd / Sonar duplication engine.
  - Tracking: structured prompt diary (JSON/CSV logs for the AI track); separate Git versioning
    per track.
- **AI process standardization:** standard prompt templates across sessions; maximum of 3
  iterative prompt-response cycles per feature (unless blocked); developers may adjust
  AI-generated code but must log manual time and refactoring steps. *(Ecological-validity
  note: real-world Vibe Coding is open-ended and may use more prompt cycles; the 3-cycle
  cap is a controlled operationalization that trades ecological fidelity for reproducibility.
  This trade-off is acknowledged as a limitation.)*
- **Replication & parity:** crossover design with 2 developers × 2 apps (see §3 above).
  Both tracks implement the same feature set in the same order. Functional parity is verified
  after each feature addition before the corresponding measurement checkpoint is recorded.
- **LLM reproducibility:** model identifier, version date, temperature, and system prompt are
  pinned and recorded at the start of the AI-assisted track; any mid-experiment model change
  is logged as a study event.

### 5. Experiment design and plan (data collection)

- **Experimental controls:** developer-skill confound controlled via crossover assignment
  (same developers, both conditions); framework fixed to React + TypeScript for reproducibility;
  feature-addition order identical across tracks.
- **Unit of analysis:** one **(developer × app × feature-checkpoint)** observation tuple.
  Treating each checkpoint as an independent observation (rather than each app) enables
  trajectory modeling while correctly accounting for repeated measures.
- **Data-collection checkpoints:** metrics are captured **after every feature addition**
  (longitudinal, ~8–12 checkpoints per track), providing a drift trajectory rather than a
  single endpoint snapshot. A final measurement is also taken after a one-week
  stabilization period post-completion.
- **Archiving:** full archiving of repositories, per-checkpoint commit tags, and prompt logs;
  automated execution of analyzer tools at each checkpoint to record raw metric outputs in
  `results/raw/`.

**Threats to validity & mitigation:**

| Threat | Type | Mitigation |
|--------|------|------------|
| Developer skill variation | Internal | Crossover design — same developers serve both conditions; counterbalanced order |
| Carryover / learning effect | Internal | Different app per condition; counterbalanced order; washout gap between tracks |
| LLM non-determinism | Internal | Pin model ID, version date, temperature; log all sessions; report variance across sessions |
| Framework generalizability | External | Most popular stack (React + TypeScript); document technical assumptions |
| Proxy-metric validity | Construct | Multiple metrics per ISO/IEC 25010 sub-characteristic; inter-rater reliability (Cohen's κ) for blind expert review |

### 6. Analysis / Evaluation method

> **Small-N design scope:** with two developers in a crossover arrangement, this study
> constitutes a **small-N longitudinal comparative case study**. Drift trajectories,
> descriptive statistics, and effect sizes are the primary evidence; paired significance
> tests on slopes serve as *exploratory* triangulation, not confirmatory inference at
> conventional α levels. Confirmatory replication across a larger developer pool (≥5 per
> level for reliable LMM random-effect estimation) is registered as explicit future work.

- **Primary analysis — drift trajectory:** plot per-metric values across feature checkpoints
  for both tracks; compute the **slope** of each metric's drift curve as the primary
  summary statistic (rate of code structure drift). Visual trajectory comparison is the
  main instrument; slope differences and effect sizes are the primary quantitative evidence.
- **Preprocessing:** data-normality testing via the Shapiro–Wilk test per metric.
- **Exploratory significance testing:** paired t-test on slopes (one pair per developer,
  n = 2); or Wilcoxon signed-rank if normality fails. Results are reported with full
  confidence intervals and flagged as exploratory. Bonferroni correction applied across the
  pre-registered primary metrics (≤3) to bound false-positive risk even at this scale.
- **Effect sizes and reporting:** Cohen's *d* (paired) or *r*; confidence intervals on
  slope differences; qualitative expert code review reported with Cohen's κ (inter-rater
  reliability).
- **Pre-registration:** primary metrics, hypotheses, and analysis plan will be locked on
  OSF prior to data collection to guard against confirmation bias and to register the
  larger-N replication intent.

## References

All citations are resolved; PDFs are archived in `literature/papers/` (see `INDEX.md`).
`[7]`–`[12]` are the supporting Scopus-indexed sources added in revision v2.

1. Xu, F., Medappa, P. K., Tunc, M. M., Vroegindeweij, M., & Fransoo, J. C. (2025).
   *AI-Assisted Programming Decreases the Productivity of Experienced Developers by Increasing
   the Technical Debt and Maintenance Burden.* arXiv:2510.10165.
2. Aljohani, A., & Do, H. (2025). *PromptDebt: A Comprehensive Study of Technical Debt Across
   LLM Projects.* arXiv:2509.20497. (Also Proc. EASE 2025.)
3. Waseem, M., Ahmad, A., Kemell, K.-K., Rasku, J., Lahti, S., Mäkelä, K., & Abrahamsson, P.
   (2025). *Vibe Coding in Practice: Flow, Technical Debt, and Guidelines for Sustainable Use.*
   arXiv:2512.11922.
4. Sun, X., Ståhl, D., Sandahl, K., & Kessler, C. (2026). *Quality Assurance of LLM-generated
   Code: Addressing Non-Functional Quality Characteristics.* arXiv:2511.10271. (Also *Journal
   of Systems and Software.*)
5. Krasniqi, R., Xu, H., & Vieira, M. (2025). SE Perspective on LLMs: Biases in Code
   Generation, Code Interpretability, and Code Security Risks. *ACM Computing Surveys.*
   https://doi.org/10.1145/3774324
6. Singireddy, M. (2026). Balancing Technical Debt Reduction and Feature Velocity in Legacy
   Front-End Systems. *International Journal of Emerging Trends in Computer Science and
   Information Technology, 7*(1). https://doi.org/10.63282/3050-9246.IJETCSIT-V7I1P142
7. Biazotto, J., Feitosa, D., Avgeriou, P., & Nakagawa, E. Y. (2025). Understanding
   practitioners' reasoning and requirements for efficient tool support in technical debt
   management. *Empirical Software Engineering, 30.*
   https://doi.org/10.1007/s10664-025-10691-5
8. Melo, A., Fagundes, R., Lenarduzzi, V., & Santos, W. B. (2022). Identification and
   measurement of Requirements Technical Debt in software development: A systematic literature
   review. *Journal of Systems and Software, 194*, 111483.
   https://doi.org/10.1016/j.jss.2022.111483
9. Zampetti, F., Fucci, G., Serebrenik, A., & Di Penta, M. (2021). Self-admitted technical
   debt practices: a comparison between industry and open-source. *Empirical Software
   Engineering, 26.* https://doi.org/10.1007/s10664-021-10031-3
10. Cordeiro, A., Silva, B., & OliveiraJr, E. (2022). Maintainability Metrics for PLA
    Evaluation Based on ISO/IEC 25010. In *UML-Based Software Product Line Engineering with
    SMarty.* Springer. https://doi.org/10.1007/978-3-031-18556-4_9
11. Rojas, H., Renteria, R., Martinez Duran, V., Tomaylla Gutiérrez, Y., Ibarra-Cabrera, M. J.,
    & Aminuddin, A. (2025). Mapping the Evolution and Future Directions of ISO/IEC 25010:
    A Bibliometric and Thematic Analysis. *Engineering, Technology & Applied Science Research,
    15*(5), 27530–27541. https://doi.org/10.48084/etasr.11772
12. Patcas, T., & Motogna, S. (2026). An evaluation study of large language models for
    addressing code quality issues. *Empirical Software Engineering.*
    https://doi.org/10.1007/s10664-026-10858-8

## Timetable / Schedule

| Activity | 1 | 2 | 3 | 4 | 5 | 6 |
|----------|---|---|---|---|---|---|
| Reference tracing | ● | ● | | | | |
| Requirement identification | | ● | ● | | | |
| Design process | | | ● | ● | | |
| Implementation process | | | | ● | ● | |
| Experiment design and plan | | | | | ● | ● |
| Analysis / Evaluation | | | | | | ● |

## Supervisor Comments

- **Supervisor (I):** _(comments about the title; comments about the research method)_ — Sign / Date:
- **Supervisor (II):** _(comments about the title; comments about the research method)_ — Sign / Date:
