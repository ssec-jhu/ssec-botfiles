# austerity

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
