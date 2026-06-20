# CLAUDE.md

Guidance for Claude when working in this repository.

## Project

This is the baseline repository and reference library for Key Immanuel's thesis on
**architectural drift and technical debt in AI-assisted front-end development** — how the
iterative use of LLMs for code generation ("Vibe Coding") affects the structural integrity
and long-term maintainability of presentation-layer code, compared against human-developed
baselines built under structured quality standards.

The work sits at the intersection of three threads:
1. **AI-assisted code quality** — the core focus: how LLM-generated front-end code
   accumulates technical debt versus human-developed code.
2. **Front-end architecture** — DOM complexity, component composition/reusability, and
   state-management patterns as the locus of "presentation-layer" debt.
3. **Software quality measurement** — the ISO/IEC 25010 maintainability standard as the
   instrument that turns abstract "architectural drift" into measurable sub-characteristics.

## Approved proposal (baseline)

The approved proposal is the source of truth for scope. Full text:
[`docs/proposal.md`](docs/proposal.md).

**Title:** *Code Structure Drift in AI-Assisted Front-End Development: A Comparative
Analysis of Technical Debt.*

*(Revised per supervisor feedback, 2026-06-20: "Architectural Drift" → "Code Structure Drift"
to better reflect the study's focus on code-level structural degradation rather than
higher-level architecture.)*

**Core idea:** Hold the functional specification fixed and vary only the *development
process* — a structured human-developed track versus an AI-assisted "Vibe Coding" track —
then longitudinally measure code structure drift across successive feature additions using a
crossover experiment design, and weigh feature velocity against the drift rate incurred.

**Problem identification:**
1. How does the *rate and pattern* of code structure drift in front-end codebases generated
   through AI-assisted development compare to that in codebases developed under conventional
   structured quality standards?
2. What are the dominant forms of front-end code structure drift from AI-assisted coding,
   and how do they impact long-term maintainability?

**Hypothesis:** AI-assisted front-end coding leads to a significantly higher rate of code
structure drift and distinct patterns of technical-debt accumulation compared to conventional
structured development.

**Objectives:** (1) longitudinally measure and compare the rate/pattern of code structure
drift between the two tracks (crossover design, per-feature checkpoints); (2) identify and
categorize dominant drift patterns (DOM complexity, state redundancy, component structure);
(3) deliver an empirical metric catalog and a structured mitigation framework for sustainable
Vibe Coding.

**Independent variable:** development process (human-baseline vs AI-assisted).
**Dependent variables:** the ISO/IEC 25010 maintainability metrics in
[`analysis/catalog.md`](analysis/catalog.md).
**Controlled:** functional spec ([`spec/`](spec/README.md)), framework (React + TypeScript),
target app scope, developer-skill screening.

> **Note on stale text:** one sentence in the proposal's Research Method still references the
> author's *earlier* topic ("Standard SRS vs. SDD-based SRS", "backend security quality",
> "CWE/OWASP"). That is not part of this thesis — treat the front-end technical-debt framing
> above as authoritative and flag the leftover if editing `docs/proposal.md`.

## Repository layout

```
literature/
  papers/          Source PDFs, named Author-Year-Title.pdf. See INDEX.md.
  notes/           Per-paper reading notes (one markdown file per paper).
  bibliography/    references.bib — BibTeX, keys are AuthorYearKeyword.
spec/              Shared functional specification both tracks build to (the controlled input).
apps/
  human-baseline/  Human-developed track (React + TypeScript, structured QA, code review).
  ai-assisted/     AI-assisted "Vibe Coding" track (prompt-driven, fully logged).
analysis/
  catalog.md       ISO/IEC 25010 metric catalog (the measurement instrument).
  dom/             DOM-complexity extraction (Puppeteer serializer, Lighthouse).
  structure/       Component structure & reusability (Madge, jscpd, SLOC).
  state/           State-management redundancy analysis.
  quality/         Cyclomatic complexity, duplication, ESLint custom rules, coverage.
experiments/
  configs/         Experiment/run configs, pinned tool versions.
  prompt-diary/    Standard prompt templates + structured prompt logs (AI track).
results/
  raw/             Raw analyzer outputs (gitignored).
  tables/          Aggregated metric tables.
  figures/         Plots and figures.
docs/              Thesis chapters, outlines, design notes.
scripts/           Utility scripts (data prep, conversion, plotting, statistics).
```

## Conventions

- **Paper filenames:** `Author-Year-Title.pdf` (first author surname, year, hyphenated
  short title). When adding a paper, also add a row to `literature/papers/INDEX.md`
  and an entry to `literature/bibliography/references.bib` with key `AuthorYearKeyword`.
- **Citations:** reference papers by their BibTeX key (e.g., `becker2025productivity`) in
  notes and docs so they stay linkable to the library.
- **Reading notes:** one file per paper in `literature/notes/`, named after the cite key.
  Capture: problem, method, key findings, relevance to the thesis, and limitations.
- **Metric taxonomy:** classify every metric under its ISO/IEC 25010 maintainability
  sub-characteristic (Modularity, Reusability, Analyzability, Testability) for consistency
  with `analysis/catalog.md`.
- **Two tracks, identical scope:** never measure until both `apps/` tracks reach functional
  parity against `spec/`. Keep tracks in separate version histories.

## How to help

- When asked to summarize or compare papers, read the PDFs in `literature/papers/`
  and ground claims in the text; cite by BibTeX key.
- When adding a new paper, perform the full intake: copy + rename the PDF, update
  `INDEX.md`, add the `.bib` entry, and offer to draft a reading note.
- Keep prose evidence-based; this is academic work, so avoid overclaiming and
  distinguish what a paper demonstrates from what it speculates.
- For experiment code, favor reproducibility: pin tool versions in `experiments/configs/`,
  keep the functional spec and prompt templates versioned, and record raw metric outputs.
- Respect the controlled design: the only thing that varies between tracks is the
  development process. Flag anything that would confound that (different features, stack,
  or scope between tracks).

## Paper library

See `literature/papers/INDEX.md` for the current set. The proposal cites six sources
([1]–[6]) that still need to be resolved to actual references — these are tracked as
`TODO` placeholders in `references.bib` and `INDEX.md` until the PDFs are added.
