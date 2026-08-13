# documentation

Writing repo documentation for different audiences.

## Components

### `/document-all` — command

Runs all four documentation skills below in one pass, asking once up front
where each type of documentation should live instead of asking per skill.

### `document-user-guide` — skill

Writes or updates user-facing documentation for a repo/app — README quickstart,
installation, usage instructions, CLI/API reference, Sphinx user guide pages.
For the person installing/using the software, not contributing to it.

### `document-dev-notes` — skill

Captures developer-facing knowledge for a repo — non-obvious lessons/gotchas
found while working on it, best practices to follow, and guidance for
extending/maintaining it safely. For future contributors, not end users.

### `document-ai-usage` — skill

Records how AI tools (e.g. Claude Code) were used to build/maintain a repo,
for future developers or users who want to understand what was AI-assisted
and how it was done.

### `document-project-progress` — skill

Writes or updates a project-owner-facing summary of progress — what's done,
key decisions and why, challenges encountered, and open questions/risks
needing the owner's input. For the project owner/stakeholder tracking overall
state, distinct from user docs or developer notes.
