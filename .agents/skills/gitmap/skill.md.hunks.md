# AI Merge Hunk Packet: `skill.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ | ❌ Running legacy `29-cloudstrike-logs/` scripts or raw CrowdStrike / Game Bar AppX queries | ✅ `gitmap cloudstrike <status\|scan\|correlate\|history\|ls\|export\|inspect\|investigate\|commands\|gamebar\|setup\|doctor>` (aliases: `cloud-strike`, `csl`, `falcon`) & MCP `gitmap_cloudstrike` | Native Go Falcon Event ID 3 correlation, Devin session matching, Game Bar AppX toggle (safe `isDryRun = true` default), and `cloudstrikedb` Split-DB persistence. |
+ | ❌ Legacy `conversation_repository.py` or manual Devin `.jsonl` / Copilot `chatSessions/*.json` parsing | ✅ `gitmap cursor <list\|extract\|export\|transition\|analytics> [--format devin-jsonl\|copilot-json]` & MCP `gitmap_cursor` | Native Go stream parsing, `devin-jsonl` / `copilot-json` export, any-to-any tool transitions, and unified cross-tool analytics (`cursor`, `antigravity`, `devin`, `copilot`). |
+ | ❌ Manual bug tracking or un-scored defect notes | ✅ `gitmap bug record --title "..." [--stack-trace "..."]`, `gitmap bug rca <id>`, `gitmap bug stats` & MCP `gitmap_bug_record` | Structured `ErrorsTelemetry` + origin frame extraction, 4-part RCA lifecycle (`RcaStateType`), and deterministic `CalculateRcaScore` telemetry in `.gitmap/bugs.db`. |
+ | ❌ Ad-hoc SQLite queries or manual CSV/Markdown table dumps on domain DBs | ✅ `gitmap db stats [--db <alias>]`, `gitmap db query "<SQL>" --db <alias> --format json\|csv\|md --out <file>` | Read-only Split-DB stats and multi-format exports across domain aliases (`bug`, `cloudstrike`, `muse`, `vmware`, `agyopt`, `cursormem`, plus core aliases). |
+ | ❌ Legacy `muse.py` injection or manual CDP inspection without Web UI telemetry | ✅ `gitmap muse inject` & Muse Web UI (`/muse`, `/api/muse/status`, `/api/muse/chats`, `/api/muse/inject`, `/api/muse/doctor`) | Unified React UI + Go HTTP API for fleet account status, cached IndexedDB chats, and SHA-256 deduplicated prompt injection. |
+ | ❌ Ad-hoc GitLab release packaging or unverified manual binary replacement | ✅ `scripts/deploy-gitlab.ps1`, `scripts/deploy-gitlab.sh`, `03-ai-scripts/78-gitmap-gitlab-deploy.py`, `gitmap update --url <manifest-url>`, `gitmap self-update --url <manifest-url>`, `gitmap self-deploy` | Enforces version gate, `.zip` + `.7z.*` chunking, `binary-info.json` + HTTP 200 verification, custom manifest URL updates, and atomic self-deploy with `.old` rollback. |
+ | ❌ Writing, committing, or syncing into external `setup` (`lxdc/setup`) | ✅ Strictly read-only unless explicitly requested by user (`IsNonOwnedRepo` & `EXCLUDED_REPOS = {"setup", "lxdc/setup"}`) | Prevents accidental writes or template propagation into external `setup` repo during `gitmap sync` or `03-ai-scripts/76-sync-shared-from-gitmap.py`. |
+ | ❌ Ad-hoc scripts or manual deletes across `.ai-memory/` and `02-spec/` | ✅ `gitmap consolidate <audit\|plan\|prompt\|apply\|verify>` (`aimem`, `ai-memory`, `compact-memory`) | Pure-Go `consolidatedb` Split-DB compaction, backup-gated `--execute` guard, protection locks, `what-to-read <= 25 KB` trimmer, and code-vs-spec drift probes. |
+ - ❌ **BANNED:** Markdown image embeds with absolute paths or `file://` URIs (`/<user>/.../shot.png` or `file:///<drive>/...`)
+ 27. **Native Cross-Platform Replacement for Legacy Repo-Cache Python/PowerShell Automation (`Spec 538`):**
+ Never shell out to legacy Python or PowerShell scripts (`manage-vm.ps1`, `migrate-cursor-memories-conversations.py`, `muse.py`, `optimize_update.py`). Use the native cross-platform (Windows + Linux + macOS) Go subcommands and their matching MCP tools (`gitmap_os`, `gitmap_agy`, `gitmap_cursor`, `gitmap_muse`, `gitmap_vmware`):
+ - **OS Optimization & Hygiene:** `gitmap os optimize-update [--only|--skip|--clean-xcode|--expand-blast-radius|--max-age-days 20]`, `gitmap os cargo-target`, `gitmap os clean-stray`, `gitmap os gh-desktop-sync`.
+ - **Antigravity Chat Immunity & Cycle:** `gitmap agy doctor [--fix]`, `gitmap agy clear --min-convs 2 [--execute]`, `gitmap agy restore-sessions`, `gitmap agy cycle --min-turns 20`, `gitmap agy pin-common`, `gitmap agy halt-all`.
+ - **Cursor Chat Memory & Cross-Tool Transition:** `gitmap cursor list|extract|memorize|pending|tree|verify|export|transition|serve|fetch|repair|prune`.
+ - **Muse Automation, 2FA/OTP & Pins:** `gitmap muse status|ls|inject|pa|send-ssh|poll-ssh|register-ssh|quota|sync-permissions|harvest-websites|approve|login|onboard|pin|verify-shortcuts|doctor|heal|add-account`.
+ - **VMware Standalone, Linked Clones & Snapshot Repair:** `gitmap vmware orchestrate|provision-all|vdisk|clone|compact|archive|audit|repair|verify|full-fix|history|ls --tree`.
+ 28. **Spec 539 Subsystems, GitLab Deployment & External `setup` Read-Only Invariant (`Spec 539`):**
+ - **Permanent External `setup` Read-Only Rule:** Never write to, commit to, push to, or sync into the external `setup` repository (`lxdc/setup`) unless explicitly requested by the user. Both `IsNonOwnedRepo` (`cli/cmdsync/boundary.go`) and `EXCLUDED_REPOS = {"setup", "lxdc/setup"}` (`03-ai-scripts/76-sync-shared-from-gitmap.py`) reject `setup` targets by default.
+ - **CloudStrike (`gitmap cloudstrike`, aliases: `cloud-strike`, `csl`, `falcon`):** Inspect CrowdStrike Falcon Event ID 3 detections, correlate blocked PowerShell runs with Devin CLI sessions, manage Xbox Game Bar AppX state, and persist runs in `cloudstrikedb` (`status|scan|correlate|history|ls|list|export|inspect|investigate|commands|gamebar|setup|doctor`). Matching MCP tool: `gitmap_cloudstrike` (mutating actions default to `isDryRun = true`).
+ - **Devin CLI `.jsonl` & VS Code Copilot `chatSessions/*.json` (`gitmap cursor`):** Run `gitmap cursor analytics` for unified cross-tool conversation metrics (`cursor`, `antigravity`, `devin`, `copilot`) and `gitmap cursor export|transition --format devin-jsonl|copilot-json` (MCP `gitmap_cursor`).
+ - **Bug Telemetry, 4-Part RCA & Weighted Scoring (`gitmap bug`):** Capture stack traces via `gitmap bug record --title "..." --stack-trace "..." [--telemetry "..."]`, attach/inspect 4-part RCA via `gitmap bug rca <bug-id> [--root-cause ...] [--evidence ...] [--fix ...] [--verify ...] [--state new|review|completed]`, and inspect aggregate telemetry/scores via `gitmap bug stats` (MCP `gitmap_bug_record` actions `rca`, `stats`).
+ - **Split-DB Stats, Export Formats & Domain Aliases (`gitmap db`):** Run `gitmap db stats [--db <alias>] [--json]` for non-destructive table/row/size telemetry and `gitmap db query "<SQL>" --db <alias|path> --format table|json|csv|md [--out <file>]` across core and domain aliases (`bug`, `cloudstrike`, `muse`, `vmware`, `agyopt`, `cursormem`).
+ - **Muse Web & React UI (`/muse`, `/api/muse/*`):** Inspect Muse fleet accounts, cached IndexedDB chats, and run `gitmap muse inject` via the React UI page `/muse` (`src/pages/MuseAutomation.tsx`) backed by `GET /api/muse/status`, `GET /api/muse/chats`, `POST /api/muse/inject`, and `POST /api/muse/doctor`.
+ - **GitLab Deployment & URL Self-Update:** Deploy release bundles (`version.json` gate, `.zip` + `.7z.*` chunks, `binary-info.json`, `install.ps1`/`install.sh`, REST API fallback, HTTP 200 verification) via `scripts/deploy-gitlab.ps1`, `scripts/deploy-gitlab.sh`, and `03-ai-scripts/78-gitmap-gitlab-deploy.py`. Update binaries from custom manifests via `gitmap update --url <manifest-url>` / `gitmap update --manifest-url <url>` / `gitmap self-update --url <manifest-url>`, and build/swap locally with `gitmap self-deploy` (atomic swap, `--version` check, automatic `.old` rollback).
+ 29. **5-Minute Antigravity Manager / Antigravity Tools Watchdog & Reasoning Decision Tree (`Spec 554` / `Spec 760`):**
+ - Manage and inspect the host-safe 5-minute OS watchdog scheduler (`AntigravityManagerWatchdog` on Windows Task Scheduler `/IT`, `com.antigravity.manager.watchdog` LaunchAgent on macOS, `antigravity-manager-watchdog.timer` on Linux) using `gitmap agm watchdog <status|run|tick|install|uninstall|enable|disable|daemon|logs> [--dry-run] [--json] [--interval 5m] [--limit 10]` (plus `agm watchdog ...` and `agm-ui watchdog-tick --source scheduled_task_5m`).
+ - The pure Reasoning Decision Tree verifies all criteria before auto-launching `Antigravity Manager` or `Antigravity Tools`: enabled check -> taskbar / healthy tray UI absence (excluding bare `agm.exe` CLI and `watchdog-tick` workers) -> prior startup recorded (`has_started`) -> not cleanly closed by user (`!user_closed`, immune to deploy `WM_CLOSE` via `agm_deploy_marker.json`) -> no deploy/build lock in progress -> branches cleanly between `restart_after_deploy` (deploy/hash/mtime/version update detected) and `restart_after_unexpected_exit` (no update detected, unexpected crash/kill recovery).
+ - Every tick logs structured JSONL (`logs/watchdog_decisions.jsonl`) and readable tree (`logs/watchdog.log`) under host `<agm-data-dir>`; every actionable recovery or backoff records a Markdown Reasoning Decision Tree notification row inside `notifications/category-system-update.db` (or `category-error-alert.db`).
+ - `gitmap daemon run` throttles and evaluates `EvaluateWatchdogIfDue(5m)` inside `PollFunc`, and `gitmap agm install/update` wraps swaps with `MarkDeployStarted`/`MarkDeployCompleted`.
+ 30. **Spec 555 Pure-Go Parity, WebAuto CDP, MCP Probe & Setup Toolchain (`Spec 555`):**
+ - **MCP Probe & `_npx` Repair:** `gitmap mcp probe [--timeout 12s] [--json]`, `gitmap mcp repair [--prewarm] [--dry-run]`, `gitmap mcp prewarm [--timeout 45s] [--dry-run]` (also `gitmap_webauto` `probe-mcp`/`prewarm-npx`). Healthy `_npx` hash directories are preserved during `gitmap os clean`.
+ - **WebAuto Browser Automation (`webauto` Split-DB):** `gitmap webauto`, `gitmap gmail-web`, `gitmap outlook-web`, `gitmap fb-auto` (`--dry-run` default, `--execute`/`--apply` for mutations, `--dock` for `TrustedHTML`-safe Shadow DOM docks) + MCP `gitmap_webauto` (`webauto`).
+ - **Setup Toolchain CLI & MCP (`CGO_ENABLED=0`):**
+   - `gitmap sslfix` (`ssl-fix`) / `gitmap_sslfix`: Enterprise CA export, `.pfx`/`.pem` bundle, `.npmrc` injection, port cleanup, TLS verify.
+   - `gitmap report` / `gitmap_report`: Multi-format `ReportDocument` renderer (Terminal, MD, JSON, JSONL, YAML, HTML) + `error-chain`.
+   - `gitmap jira` / `gitmap_jira` (`jira` Split-DB): OAuth 2.0 PKCE, REST v2/v3, ADF parser, `.ai-memory/jira/` export.
+   - `gitmap gradle` / `gitmap_gradle`: Wrapper/build diagnostics, fixer, Maven `pom.xml` to Groovy/Kotlin DSL converter.
+   - `gitmap nexus` / `gitmap_nexus` (`nexus` Split-DB): Nexus v3 REST client, `--offline` SQLite cache, secret masking, `.npmrc`/`pip.ini` generation.
+   - `gitmap sonar` / `gitmap_sonar`: Static AST/line scanner (`S1186`/`S1192`/`S106`), Quality Gate, `sonar-project.properties`, Cobertura `coverage.xml`.
+   - `gitmap testast` (`test-ast`, `vtest`) / `gitmap_testast`: AST test discovery, VTest runner, Playwright/Vitest codegen.
+   - `gitmap nosleep` (`os nosleep`) & `gitmap mic` (`os mic`) / `gitmap_cloudstrike` (`nosleep`/`mic`), `gitmap webform <export-py|replay|recording-report>`, `gitmap errors chain`, `gitmap bug score`, and `gitmap cloudstrike --requests --commands --gamebar-logs`.
+ 31. **Setup Parity & Repo-Cache Go Ports (`gitmap inbox`, `templates py`, `read-ai`, `cbm`, `pull deploy`):**
+ - **Branch & Pull Automation:** `gitmap create-branch-from-master <branch>` (alias `cbm`, `branch create-from-master`) creates a clean branch from fast-forward synced `master`/`main` while preserving `.ai-memory` and syncing `.gitignore`. `gitmap pull deploy [<repo>]` pulls fast-forward updates, runs local deployment/build scripts, and syncs skills.
+ - **Multi-Agent Chat Transfer & `.ai-memory` Read (`gitmap <devin|agy|copilot|opencode>` & `gitmap read-ai`):** Supports `read`, `rename`, `files`, `export` (`export-chat`), `export-all-chat`, `import`, and `import-all-chat` (`.zip` with SHA-256 `manifest.json` + Zip-Slip protection, `.json`, `.jsonl`, directory), plus MCP `gitmap_chat_session`.
+ - **Sequential Python Starter (`gitmap templates py` / `gitmap py init`):** Scans `--dir` for `<NN>-*`, increments `max(NN)+1`, normalizes kebab-case slug, and scaffolds a full Split-DB / Playwright / LF / `<=15`L-fn Python project with `run.ps1`, `run.sh`, `config/config.seed.json`, and AST-enforced `tests/test_smoke.py`.
+ - **Inbox Automation `22`/`23` (`gitmap inbox <gmail|outlook>` & MCP `gitmap_inbox`):** Staged `DRAFT` -> `APPROVED` -> `APPLIED` plans (`plan`, `approve-plan`, `apply-plan`), `150`-day WAL retention purge, `profiles`, SemVer `seed-config`, `audit-onboarding`, `labels`/`categories`/`rules`/`overlay`/`cleanup`/`export-sample`/`analyze-sample`/`history`/`undo`/`report`, `--incognito` zero-cookie unsubscribe launcher, and Outlook live `[role='switch']` IMAP toggle.
+ - **Notepad++ DarkMode & WebView2 (`gitmap notepad theme-add`):** Installs `style-dark.css`, `NppMarkdownPanel.ini`, `markdown._preinstalled_DM.udl.xml`, WebView2 data directory, `darkTabUseTheme="yes"`, `npcShow="hide"`, `rightWidth="520"`, `--clean-scratch`, and `--all-instances`.
+ - **Jira Multi-Auth, CloudStrike & WebForm Recorder:** `gitmap jira` supports `--email`+`--api-token`/`--basic`, `--cookie`, `--pat`, OAuth 2.0 PKCE, auto-failover with `lastStrategy`, comma/URL batching, `--only-parent`, and `--file`; `gitmap cloudstrike --no-color` toggles ANSI on bordered `REQUEST` panels; `gitmap webform list|sequences` inspects saved blueprints and detected repetitive sequences.
+ 32. **Plan 568 Terminal Examples (Multi-IDE Skills, Embedded CG, Containers, Generic Recorder, cPanel, Mind-Map, Presentations, Jira, Conflicts, VMware & Bug API):**
+ # Multi-IDE skill deployment (host Antigravity + isolated instances + Cursor/Devin/Copilot/OpenCode/JetBrains)
+ gitmap skills deploy --targets all --global --dry-run --json
+ gitmap skills deploy --targets all --global --workspace
+ gitmap skills expose gitmap all
+ # Self-contained Coding Guidelines & static checks
+ gitmap cg check --json
+ gitmap cg test --path . --json
+ gitmap cg diff
+ gitmap cg upgrade --dry-run
+ # Embedded UI & GitLab self-update
+ gitmap update --dry-run --json
+ gitmap self-update --dry-run --json
+ # Containers & Podman/Docker + Beyond Compare
+ gitmap install podman --init-machine
+ gitmap install bc --configure-git
+ gitmap container status
+ gitmap container doctor
+ # Generic Per-Project Recorder, Datasets, Loops & Chaining
+ gitmap webform project ls
+ gitmap webform record --project acme --url https://example.com
+ gitmap webform replay --project acme --dataset data.csv
+ gitmap webform chain run --entry acme#login
+ # cPanel Automation & Upload (memory-only cookies)
+ gitmap cpanel help
+ gitmap cpanel upload --zip app.zip --remote-dir public_html --dry-run
+ gitmap cpanel deploy-wp --domain example.com --dry-run
+ # Mind-Map & Presentations + PDF Export
+ gitmap present create --title "Demo Deck" --theme tokyo-night
+ gitmap present serve --port 8095
+ gitmap present export-static --deck demo --out ./dist-deck
+ gitmap present export-pdf --deck demo --out ./demo.pdf
+ # Jira Write, Comments, Download & PR/MR Bridge
+ gitmap jira create --project PROJ --dry-run
+ gitmap jira comment list PROJ-123
+ gitmap jira download PROJ-123
+ gitmap jira pr ls
+ # Conflict Engine (8 Branch Checks, 11 Solvers, Split-DB Snapshot Vault) & Pull Freshness
+ gitmap conflict predict --base main
+ gitmap conflict compare main
+ gitmap resolve snapshots
+ gitmap pull check-latest
+ # VMware Disk/Network, Error Remediation & Repo-Cache Parity
+ gitmap vmware hdd status
+ gitmap vmware net status
+ gitmap errors --last 5
+ gitmap backup verify-live
+ gitmap md extract --input spec.pdf --out ./spec.md
+ # Universal Bug Recorder & bug-reporting-api Sync
+ gitmap bug auth --status
+ gitmap bug auth whoami --json
+ gitmap bug auth switch --mode personal|fleet
+ gitmap bug auth policy --require-personal=true|false
+ gitmap bug provision-gitmap --dry-run
+ gitmap bug fleet-cred export --recipient-pub <node.pub> --out gitmap-bug-fleet.gmenc
+ gitmap bug fleet-cred import --in gitmap-bug-fleet.gmenc
+ gitmap bug push --company acme --product web --zip --dry-run
+ gitmap bug pull --company acme --product web
+ gitmap bug resolved --company acme --product web
+ gitmap bug sync --company acme --product web --dry-run
+ gitmap bug mark-resolved --id 42 --status resolved --released-in v2.29.0
+ # Zero-Secret RSA-4096 Credential Vault & Multi-Machine Remote Errors (Plan 571)
+ # TOTAL BAN on passing plaintext passwords, emails, or cpsess tokens via AI/MCP/CLI argv.
+ # Use profileRef only from AI/MCP; enroll secrets via masked TTY (`gitmap cred set`).
+ gitmap cred list --json
+ gitmap cred set <profileRef>
+ gitmap cred export-system --json
+ gitmap cred export --out system-vault.gmenc
+ gitmap cred import --in system-vault.gmenc
+ gitmap errors push --unsynced --json
+ gitmap errors pull --limit 20 --json
+ gitmap errors investigate <errorUuid> --json
+ gitmap errors remote-stats --json
+ gitmap errors remote-resolve <errorUuid> --note "fixed"
+ # Parallel Multi-Query Batch AUM Search (Plan 573)
+ # Replaces chained `gitmap aum search ...; echo "---TRACK---"; gitmap aum search ...` calls.
+ # Runs concurrently in one process with single-flight directory walk caching and ---LABEL--- grouping.
+ gitmap aum batch "BE::caliper-pitch-t110@BE" "SCRIPTS_TRACK::caliper-pitch-t110@scripts" "SRC_TRACK::caliper-pitch-t110@src" "EXISTING_ENUMS::class VisionTool@BE" "EXISTING_ENUMS::ToolCodeType@BE" "EXISTING_ENUMS::ToolCodeType@src"
+ gitmap msearch --pattern "caliper-pitch-t110" --dirs "BE,scripts,src" --json
+ # MCP tool: gitmap_aum_batch (accepts queries JSON array or newline/semicolon-separated specs, or pattern + dirs)
+ # Standalone Multi-Instance Orchestration & Loop Runtime (Plan 582)
+ # Pure-Go direct CDP + SQLite + transcript harvester (zero AGM runtime dependency).
+ gitmap orchestrate ls --project gitmap --json
+ gitmap orchestrate instances --json
+ gitmap orchestrate send --instance exec-i --new-chat --wait --prompt "Audit cli/cmdloop"
+ gitmap orchestrate relay --from-instance plan-i --to-instance exec-i --stage-role execute --new-chat --wait
+ gitmap orchestrate chain --prompt "Audit" --stage "scan:p1:Scan repo" --stage "fix:e1:{{prev_output}}"
+ gitmap orchestrate run --plan-instance p1 --execute-instance e1 --verify-instance v1 --blueprint --replan-on-fail --prompt "Ship feature"
+ gitmap orchestrate pause|stop|cancel|resume|watch --session <id>
+ gitmap loop ls --json
+ gitmap loop instances --json
+ gitmap loop run|step|resume|watch <workflowId> [--detach] [--auto-launch] [--from-start]
+ gitmap loop start <workflowId> --wait|--detach
+ gitmap loop retry <workflowId> --from-start
+ # MCP tools: 41 gitmap_loop_* + 16 gitmap_orch_* (57 total); see gitmap-loop-and-orchestration skill.
```
