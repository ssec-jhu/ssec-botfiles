---
name: scaffold-python-project
description: 'Use when starting a brand-new Python project/repo and scaffolding baseline structure (license, CI, lint/test/security checks, docs, Dockerfile, dependency management). Defaults to cloning the org''s https://github.com/ssec-jhu/base-template when the user has no specific preference; otherwise asks which environment/dependency-management and task-orchestration tool they want (uv, tox, poetry, conda+pip, etc.) and generates custom scaffolding for that tool. Trigger phrases: "start a new python project", "scaffold a new python repo", "set up a new python project", "new python project template".'
---

# Scaffold a new Python project

## Steps

1. **Ask what kind of project this is before proposing any checklist.** A quick script, a
   small library, and a deployable service warrant very different scaffolding — don't apply
   a full CI/Docker/docs setup to something that doesn't need it. If it's not obvious from
   context, ask.

2. **Ask the user directly whether to start from the org's base-template, before writing
   anything.** (If your tool supports a structured multiple-choice question prompt, use it
   here — otherwise a plain question in conversation works too.)
   - Option A (Recommended): clone `https://github.com/ssec-jhu/base-template`, then run
     `python project_setup.py` (it auto-detects the repo URL/package name and rewrites
     `pyproject.toml`, `README.md`, and every file's `package_name` references, renames the
     package directory, and deletes the setup script itself when done — no manual find/replace
     needed). This already gives `uv`-based env/dependency management, `ruff` lint, `bandit`
     security scan, `pytest` + coverage, Sphinx docs, a `Dockerfile`, CI workflows for
     lint/test/security/docs/dist, Dependabot, a pre-push git hook, `LICENSE`, and
     `CODE_OF_CONDUCT.md`.
   - Option B: build custom scaffolding instead (go to step 3) — appropriate when the user has
     a specific tool preference that differs from the template (e.g. poetry instead of uv), or
     doesn't want everything the template ships.
   - **If the user says they don't know, defers to you, or doesn't give a usable answer: don't
     block on it — take Option A.** It's a maintained, working combination already in use by
     the team, so it's a safer default than assembling one from scratch.
   - Either way, after scaffolding, trim components the project type from step 1 doesn't need
     (e.g. drop the `Dockerfile` for a non-service library) — confirm with the user before
     deleting anything the template/generation produced.
   - Known gap to fix regardless of path taken: the template does not have a CI check that
     fails when `uv.lock` is out of sync with `pyproject.toml`. Add one (e.g. `uv lock
     --check` as a CI step) since it's easy to miss and drifts silently otherwise.

3. **(Custom path only) Ask which tool(s) to use** — present the recommended option first and
   label it "(Recommended)" so someone unfamiliar with the Python tooling landscape can just
   pick it without having to research the alternatives:
   - Environment + dependency management: `uv` (Recommended — single tool, no separate
     env-manager step, fast), `poetry`, `conda` + `pip`, plain `venv` + `pip`, or other.
   - Task orchestration / running checks (lint, test, security, docs) locally and in CI: via
     the chosen tool directly (Recommended — e.g. `uv run --group X`, no extra layer to
     learn), `tox`, `nox`, a `Makefile`, or other.
   - If the user doesn't give a usable answer here either, default to `uv`, invoked directly.

4. **(Custom path only) Ask which baseline components to include** (a multi-select question if
   your tool supports one) — with the default set marked "(Recommended)" so declining to
   answer still produces a working project.
   - `LICENSE` (Recommended)
   - `README.md` with quickstart + install/build/run instructions for the chosen tool only —
     don't document multiple tools "just in case" (Recommended)
   - `CONTRIBUTING.md` with dev setup, lint/test/security commands for the chosen tool
     (Recommended)
   - CI workflow: lint + unit tests with coverage (Recommended), plus security scan and docs
     build only if relevant to the project type from step 1
   - `Dockerfile` — only if the project is a deployable service
   - Dependency bot config (Dependabot/Renovate) compatible with the chosen tool's lockfile
     format, if it has one
   - Pre-push git hook running lint/tests locally before CI does (Recommended)
   - A minimal example module + test, so the CI wiring is provable on a fresh clone
     (Recommended)
   - If the user doesn't know or doesn't answer: use just the items marked (Recommended)
     above.

5. **(Custom path only) If the chosen tool uses a lockfile** (`uv.lock`, `poetry.lock`,
   `conda-lock.yml`, etc.), add a CI check that fails when it's out of sync with the manifest
   (e.g. `uv lock --check`, `poetry check --lock`).

6. **(Custom path only) Generate real, working files for the chosen tool** — actual
   manifest/CI YAML/Dockerfile content, not placeholders or TODOs. Keep dependency version
   pins loose in the manifest; let the lockfile (if any) hold exact resolved versions.

7. Keep scope to what was asked — don't add tooling, badges, or doc sections the user didn't
   request.
