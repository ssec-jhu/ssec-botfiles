---
allowed-tools: Bash(git *), Bash(gh *), Bash(ls *), Bash(cat *), Bash(find *), Read, Grep, Glob, Edit, Write, AskUserQuestion
description: Set up DIY code coverage (Codecov replacement) in this repo using off-the-shelf GitHub Actions, plus the GitHub rulesets that make the write-back steps safe
argument-hint: "[steps] e.g. 'artifact patch total badge' — defaults to asking"
---

## Context

- Current directory: !`pwd`
- Current branch: !`git branch --show-current 2>/dev/null`
- Default branch: !`git symbolic-ref --quiet --short refs/remotes/origin/HEAD 2>/dev/null | sed 's@^origin/@@' || echo main`
- Git remote: !`git remote -v 2>/dev/null | head -1`
- Existing workflows: !`ls -1 .github/workflows/ 2>/dev/null || echo "none"`
- Test config hints: !`ls -1 pyproject.toml setup.cfg pytest.ini tox.ini package.json vitest.config.* jest.config.* go.mod pom.xml build.gradle* Gemfile *.csproj 2>/dev/null || echo "none detected"`
- README present: !`ls -1 README.md 2>/dev/null || echo "no README.md"`

## What this command does

Reproduce the Codecov features a repo actually uses with discrete, language-agnostic GitHub Actions that keep coverage reports inside GitHub — then wire up the GitHub **rulesets** that make any write-back step (badge commit, README PR) safe. The replacement actions consume **Cobertura XML**, which every major test runner can emit; only the test-running step differs by stack.

Adopt **incrementally** — each step is optional, reversible, and the repo can stop at any point and still keep useful signal.

| # | Step | Effort | Why |
| --- | --- | --- | --- |
| 1 | Emit `coverage.xml` in the test job | Trivial | Prerequisite for everything else |
| 2 | Archive the report as an artifact | Trivial | Download any past run's coverage |
| 3 | Patch / diff-coverage gate on PRs | Low | **Most valuable** — stops coverage drifting down |
| 4 | Total-coverage gate on PRs | Low | Project-wide floor; only if the repo enforces one |
| 5 | Coverage badge on README | Medium | User-visible; **requires ruleset setup** |

## Your task

Set up DIY coverage in **this repo**, following the workflow below. `$ARGUMENTS`, if given, names the steps to enable (e.g. `artifact patch total badge`); otherwise ask.

### Phase 0 — Detect & decide

1. **Identify the test stack** from the context above and by reading the relevant config (`pyproject.toml`, `package.json`, etc.). Map it to a Cobertura producer:
   - **Python** → `pytest-cov` (`--cov-report=xml`)
   - **JS/TS Jest** → `--coverageReporters=cobertura`
   - **JS/TS Vitest** → `--coverage.reporter=cobertura`
   - **Go** → `go test -coverprofile` → `gocov` → `gocov-xml`
   - **Java/JVM** → JaCoCo → `jacoco2cobertura` (or `cobertura-maven-plugin`)
   - **Ruby** → `simplecov-cobertura`
   - **.NET** → `coverlet` with `/p:CoverletOutputFormat=cobertura`
   - If the stack is unclear, **ask** rather than guess the package/path.
2. **Inspect any existing CI workflow** (`.github/workflows/*.yml`). Prefer folding coverage steps into the existing test job over creating a parallel `ci.yml`. Note the default branch (do not assume `main`).
3. **Confirm scope with the user** via `AskUserQuestion` (unless `$ARGUMENTS` already specifies): which of steps 1–5 to enable, and the thresholds (`PATCH_MIN_THRESHOLD` default 80, `CODEBASE_MIN_THRESHOLD` default 90). If they pick the badge (step 5), confirm **Option A** (SVG on an orphan `badges` branch — recommended) vs **Option B** (HTML table in README via bot PR).

