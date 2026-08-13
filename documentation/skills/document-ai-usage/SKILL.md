---
name: document-ai-usage
description: 'Record how AI tools (e.g. Claude Code) were used to build/maintain this repo, for future developers or users who want to understand what was AI-assisted and how it was done. Trigger phrases: "log how we used claude code", "document our AI workflow for this repo", "add an AI usage note", "record this AI-assisted change".'
---

# Document AI usage

1. Target file: a dedicated log, e.g. `docs/AI_USAGE.md`. If this repo doesn't have one yet,
   ask the user for the preferred name/location before creating it.
2. For each significant piece of AI-assisted work, record:
   - What was done (the actual change/decision, not the conversation that led to it).
   - Which tool/skill/agent/workflow was used (e.g. "Claude Code, `scaffold-python-project`
     skill").
   - What was AI-generated vs. human-reviewed/decided.
   - Any non-obvious judgment call made along the way and why (e.g. "kept dependency versions
     loose per prior review feedback on the uv migration").
3. Write for a reader who wasn't present in the session — no unexplained references to "the
   conversation," "earlier," or "as discussed." Each entry should stand alone.
4. This is an append-only chronological log, not a tutorial or a narrative — add new entries,
   don't rewrite past ones. Date each entry.
5. Skip routine work (typo fixes, trivial edits, mechanical formatting). Only log entries where
   the AI's involvement or a judgment call is worth a future reader knowing about.
