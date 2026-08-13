# ssec-botfiles

SSEC team-wide AI-agent skills, instructions, and commands.

## Layout

Each top-level folder is a thematic plugin bundle:

```
<bundle>/
  commands/      # slash commands (/name), run explicitly by the user
  skills/        # on-demand skills (a dir with SKILL.md)
  instructions/  # ambient rules injected into every session
```

Each bundle has its own README describing its commands/skills in detail.

## Contents

| Bundle | Description |
| --- | --- |
| [`austerity/`](austerity/README.md) | CI/coverage tooling. |
| [`documentation/`](documentation/README.md) | Writing repo documentation (user guides, dev notes, AI-usage logs, project-progress summaries). |
| [`project-setup/`](project-setup/README.md) | Scaffolding new projects. |
| [`code-quality/`](code-quality/README.md) | Code review skills beyond what generic review covers. |

## Usage

Clone this repo and tell your agent about it should be enough.
