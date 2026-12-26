# AI Merge Hunk Packet: `01-canonical-folder-structure.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+   03-ai-scripts/                       # Reusable high-speed Python automation toolchain
+     readme.md                          # Master catalog & search tag registry
+     02-shared-engine.py                # Central engine: constants, lazy regex, locks, cache
+     03..76-*.py                        # Specialized linters, fixers, sync & CI runners
+   assets/
+     screenshots/                       # Spec visual captures (.gitkeep sample on downstream sync)
+   .ai-memory/                          # AI metadata, 7-domain cognitive memory & templates
+     README.md                          # Master repository index and directory router
+     what-to-read.md                    # Reading sequence, Rules 1-12 & <!-- gitmap-local --> header
+     strictly-avoid.md                  # Universal hard prohibitions & <!-- gitmap-local --> header
+     coding-guidelines.md               # Standalone guidelines with AI Compliance Checklist
+     ambiguity/                         # 1. Ambiguity lifecycle (new/ -> resolved/)
+     rca/                               # 2. 4-part Root Cause Analyses and issue logs
+     avoid/                             # 3. Modular negative constraints (00-06)
+       01-code-and-style.md             # Code style, booleans, sizing, zero nesting
+       02-git-and-commits.md            # Git protocols, semantic verbs, release rules
+       03-shell-and-execution.md        # Native GitMap vs shell, temp isolation
+       04-privacy-and-credentials.md    # 3-slot email security & credential isolation
+       05-form-hover-avoid.md           # Form input radius & hover restraint
+       06-design-system-avoid.md        # Contrast floor, card groups & motion bans
+     learned/                           # 4. Flat sequential cross-session knowledge storage
+       default-memory.md                # Project baseline learnings & invariants
+       readme.md                        # Learned knowledge index (01-32)
+     plans/                             # 5. Micro-task execution center
+       pending/                         # High-level queued parent plans (XX-<slug>.md)
+       active/                          # In-flight execution plans
+       review/                          # Roadmaps staged for human architectural review
+     research/                          # 6. Spikes, experimental benchmarks, and guidelines
+     screenshots/                       # 7. UI Ground Truth visual captures (*.png; .gitkeep sample on sync)
+     templates/                         # Shared <!-- gitmap-local --> headers for downstream sync
+       what-to-read.md                  # Shared Global Contract header
+       strictly-avoid.md                # Shared Core Invariants header
+ - **Strict Plurality:** Always `.ai-memory/learned/` (singular), `.ai-memory/plans/` (plural), `01-prompts/` (plural), `.ai-memory/plans/suggestions/` (plural).
```
