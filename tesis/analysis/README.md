# Analysis — metric extraction

Code that turns each `apps/` track into the metrics defined in
[`catalog.md`](catalog.md). Run the same tooling against both tracks at each checkpoint;
write raw outputs to `results/raw/`.

| Folder | Group | Primary tools |
|--------|-------|---------------|
| `dom/` | DOM Complexity | Puppeteer DOM serializer, Lighthouse |
| `structure/` | Component Structure & Reusability | Madge, jscpd, cloc/AST |
| `state/` | State-Management Redundancy | AST passes, custom ESLint rules |
| `quality/` | Code Quality & Maintainability | SonarQube, ESLint, jscpd, coverage |

Keep tool versions pinned in `experiments/configs/` so runs are reproducible.