### Phase 1 — Prerequisite: emit Cobertura XML

Ensure the test job produces a file at `${COVERAGE_XML}` (and `${COVERAGE_JSON}` if the badge is in scope). Set these at job level:

```yaml
env:
  COVERAGE_XML: coverage.xml            # JS: coverage/cobertura-coverage.xml
  COVERAGE_JSON: coverage.json          # JS: coverage/coverage-summary.json
```

Python example:
```yaml
- run: pip install pytest pytest-cov
- run: pytest --cov=<your-package> --cov-report=xml:${COVERAGE_XML} --cov-report=json:${COVERAGE_JSON} --cov-report=term-missing
```
JS (Jest): `npx jest --coverage --coverageReporters=cobertura --coverageReporters=json-summary`
JS (Vitest): `npx vitest run --coverage --coverage.reporter=cobertura --coverage.reporter=json-summary`

Checkout must use `fetch-depth: 0` so diff-cover can resolve `origin/<base>`.

### Phase 2 — Apply the selected recipes

Edit/create the workflow with only the steps the user chose. Use these verbatim (pin third-party actions to a SHA for production repos; keep write permissions close to the step that needs them — a pure test job stays `contents: read`).

**Step 1 — Artifact archive:**
```yaml
- name: Archive coverage report
  uses: actions/upload-artifact@v4.4.3
  with:
    name: coverage-report-${{ github.run_id }}
    path: ${{ env.COVERAGE_XML }}
    retention-days: 14
    if-no-files-found: error
```

**Step 3 — Patch / diff coverage gate (the "test ratchet"):** *(needs `pull-requests: write` + `checks: write`)*
```yaml
- name: Patch coverage gate
  if: github.event_name == 'pull_request'
  uses: Affanmir/diff-cover-action@v2.1.0
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    coverage-files: ${{ env.COVERAGE_XML }}
    create-annotations: true
    compare-branch: origin/${{ github.base_ref }}
    fail-under: ${{ env.PATCH_MIN_THRESHOLD }}
```
Pure-Python alternative (one fewer third-party action, loses inline annotations):
```yaml
- run: pip install diff-cover
- run: diff-cover ${{ env.COVERAGE_XML }} --compare-branch=origin/${{ github.base_ref }} --fail-under=${{ env.PATCH_MIN_THRESHOLD }}
```

**Step 4 — Total coverage gate + PR comment:** *(`fail_below_threshold` gates on **total** coverage; `only_changed_files` only filters the display table)*
```yaml
- name: Codebase coverage gate
  uses: 5monkeys/cobertura-action@v14
  with:
    repo_token: ${{ secrets.GITHUB_TOKEN }}
    path: ${{ env.COVERAGE_XML }}
    minimum_coverage: ${{ env.CODEBASE_MIN_THRESHOLD }}
    fail_below_threshold: true
    only_changed_files: true
```

**Step 5 — README badge:**

*Option A (recommended) — SVG on an orphan `badges` branch.* Keeps badge churn out of `main`'s history. One-time setup (run from a clean checkout — abort if `git status --short` is non-empty):
```bash
git checkout --orphan badges && git rm -rf . && git commit --allow-empty -m "init badges branch" && git push origin badges && git checkout -
```
Add to README: `![Coverage](https://raw.githubusercontent.com/<owner>/<repo>/badges/coverage.svg)`. The publish job runs **main-only** with `contents: write`, downloads the coverage JSON artifact, extracts the percent + color inline with `jq` (no helper script committed to the repo), generates the SVG with `jaywcjlove/generated-badges@v1.1.0`, and commits it to `badges` via `stefanzweifel/git-auto-commit-action@v7.1.0`. See the Reference workflow below.

