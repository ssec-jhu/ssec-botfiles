# code-quality

Code review skills beyond what generic review covers.

## Components

### `scientific-correctness-review` — skill

Reviews the current diff, or a PR number/branch/path target, specifically for
scientific/numerical correctness bugs that generic code review does not
target — unit mismatches, array axis/indexing errors, floating-point
comparison bugs, statistical mistakes, random-seed/reproducibility issues, and
outputs that silently changed after a refactor. Complements `/code-review`
(general bugs + cleanup) rather than replacing it — run both on
scientific-software PRs.
