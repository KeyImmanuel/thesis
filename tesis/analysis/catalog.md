# Metric Catalog — ISO/IEC 25010 Maintainability

The measurement instrument for the thesis. Every metric is mapped to an ISO/IEC 25010
maintainability **sub-characteristic** and to the proposal's four metric groups. Both
`apps/` tracks are measured with the same tooling at the same checkpoints
(post-MVP, and after one week of stabilization).

## Sub-characteristic coverage

| ISO/IEC 25010 sub-characteristic | Covered by groups |
|----------------------------------|-------------------|
| Modularity | Component Structure, State Redundancy |
| Reusability | Component Structure |
| Analyzability | DOM Complexity, Code Quality |
| Testability | Code Quality (coverage) |

## Group 1 — DOM Complexity  (`analysis/dom/`)

| Metric | Definition | Tool | Sub-characteristic |
|--------|------------|------|--------------------|
| Max DOM depth | Deepest node nesting per page | Puppeteer | Analyzability |
| DOM node count | Average / total nodes per page | Puppeteer / Lighthouse | Analyzability |
| Branching factor | Avg. children per node | Puppeteer | Analyzability |

## Group 2 — Component Structure & Reusability  (`analysis/structure/`)

| Metric | Definition | Tool | Sub-characteristic |
|--------|------------|------|--------------------|
| Unique components | Count of distinct components | Madge / AST | Reusability |
| Duplicated component ratio | Share of near-duplicate JSX/template blocks | jscpd | Reusability |
| Component size distribution | SLOC per component | cloc / AST | Modularity |
| Cohesion proxy | Ratio of props used vs. internal state | AST | Modularity |

## Group 3 — State Management Redundancy  (`analysis/state/`)

| Metric | Definition | Tool | Sub-characteristic |
|--------|------------|------|--------------------|
| Parallel state stores | Duplicated `useState`/`useReducer` for same data | AST / ESLint rule | Modularity |
| Prop-drilling depth | Max props chain across components | AST | Modularity |
| Global vs. local state ratio | Share of global vs. local state usage | AST | Modularity |

## Group 4 — Code Quality & Maintainability  (`analysis/quality/`)

| Metric | Definition | Tool | Sub-characteristic |
|--------|------------|------|--------------------|
| Cyclomatic complexity | Per component | SonarQube / ESLint | Analyzability |
| Duplicated-code % | SLOC duplicate percentage | jscpd / Sonar | Analyzability |
| Linter violations | Architectural custom-rule hits | ESLint | Analyzability |
| Test coverage | Unit / React Testing Library | Vitest/Jest + coverage | Testability |
| Bundle size | Per page + initial-load cost | Lighthouse / bundler stats | Analyzability |

## Analysis pipeline

1. Confirm both tracks reach **functional parity** against `spec/`.
2. Run all four analyzer groups at each checkpoint; write raw outputs to `results/raw/`.
3. Aggregate to per-metric tables in `results/tables/`.
4. Statistics (`scripts/`): Shapiro–Wilk → t-test or Mann–Whitney U; Bonferroni / ANOVA /
   Kruskal–Wallis for multiple comparisons; report p-values, CIs, effect sizes (Cohen's *d* / *r*).
5. Blind expert review validates proxy-metric construct validity.
