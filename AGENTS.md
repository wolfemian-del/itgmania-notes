# Notes for AI agents

Read INDEX.md first. Use its topic table and prefix glossary to open one file in notes/; do not read the whole repo.

- Every technical claim is tagged [CODE], [INFERRED], [UNVERIFIED], [RAN] (executed in an agent sandbox; name the script and version) or [TESTED]/[OBSERVED]. Only the last is proven in game.
- Exception: ARCHITECTURE.md tags only claims weaker or stronger than a plain code reading; there, a plain statement with a file + class/function citation is a [CODE] reading.
- Status labels (INDEX.md, FILE STATUS LABELS) are not proof: PATCH-APPLY-CHECKED and ARCHIVE must not be treated as production-proven unless the note says [TESTED]/[OBSERVED].
- Edit files in place; when a note changes, bump its REVISION line and update its INDEX.md row in the same commit.
- New files go in notes/, patches/ or tools/ (never the repo root except INDEX.md, README.md, NOTICE, AGENTS.md, ARCHITECTURE.md). Use underscores in filenames.
- For architecture-level questions (ownership, entry points, data flow, persistence), read ARCHITECTURE.md first; use INDEX.md to find the detailed note behind a section. ARCHITECTURE.md is pinned to v1.3.0; beta divergences live only in its Appendix B.
- Hub-and-spoke: ARCHITECTURE.md is the narrative hub (file + class/function citations, no line numbers); reference detail spins out to notes/ files with their own citation prefix, a self-describing header (pin, revision, audience, read-with), and INDEX rows; the hub keeps a summary and a pointer, never a duplicate. Spokes may cite line numbers, valid for the pinned version only and flagged as such.
- notes/archive/ holds superseded fallback copies. Never cite them or read them for findings (see notes/archive/README.txt).
