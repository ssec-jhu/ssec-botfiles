---
name: document-user-guide
description: 'Write or update user-facing documentation for this repo/app — README quickstart, installation, usage instructions, CLI/API reference, Sphinx user guide pages. For the person installing/using the software, not contributing to it. Trigger phrases: "write user docs", "update the README for this", "document how to use this", "add usage docs".'
---

# Document for users

1. Audience is someone installing/using the app or package — not a contributor. Don't include
   dev setup, internal implementation details, or AI-process notes here; those belong to
   `document-dev-notes` / `document-ai-usage`.
2. Figure out what changed or is missing: check the diff since the docs were last updated, or
   ask what feature/interface needs documenting if that's not obvious.
3. Update in place: README quickstart/usage sections, and Sphinx user-guide pages under
   `docs/source` if the project has them. Don't create a new doc file for this unless none of
   the existing ones fit.
4. Verify before writing — run the command, check the CLI `--help` output, or read the actual
   function signature rather than describing what you assume it does. Don't document behavior
   you haven't confirmed.
5. Match the existing file's structure, heading style, and tone rather than introducing a new
   format.
6. Only touch what changed — don't rewrite accurate sections just to rephrase them.
