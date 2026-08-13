---
name: document-project-progress
description: 'Write or update a project-owner-facing summary of progress — what''s done, key decisions and why, challenges encountered, and open questions/risks needing the owner''s input. For the project owner/stakeholder tracking overall state, distinct from user docs or developer notes. Trigger phrases: "summarize project progress", "write a project status update", "what''s the state of this project", "document open questions and decisions".'
---

# Document project progress

1. Audience is the project owner/stakeholder tracking overall state — not a developer reading
   code and not an end user. Skimmable, accurate, no deep implementation detail; link out to
   `document-dev-notes` or `document-ai-usage` entries instead of duplicating their detail here.
2. Target file: a dedicated file, e.g. `PROGRESS.md` at the repo root. If it doesn't exist yet,
   ask the user two things before creating it: where it should live, and whether they want
   **dated append-only entries** (a running log — preserves history of decisions/challenges as
   the project evolves) or **a single living summary** that gets rewritten in place each time
   (only the current state, no history). Default to dated append-only entries if they don't
   have a preference, since it costs nothing to keep the history and it's lossy to throw away.
3. Structure each update with four sections:
   - **Done** — what has actually landed, verified against `git log`/current repo state, not
     intentions or in-progress work.
   - **Key decisions** — notable choices made and the reasoning/tradeoff behind them.
   - **Challenges** — obstacles hit, why they were hard, and how they were resolved (or
     weren't).
   - **Open questions** — unresolved decisions, risks, or blockers that need the owner's input.
4. Base every claim on verifiable state — `git log`, PR/issue history, existing dev-notes/AI-
   usage entries — not on recollection of the conversation. Don't editorialize with
   progress percentages or timeline estimates unless the user supplies them.
5. Keep it concise — this is a skim doc for someone tracking multiple projects, not a
   comprehensive report.
