# AI Merge Hunk Packet: `09-memory-folder-guide.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ **Updated:** 2026-12-01
+ **Source of Truth Anchor:** GitHub (`karim-california/gitmap-v28`) (`gitmap` Root SSOT)
+ ├── avoid/                  # 3. Grounded Non-Negotiable Bans (00-default.md, 01-06)
+ │   ├── 05-form-hover-avoid.md#  Form input radius, small labels, zero hover lift/glow
+ │   ├── 06-design-system-avoid.md# Contrast floor, card groups, neuromarketing & slider bans
+ │   ├── readme.md           #    Sequential index of all knowledge records (01-32)
+ │   ├── review/             #    Roadmaps & dockets staged for human review
+ ├── screenshots/            # 7. UI/UX Verification & Ground Truth Imagery
+ │   ├── .gitkeep            #    Sample placeholder provisioned on downstream sync targets
+ │   └── *.png               #    Repo-local ground truth telemetry (never copied across repos)
+ └── templates/              # Shared <!-- gitmap-local --> headers for downstream sync
+     ├── what-to-read.md     #    Shared Global Contract header
+     └── strictly-avoid.md   #    Shared Core Invariants header
+ Stores domain models, architectural patterns, lessons learned, session summaries, and chronological chat history ledgers in a clean, flat sequential series:
+ - **`readme.md`** — Canonical sequential index of all learned records (`01-*`..`<NN>-*`).
+ - **Session Chat History Records (`<NN>-chat-history-<YYYY-MM-DD>-<slug>.md` or session summary sections):** Persist chronological user prompts given, short discussion and key AI response summaries, files read per task, and files modified/created/deleted per task using strictly relative git paths.
```