*Option B — HTML table in README via bot PR.* Uses `MishaKav/pytest-coverage-comment` (or `jest-coverage-comment`) to build an HTML table, splices it between `<!-- Coverage Comment:Begin -->` / `:End -->` markers, and opens a PR via `peter-evans/create-pull-request`. **Must** use `secrets.BADGE_BOT_TOKEN` (a PAT/App token), not `GITHUB_TOKEN`. Pass action outputs via `env:` — never interpolate `${{ steps... }}` directly into a shell command (a `/` or metachar breaks it).

**Multi-matrix repos:** guard *every* write-back step (PR comments, annotations, statuses, badge push) to a single canonical leg, or each leg posts duplicates / races on the badge push:
```yaml
if: matrix.os == 'ubuntu-latest' && matrix.runtime-version == '<canonical-version>'
```

### Phase 3 — Rulesets (the write-back safety policy)

Any step that pushes a branch, opens a PR, or creates statuses/comments interacts with branch protection. **Rulesets cannot be created by committing a file** — an admin must create them via the GitHub UI (**Settings → Rules → Rulesets**) or `gh api`. After applying the workflow, **output a numbered, click-through checklist** of the manual steps the user must do, matching the pattern they chose. Test each ruleset with enforcement set to **Evaluate** first, then flip to **Active**.

**First, build real links.** Derive `OWNER/REPO` from `git remote get-url origin` (strip `git@github.com:`, `https://github.com/`, and a trailing `.git`). Substitute it into every `<OWNER>/<REPO>` placeholder below so the user gets clickable deep links, not generic menu paths. If the remote isn't GitHub or can't be parsed, say so and fall back to the menu paths.

Settings deep-links to emit (filled with the real `OWNER/REPO`):
- Workflow permissions — `https://github.com/<OWNER>/<REPO>/settings/actions`
- New repository secret — `https://github.com/<OWNER>/<REPO>/settings/secrets/actions/new`
- New branch ruleset — `https://github.com/<OWNER>/<REPO>/settings/rules/new?target=branch`
- Existing rulesets list — `https://github.com/<OWNER>/<REPO>/settings/rules`
- Ruleset insights (verify what the bot touched) — `https://github.com/<OWNER>/<REPO>/settings/rules/insights`
- Create a fine-grained PAT (account-level) — `https://github.com/settings/personal-access-tokens/new`
- Or register a GitHub App (org/account) — `https://github.com/settings/apps/new`

**If badge = Option A → Pattern A (generated branch).** Emit these as numbered steps:
1. Open **Workflow permissions** (link above) → select **Read and write permissions** → **Save**.
2. *(Only if you protect `badges` and `GITHUB_TOKEN` is not an allowed actor.)* Create a fine-grained PAT (link above) scoped to this repo with **Contents: Read and write** only → copy the token → open **New repository secret** (link above) → name it `BADGE_BOT_TOKEN`, paste, **Add secret** → uncomment the `token:` line on `actions/checkout` in the badge job.
3. Open **New branch ruleset** (link above). Name `generated-badges-branch`; Enforcement **Evaluate**; Target branches → **Add target** → `badges`. Enable **only** *Restrict deletions* and *Block force pushes*. **Do NOT** enable *Require a pull request* or *Require status checks* — that would deadlock badge publishing behind product-code review. *(Optional: enable *Restrict updates* with the bot as the sole allowed actor.)* **Create**.
4. Trigger the workflow once (push to the default branch). Open **Ruleset insights** (link above) and confirm the bot updated `badges` and never touched the default branch.
5. Edit the ruleset → change Enforcement from **Evaluate** to **Active** → **Save**.

