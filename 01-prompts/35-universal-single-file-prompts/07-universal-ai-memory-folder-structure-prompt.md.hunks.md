# AI Merge Hunk Packet: `07-universal-ai-memory-folder-structure-prompt.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+         "> **Source of Truth Anchor:** GitHub (`karim-california/gitmap-v28`)\n\n"
+         "- `plans/`: Task roadmaps (`pending/`, `active/`, `completed/`, `subtasks/`, `suggestions/`, `review/`).\n"
+         "- `avoid/`: Modular negative constraints (`00-default.md`, `01-06`).\n"
+         "- `screenshots/`: UI/UX verification telemetry (`.gitkeep` sample on downstream sync).\n"
+         "- `templates/`: Shared `<!-- gitmap-local -->` headers (`what-to-read.md`, `strictly-avoid.md`).\n"
+ ### 4.4 Protocol 4: Turn-End Memory Changelog & Chat History Write
+ At the conclusion of each unit of work, the AI must:
+ 1. Persist chronological **user prompts given**, **short discussion & key AI responses**, **files read per task**, and **files modified/created/deleted per task** inside `.ai-memory/learned/<NN>-chat-history-<YYYY-MM-DD>-<slug>.md` (or session summary) and register it in `.ai-memory/learned/readme.md` with an `Updated: YYYY-MM-DD` date stamp.
+ 2. Prepend a concise, structured entry to `.ai-memory/what-to-read.md` adhering to the following schema:
```
