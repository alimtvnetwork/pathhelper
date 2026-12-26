# AI Merge Hunk Packet: `skill.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ of task 316 (80 tools).
+   (80 tools as of task 316 — verify live with `gitmap mcp tools`.)
+ ## 3. Tool inventory by group (80 tools)
+ - **Diagnostics** — `gitmap_pipeline`, `gitmap_pipeline_errors`, `gitmap_errors`,
+   `gitmap_lines`, `gitmap_doctor`, `gitmap_plans`, `gitmap_bug_record`,
+   `gitmap_cloudstrike`
+   `gitmap_agy_db`, `gitmap_agy_onthefly`, `gitmap_agy_proto`,
+ - **Database** — `gitmap_db`, `gitmap_db_rest`, `gitmap_mermaid_db`,
+   `gitmap_sync_db_mermaid`
+   `gitmap_release`, `gitmap_spec`, `gitmap_history`, `gitmap_stats`,
+   `gitmap_make_private`, `gitmap_make_public`
+ - **Unified Automation Surface (538 / 539)** — `gitmap_muse` (`muse`), `gitmap_vmware` (`vmware`), `gitmap_cursor` (`cursor`), `gitmap_agy` (`agy`), `gitmap_os` (`os`), `gitmap_cloudstrike` (`cloudstrike`), `gitmap_webauto` (`webauto`)
+ - **Setup Toolchain Suite (555)** — `gitmap_sslfix` (`sslfix`), `gitmap_report` (`report`), `gitmap_jira` (`jira`), `gitmap_gradle` (`gradle`), `gitmap_nexus` (`nexus`), `gitmap_sonar` (`sonar`), `gitmap_testast` (`testast`)
+ - **Memory & Spec Consolidation (559)** — `gitmap_consolidate` (`consolidate`)
+ - **Meta-help** — `gitmap_help`, `gitmap_version`
+ ### 3.2 Unified Automation Tools (`Spec 538` / `Spec 539`)
+ Mutating actions across these tools default safely to `isDryRun = true` unless explicitly overridden with `"execute": "true"` / `"isExecute": true` / `"dry_run": "false"`. Unknown actions return fuzzy `"Did you mean:"` suggestions.
+ - `gitmap_muse` (`muse`): `status`, `ls`, `quota`, `verify-shortcuts`, `doctor`, `inject`, `pa`, `send-ssh`, `poll-ssh`, `register-ssh`, `sync-permissions`, `harvest-websites`, `approve`, `login`, `onboard`, `pin`, `heal`, `add-account`
+ - `gitmap_vmware` (`vmware`): `status`, `ls`, `audit`, `verify`, `history`, `orchestrate`, `provision-all`, `clone`, `compact`, `archive`, `vdisk`, `repair`, `full-fix` (replaces `manage-vm.ps1` cleanly in Go)
+ - `gitmap_cursor` (`cursor`): `list`, `extract`, `memorize`, `pending`, `tree`, `verify`, `export`, `transition`, `serve`, `fetch`, `repair`, `prune`, `cred-sync`, `analytics` — supports `tool`/`source` (`cursor`, `antigravity`, `devin`, `copilot`, `all`) and `format` (`bundle`, `markdown`, `json`, `sqlite`, `zip`, `devin-jsonl`, `copilot-json`), e.g. `{"action": "analytics", "tool": "all"}`, `{"action": "transition", "fromTool": "copilot", "toTool": "devin", "isDryRun": true}`
+ - `gitmap_cloudstrike` (`cloudstrike`): `status`, `scan`, `correlate`, `history`, `ls`, `list`, `export`, `inspect`, `investigate`, `commands`, `gamebar` (`status|disable|enable`), `nosleep` (`status|enable|disable|pulse`), `mic` (`diagnose|fix|test|rollback`), `setup`, `doctor`, `help` — Falcon Event ID 3 detection correlation, `--requests`/`--commands`/`--gamebar-logs`, Devin CLI session matching, Game Bar AppX toggle, sleep inhibit, 5-layer mic doctor, and `cloudstrikedb` Split-DB queries, e.g. `{"action": "status"}`, `{"action": "scan", "isRequests": true, "isDryRun": true}`, `{"action": "nosleep", "nosleepAction": "status"}`, `{"action": "mic", "micAction": "diagnose", "isDryRun": true}`
+ - `gitmap_webauto` (`webauto`): Pure-Go CDP automation (`gmail`, `outlook`, `facebook`: `status`, `scan`, `group`, `filter`, `unsubscribe`, `sweep`, `social`) plus `probe-mcp` and `prewarm-npx` (`isDryRun: true` default on mutating actions)
+ - `gitmap_sslfix` (`sslfix`), `gitmap_report` (`report`), `gitmap_jira` (`jira`), `gitmap_gradle` (`gradle`), `gitmap_nexus` (`nexus`), `gitmap_sonar` (`sonar`), `gitmap_testast` (`testast`): Pure-Go setup toolchain parity tools (`isDryRun: true` default on mutating actions)
+ - `gitmap_consolidate` (`consolidate`): Zero-loss `.ai-memory/` compaction, `what-to-read.md <= 25 KB` trimming, code-vs-spec drift probes, and blind-AI prompt builder (`audit`, `plan`, `prompt`, `apply`, `verify`; `isDryRun: true` default unless `isExecute: true`)
+ - `gitmap_agy` (`agy` extensions): `clear`, `purge`, `cycle`, `doctor`, `halt-all`, `pin-common`, `restore-sessions`, `ls-json`, `optimize-prompt`, `projects`
+ - `gitmap_os` (`os` extensions): `optimize-update` (`--only`/`--skip`/`--clean-xcode`/`--expand-blast-radius`), `cargo-target`, `clean-stray`, `gh-desktop-sync`, `clean`, `status`
+ - `gitmap_bug_record`: Defect recording, stack-trace telemetry, 4-part RCA, and `CalculateRcaScore` stats in `.gitmap/bugs.db`.
+   - `{"action": "list"}` — list defects in active repo
+   - `{"action": "create", "title": "...", "stackTrace": "...", "errorCode": "..."}` — record defect with stack-trace origin frame extraction
+   - `{"action": "rca", "id": "BUG-gitmap-1", "rootCause": "...", "evidence": "...", "fixPlan": "...", "verification": "...", "rcaState": "completed"}` — attach/update 4-part RCA (`new`, `review`, `completed`)
+   - `{"action": "stats"}` — inspect aggregate defect, stack-trace, telemetry, and average RCA score metrics
+ - `gitmap_cloudstrike`: CrowdStrike Falcon Event ID 3 detections, Devin CLI session correlation, Game Bar AppX toggle, and `cloudstrikedb` queries (`isDryRun = true` default).
+   - `{"action": "status"}` — inspect Falcon sensor & Devin log availability
+   - `{"action": "scan", "isDryRun": true}` — scan recent detections safely
+   - `{"action": "correlate", "window": 90}` — correlate detections with Devin sessions
+   - `{"action": "gamebar", "gamebarAction": "disable", "isDryRun": true}` — preview Game Bar AppX toggle
+ - `gitmap_db`: Read-only SQLite Split-DB inspection across core (`master`, `pipeline`, `heatmap`, `tasks`, `agy`, `remediation`, `cgsync`, `installation`, `prompt`) and domain aliases (`bug`, `cloudstrike`, `muse`, `vmware`, `agyopt`, `cursormem`, `agyintel`, `webform`, `webauto`, `jira`, `nexus`), including `stats` and `query` export formats (`json`, `csv`, `md`).
+   - `{"action": "stats", "db": "bug"}` — summarize table/row/byte stats
+   - `{"action": "query", "db": "cloudstrike", "sql": "SELECT * FROM InvestigationRun LIMIT 10", "format": "md"}` — query and export as Markdown/CSV/JSON
+ - **External `setup` Read-Only Rule:** Never invoke `gitmap_repo`, `gitmap_cg`, or `gitmap_commit` against external `setup` (`lxdc/setup`) unless explicitly requested by the user.
```
