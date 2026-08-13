---
name: document-dev-notes
description: 'Capture developer-facing knowledge for this repo — non-obvious lessons/gotchas found while working on it, best practices to follow, and guidance for extending/maintaining it safely. For future contributors, not end users. Trigger phrases: "document this for future developers", "capture what we learned", "add a dev note about this", "update CONTRIBUTING with this practice".'
---

# Document for developers

1. Only capture what isn't obvious from reading the code itself: a hidden constraint, a
   non-obvious invariant, why one approach was chosen over an alternative, a footgun found the
   hard way, or a pointer for extending the system ("if you need to add X, look at Y first
   because Z"). If the code and its names already make it clear, there's nothing to add.
2. Target an existing developer doc file — `CONTRIBUTING.md`'s dev section, or
   `docs/DEVELOPMENT_NOTES.md` if that pattern is already used in this repo. If neither exists
   and this is the first entry, ask the user where they want it before creating a new file —
   don't invent a doc structure unprompted.
3. Write for someone who wasn't in this conversation: state the rule/fact, why it matters
   (**Why:**), and when it applies (**How to apply:** / **When:**) — not a narration of what
   just happened in this session.
4. Update or replace stale guidance instead of appending indefinitely — check whether an
   existing entry already covers this before adding a new one.
5. Keep entries short. This is a reference future contributors skim before doing similar work,
   not an incident report.