**If badge = Option B → Pattern B (bot PR).** Emit these as numbered steps:
1. Create a fine-grained PAT (link above) scoped to this repo with **Contents: Read and write** *and* **Pull requests: Read and write** only → copy it → **New repository secret** (link above) → name `BADGE_BOT_TOKEN`, **Add secret**. **Never** reuse `GITHUB_TOKEN` for the PR-creating step — PRs opened with it don't trigger downstream workflows, so required checks stay pending forever.
2. Open **New branch ruleset** (link above). Name `protect-main`; Enforcement **Evaluate**; Target the default branch. Enable *Require a pull request before merging* (+ require approvals), *Require status checks to pass* (add the same checks human PRs need), *Block force pushes*, *Restrict deletions*. Do **not** add the bot as a bypass actor. **Create**.
3. Confirm workflow hygiene in the README job: it triggers on `push: <default-branch>` with `paths-ignore: ['README.md']` (prevents an infinite loop); required CI actually runs on the bot's PR (watch `paths`/`paths-ignore` filters — docs-only PRs that skip required checks leave them pending forever); the PR is not opened as a draft unless CI runs on drafts.
4. Trigger the workflow. Confirm the bot PR fires required checks (none stuck pending) and that merging it does **not** start another README update.
5. Edit the ruleset → Enforcement **Evaluate** → **Active** → **Save**.

**Always recommend — Pattern C / skip-CI rule (any matrix or write-back repo):**
1. Matrix repos: after one test PR, confirm exactly **one** coverage comment, **one** patch status, **one** badge update (the canonical-leg `if:` guard is doing its job).
2. Open **New branch ruleset** (link above). Name `reject-ci-skip`; Target `refs/heads/main` (or `refs/heads/**` excluding generated branches like `badges`). Rule → **Restrict commit metadata** → Commit message → **must not match** this regex, then **Active**:
   ```
   (?im)(\[skip ci\]|\[ci skip\]|\[no ci\]|\[skip actions\]|\[actions skip\]|^skip-checks:\s*true\s*$)
   ```
   Never write a rule that *relaxes* CI when these phrases appear, and never let the bot's own commit/PR title contain `[skip ci]` — those suppress the very checks branch protection waits on.

GitHub docs to cite alongside the steps: rulesets overview — `https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets`; available rules — `https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets`; fine-grained PATs — `https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token`; automatic `GITHUB_TOKEN` — `https://docs.github.com/en/actions/security-guides/automatic-token-authentication`.

### Phase 4 — Summarize

Report what was changed and what the user must still do by hand. Keep the manual list **numbered, in execution order, with the real deep-links** from Phase 3 (never bare "go to Settings" prose):

1. **Automated** — list the workflow file(s) edited/created and which steps (1–5) were enabled.
2. **Manual (cannot be done from CI) — do these in order:**
   1. *(badge only)* Create the orphan `badges` branch — give the exact commands, run from a clean checkout (abort if `git status --short` is non-empty):
      `git checkout --orphan badges && git rm -rf . && git commit --allow-empty -m "init badges branch" && git push origin badges && git checkout -`
   2. *(badge only)* Add the badge to `README.md` with the real owner/repo:
      `![Coverage](https://raw.githubusercontent.com/<OWNER>/<REPO>/badges/coverage.svg)`
   3. Toggle Workflow permissions / create `BADGE_BOT_TOKEN` (if required) — link + exact scopes from Phase 3.
   4. Create each ruleset — link + the precise toggles from Phase 3, Evaluate → verify → Active.
   Each item must carry its filled-in `https://github.com/<OWNER>/<REPO>/settings/...` link so the user can click straight to the page.
3. **What we lose vs Codecov** — coverage history/trends (cheap option: append each main run's % to a CSV on `badges`), sunburst/treemap (use the runner's HTML report as an artifact), per-component `codecov.yml` thresholds. Optionally leave a commented-out `codecov/codecov-action@v4` step as a documented fallback for public repos.

Do **not** push, create rulesets, or open PRs without the user's explicit go-ahead — generate the files and the checklist, then stop for review.

## Reference: minimal two-job workflow

