# ssec-botfiles

[botfile](https://botfile.org/agents.html) source for SSEC — curated AI-agent
skills, instructions, and commands, symlinked into each agent's native paths.

## Layout

```
austerity/
  commands/      # slash commands (/name), run explicitly by the user
  skills/        # on-demand skills (a dir with SKILL.md)
  instructions/  # ambient rules injected into every session
```

`austerity` is a plugin bundle (a source can hold several). Components fan out
to the agents named in the selection for this source in
`~/.config/botfile/config.toml`.

## Components

### `/diy-codecov` — command

Set up DIY code coverage (a Codecov replacement) in a repo using off-the-shelf,
language-agnostic GitHub Actions that consume Cobertura XML, plus the GitHub
**rulesets** that make any write-back step (badge commit, README PR) safe.

Adopt incrementally: emit `coverage.xml` → archive artifact → patch-coverage
gate → total-coverage gate → README badge. The command detects the test stack
(Python/JS/Go/JVM/Ruby/.NET), writes the workflow, and prints a numbered,
click-through checklist (with repo-specific GitHub deep-links) for the manual
steps CI can't do — rulesets, secrets, and the orphan `badges` branch.

## Usage

After this source is selected in `~/.config/botfile/config.toml`, run
`botfile sync` to create the symlinks, then invoke `/diy-codecov` in any repo.
