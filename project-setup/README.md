# project-setup

Scaffolding new projects.

## Components

### `scaffold-python-project` — skill

Use when starting a brand-new Python project/repo and scaffolding baseline
structure (license, CI, lint/test/security checks, docs, Dockerfile,
dependency management). Defaults to cloning the org's
[base-template](https://github.com/ssec-jhu/base-template) when there's no
specific preference; otherwise asks which environment/dependency-management
and task-orchestration tool to use (uv, tox, poetry, conda+pip, etc.) and
generates custom scaffolding for that tool.
