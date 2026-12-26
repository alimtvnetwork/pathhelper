# AI Merge Hunk Packet: `skill.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ | **Master Guideline** | `.ai-memory/coding-guidelines.md` | Standalone mirror of `34-compiled-simple-coding-guidelines.md` |
+ | **Cursor Rules Mirror** | `.cursorrules` | Byte-for-byte mirror for Cursor / IDE rule indexing |
+ | **Consolidated Spec** | `02-spec/17-consolidated-guidelines/34-compiled-simple-coding-guidelines.md` | Authoritative root spec matching `.ai-memory/coding-guidelines.md` and `.cursorrules` |
+   .ai-memory/                          # AI metadata, 7-domain cognitive memory, and rules
+     what-to-read.md                    # Reading sequence, changelog & entrypoint priority list
+     strictly-avoid.md                  # Universal hard prohibitions & CODE RED constraints
+     folder-structure.md                # Authoritative Single Source of Truth for Folder Structure
+     coding-guidelines.md               # Mirror matching 34-compiled-simple-coding-guidelines.md
+     rca/                               # 4-part Root Cause Analyses (new/ -> resolved/)
+     avoid/                             # Modular negative constraints (00-default.md, 01-06)
+     learned/                           # Flat sequential memory & session chat histories (<NN>-*.md)
+     plans/                             # Planning backlog (pending/, active/, completed/, subtasks/, suggestions/)
+     screenshots/                       # UI ground truth imagery (*.png; .gitkeep sample on sync)
+ | **`coding-guidelines.md`** | Root coding guidelines mirror matching `.cursorrules` | `02-spec/17-consolidated-guidelines/34-compiled-simple-coding-guidelines.md` |
+ | **`learned/`** | Flat sequential cross-session knowledge & chat histories | Flat `<NN>-*.md` files indexed by `learned/readme.md` |
+   - Terminal Help: `cli/helpdoc/<command>.md`
+   - AI Agent Tracking: `.ai-memory/learned/01-cli-architecture-and-contracts.md`
+   - Master & Split DB Engine: `cli/store/` & `cli/cmddb/`
+   - Formal Spec: `02-spec/05-split-db-architecture/`
+   - Agent Guidelines: `.ai-memory/coding-guidelines.md` & `.cursorrules`
+   - Implementation: `cli/cmdagy/`
+ - **Strict Plurality:** Always `.ai-memory/learned/` (singular), `.ai-memory/plans/` (plural), `01-prompts/` (plural), `.ai-memory/plans/suggestions/` (plural).
+ - **No Orphaned Folders:** Never invent unapproved folders (e.g., `memories/`, `tasks/`, `todos/`, `.ai-memory/memory/`).
+ - **Playwright & Chat-History Memory Continuity:** All browser UI/E2E automation uses Playwright (`sync_playwright`), all session chat histories (`prompts`, `short discussion/responses`, `files read/modified per task`) persist into `.ai-memory/learned/`, and Gist uploads reuse `gitmap gist` parity.
```
