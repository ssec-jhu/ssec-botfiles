---
name: scientific-correctness-review
description: 'Review the current diff, or a PR number/branch/path target, specifically for scientific/numerical correctness bugs that generic code review does not target — unit mismatches, array axis/indexing errors, floating-point comparison bugs, statistical mistakes, random-seed/reproducibility issues, and outputs that silently changed after a refactor. Complements /code-review (general bugs + cleanup) rather than replacing it — run both on scientific-software PRs. Trigger phrases: "review for scientific correctness", "check numerical correctness", "did this refactor change the output", "review this science code".'
---

# Scientific correctness review

Generic code review (`/code-review`) catches bugs, dead code, and inefficiency, but it has
no reason to notice that a `std()` call is missing `ddof=1`, that an array got transposed, or
that a "pure refactor" quietly changed a computed result. This skill exists for exactly that
gap. Run it alongside `/code-review` on scientific-software PRs, not instead of it.

## Scope

1. Default target: the current diff (`git diff`, staged + unstaged). If the user names a PR
   number, branch, or path, review that instead.
2. Skip files/hunks that don't touch numeric or scientific logic (pure docs, CI config,
   formatting-only changes) — unless the change also touches test fixtures or expected
   values, in which case check whether the expected values still match what the code
   actually produces.
3. If the diff is a refactor (rename, vectorize, restructure) with no intended behavior
   change, explicitly verify old vs. new are mathematically equivalent — this is the single
   highest-value check this skill provides.

## What to look for

- **Units & physical quantities** — mixed units in one expression (seconds vs. ms, radians
  vs. degrees, bp vs. kb), an unexplained conversion constant, a value crossing a function
  boundary without its unit being obvious from the name/type/docstring.
- **Array/tensor indexing & axis handling** — off-by-one slicing, wrong `axis=`/`dim=`
  argument, dimension order assumptions (row- vs. column-major, broadcast shape mismatches),
  0- vs. 1-indexed coordinates (common in genomic/astronomical/image data), inclusive vs.
  exclusive range boundaries.
- **Floating-point comparisons** — `==`/`!=` on floats, missing or wrong tolerance in
  `np.isclose`/`math.isclose`/`pytest.approx`, summation order affecting reproducibility,
  catastrophic cancellation in a subtraction of near-equal large values.
- **Statistical correctness** — sample vs. population variance/std (`ddof`), biased vs.
  unbiased estimators, mean-of-means vs. pooled mean over unequal group sizes, NaN/missing
  values silently dropped or silently propagated where the two produce different answers,
  train/test leakage, double-counting in joins/merges.
- **Randomness & reproducibility** — unseeded RNG where determinism is claimed or tested,
  a seed reused across calls that should be independent, shuffle/split ordering that changes
  results run-to-run.
- **Refactor drift** — vectorized rewrite vs. original loop: same answer on empty input,
  single-element input, all-NaN input, and normal input? Formula in code vs. formula in a
  docstring/comment/paper reference: do they still match after the edit?
- **External data/library assumptions** — an external API's coordinate convention or units
  assumed but not verified (e.g., is this API 0- or 1-based?), a pinned scientific library
  version bump that's known to change numeric output (e.g., a solver's default tolerance).

## Reporting

- Every finding needs a concrete failure scenario: specific input/state that produces a wrong
  number or silently different behavior — not "this could theoretically be wrong."
- If you can see a discrepancy against a stated spec/formula/comment but can't tell what the
  author actually intended, still report it — say what the code does, what the reference
  says, and let the author confirm which is right. Don't silently assume the code is correct.
- Report via the `ReportFindings` tool, most-severe first. Use categories like `units`,
  `indexing`, `floating-point`, `statistics`, `reproducibility`, or `refactor-drift`.
- This skill only reviews — it does not auto-fix. Numeric/algorithmic fixes should be a
  decision the author makes explicitly, not an automated edit.