`test` (PR-safe, no main writes) + `publish-badge` (main-only, write perms). Swap the test-runner block per stack.

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
      checks: write
    env:
      COVERAGE_XML: coverage.xml
      COVERAGE_JSON: coverage.json
      CODEBASE_MIN_THRESHOLD: 90
      PATCH_MIN_THRESHOLD: 80
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }

      # === Test runner — replace per stack ===
      - uses: actions/setup-python@v5
        with: { python-version: '3.11', cache: pip }
      - run: pip install -e ".[dev]"
      - run: pytest --cov=<your-package> --cov-report=xml:${COVERAGE_XML} --cov-report=json:${COVERAGE_JSON}
      # =======================================

      - name: Archive coverage report                       # §1
        uses: actions/upload-artifact@v4.4.3
        with: { name: coverage-report-${{ github.run_id }}, path: "${{ env.COVERAGE_XML }}", retention-days: 14 }

      - name: Patch coverage gate                            # §3
        if: github.event_name == 'pull_request'
        uses: Affanmir/diff-cover-action@v2.1.0
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          coverage-files: ${{ env.COVERAGE_XML }}
          create-annotations: true
          compare-branch: origin/${{ github.base_ref }}
          fail-under: ${{ env.PATCH_MIN_THRESHOLD }}

      - name: Codebase coverage gate                         # §4
        uses: 5monkeys/cobertura-action@v14
        with:
          repo_token: ${{ secrets.GITHUB_TOKEN }}
          path: ${{ env.COVERAGE_XML }}
          minimum_coverage: ${{ env.CODEBASE_MIN_THRESHOLD }}
          fail_below_threshold: true
          only_changed_files: true

      - name: Upload coverage JSON for badge job            # hand-off to badge job, main only
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with: { name: coverage-json-${{ github.run_id }}, path: "${{ env.COVERAGE_JSON }}", retention-days: 1 }

  publish-badge:                                             # §5 Option A
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: write
    env:
      COVERAGE_JSON: coverage.json
      COVERAGE_JQ_EXPR: ".totals.percent_covered_display | tonumber | floor"   # JS: ".total.lines.pct | floor"
    steps:
      - uses: actions/checkout@v4
        # If `badges` is ruleset-protected and GITHUB_TOKEN isn't an allowed actor:
        # with: { token: ${{ secrets.BADGE_BOT_TOKEN }} }
      - uses: actions/download-artifact@v4
        with: { name: coverage-json-${{ github.run_id }} }
      - name: Extract coverage % + color
        id: cov_outputs
        run: |
          pct=$(jq "${{ env.COVERAGE_JQ_EXPR }}" "${{ env.COVERAGE_JSON }}")
          color=$([ "$pct" -ge 90 ] && echo green || ([ "$pct" -ge 80 ] && echo yellow || echo red))
          echo "percent=$pct" >> "$GITHUB_OUTPUT"
          echo "color=$color" >> "$GITHUB_OUTPUT"
      - name: Generate badge
        uses: jaywcjlove/generated-badges@v1.1.0
        with: { label: Coverage, output: coverage.svg, status: "${{ steps.cov_outputs.outputs.percent }}", color: "${{ steps.cov_outputs.outputs.color }}" }
      - name: Commit badge to badges branch
        uses: stefanzweifel/git-auto-commit-action@v7.1.0
        with:
          commit_message: '[skip ci] Update coverage badge'
          file_pattern: coverage.svg
          branch: badges
          commit_options: '--no-verify --signoff'
```

## Action reference (pin to SHAs for production)

- `actions/upload-artifact` — artifact archive
- `Affanmir/diff-cover-action` — patch/diff coverage (wraps `diff-cover`, Cobertura)
- `5monkeys/cobertura-action` — total coverage gate + PR comment (Cobertura)
- `jaywcjlove/generated-badges` + `stefanzweifel/git-auto-commit-action` — SVG badge (Option A)
- `MishaKav/pytest-coverage-comment` / `MishaKav/jest-coverage-comment` + `peter-evans/create-pull-request` — HTML badge (Option B)
- `tj-actions/coverage-badge-py` — Python-only badge alternative
