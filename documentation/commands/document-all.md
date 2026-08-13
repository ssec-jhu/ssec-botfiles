---
description: Run all four documentation skills (user guide, dev notes, AI usage log, project progress) in one pass. Asks once, up front, where each type of documentation should live, proposing a default instead of asking separately per skill.
---

Run a full documentation pass for this repo:

1. **Decide storage locations once, up front, before invoking any skill below.** For each of
   the four doc types, check what already exists in the repo and propose a default; ask the
   user directly, as one combined question, only about the ones that are genuinely undecided —
   don't re-ask about a type that already has an established home.
   - User docs → existing `README.md` / `docs/source` (Sphinx), if present.
   - Dev notes → `CONTRIBUTING.md`'s dev section if it has one, else `docs/DEVELOPMENT_NOTES.md`.
   - AI usage log → `docs/AI_USAGE.md` (default if none exists).
   - Progress summary → `PROGRESS.md` at repo root (default if none exists); also confirm
     dated-log vs. living-summary per that skill's own default if this is the first entry.
2. **Invoke each skill with the location already settled**, so none of them need to ask again:
   - `document-user-guide`
   - `document-dev-notes`
   - `document-ai-usage`
   - `document-project-progress`
3. **Skip a skill if its scope doesn't apply right now** (e.g. nothing user-facing changed
   since the docs were last updated) — say so rather than forcing content into a section that
   has nothing new to add.
4. Finish with one short summary of what was created/updated across all four docs.
