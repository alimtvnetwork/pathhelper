# AI Merge Hunk Packet: `skill.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+   Autonomously execute any operating system, configuration, troubleshooting, Playwright browser/form UI automation (NEVER Selenium), Google Drive batch fetch, or maintenance task using a standalone, task-scoped Python execution engine (v3.0.0 — Folder-21 Architecture). Scaffolds sequential folders (XX-<slug>/) with optional external --profile-dir data isolation, cross-platform launchers (run.ps1/run.sh), modular Python scripts (functions <= 15 lines, files <= 200 lines, strongly typed enums, positive booleans, 0 nested ifs), non-swallowed stack-trace AppError/Result[T], DRY json_utils, PlaywrightSession with elementFromPoint occlusion guards, React/readonly input setters & ARIA comboboxes, includeFlow cycle-guarded config/xpath-flows.json, Drive batch downloading, Playwright A4 PDF export & apply-answers, and offline tests/.
+ When an autonomous AI agent is tasked with **ANY** software, browser UI, or system task:
+ - Account creation, **Playwright (`sync_playwright`, NEVER Selenium/WebDriver)** portal/form automation, public Google Drive batch downloading, A4 HTML/PDF packet export, Windows sound/audio device troubleshooting, VMware network adapter repairs, WhatsApp desktop glitches, OS disk space optimization, cache cleanup, debug build artifact removal, software installation, or background service management;
+ - The AI **MUST NEVER** execute ad-hoc, unstructured shell snippets, Selenium/WebDriver scripts, hardcoded inline XPaths/URLs, swallowed malformed-JSON `except` blocks, or blind `time.sleep()` automation fallbacks;
+ - The AI **MUST ALWAYS** construct a self-contained, task-scoped folder (`XX-<slug>/`), support external `--profile-dir` isolation, externalize browser/UI selectors, `includeFlow` chains, pages, steps, and wait budgets into `config/xpath-flows.json`, generate cross-platform shell launchers (`run.ps1` and `run.sh`), author modular Python scripts adhering to grounded coding standards with stack-trace-preserving `AppError` / `Result[T]` + `json_utils.py`, provide an ergonomic CLI interface with `--dry-run`, `--profile-dir`, `--headed`, `--flow-config`, `audit-summary` / `apply-answers`, include offline `tests/`, and document the entire change history in `readme.md` and `what-to-read.md`.
+     │   ├── xpath-flows.json      # Config-driven Page -> Flow -> Ordered XPath & wait rules
+     │   ├── app_errors.py         # Monadic Result[T] & AppError with call-stack capture (zero swallowing)
+     │   ├── json_utils.py         # DRY strict load_json_dict, write_json_file & envelope unwrap
+     │   ├── core_constants.py     # Immutable constants including XPathFlowConstants & Playwright defaults
+     │   ├── core_enums.py         # Strong typed enums (ActionType, FlowStepActionType, VerificationModeType, etc.)
+     │   ├── env_config.py         # Cross-platform INI parser, --profile-dir & ${WORK} os.environ loader
+     │   ├── steps/                # Modular repair & XPath step classes (sample_fix_step.py, xpath_flow_step.py)
+     │   ├── sql_types.py          # PascalCase SQL statements encapsulated in enums
+     │   ├── task_repository.py    # SQL Repository Pattern (ITaskRepository & SqliteTaskRepository)
+     │   ├── task_logger.py        # Structured dual console/file logging with stackTrace capture
+     │   ├── playwright_session.py # Playwright Chromium/Chrome launcher with channel fallback
+     │   ├── playwright_dom_guards.py # elementFromPoint occlusion, React/readonly setter & comboboxes
+     │   ├── xpath_flow_engine.py  # Config-driven Playwright XPath engine (includeFlow + DryRun adapter)
+     │   ├── drive_asset_downloader.py # Concurrent public Drive file/folder asset downloader
+     │   ├── audit_pdf_exporter.py # Standalone HTML, Playwright A4 PDF & shorthand apply-answers
+     │   ├── cli_dispatcher.py     # Argparse CLI (--profile-dir, --headed, --flow-config, --flow-id)
+     ├── tests/                    # Offline unit tests verifying errors, JSON & includeFlow rules
+ 3. **Strongly-Typed Enums:** All actions, categories, exit codes, flow actions, verification modes, and selector strategies derive from `BaseParsableEnum` / `IntEnum`. Zero magic strings or raw exit integers.
+ 4. **Positive Booleans Only:** All boolean variables, parameters, and flags must use `is_*` or `has_*` prefixes (e.g. `is_dry_run`, `has_cache`, `is_critical`). Zero negative booleans.
+ 5. **Zero Nested Ifs:** Flatten all conditionals with guard clauses and early returns. Never invoke functions directly inside `if` headers; bind predicates to `is_*`/`has_*` variables first.
+ 7. **Pluggable Step Injection:** Modularize discrete operations into pluggable classes adhering to `IPipelineStep` and orchestrate via `config/pipeline.json` without modifying the core CLI runner.
+ 12. **Playwright-First Config-Driven Flows (`config/xpath-flows.json`):** ALWAYS use **Playwright (`sync_playwright`, NEVER Selenium/WebDriver)** for browser automation. All target URLs, page readiness signatures (`readyXpaths`, `forbiddenXpaths`), `includeFlow` reusable sub-chains, ordered XPaths (`orderedXpaths`), wait/polling budgets (`waitBeforeMs`, `waitAfterMs`, `timeoutMs`, `pollIntervalMs`), and verification rules MUST reside in `config/xpath-flows.json` adhering to GitMap's `data`/`attributes` lower-camelCase schema.
+ 13. **Overlay Occlusion, React/Readonly Setters & Comboboxes:** Before clicking or typing, wait until `document.readyState === "complete"` and `readyXpaths` are visible; hit-test `document.elementFromPoint(cx, cy)` across 5 probes against `overlayAvoidTexts`. Set inputs via `locator.fill`, readonly keyboard typing, or `HTMLInputElement.prototype` value setter + `_valueTracker` reset; select both native `<select>` and ARIA/Downshift comboboxes.
+ 14. **Zero Swallowed Errors & Stack-Trace Preservation (`json_utils.py` / `app_errors.py`):** Use `AppError.from_exception` and `capture_call_stack()` on every failure, NEVER swallow malformed JSON behind `is_missing_allowed=True`, NEVER swallow SQLite init errors, and ban synthetic fake-True returns.
+ 15. **External Profile Isolation, Drive Batch Fetch & PDF Packets:** Support `--profile-dir` (`PORTAL_PROFILE_DIR`) so engine code stays separated from site/client configs, concurrently download public Google Drive folders/files with magic-byte verification, and export standalone HTML + Playwright A4 `page.pdf()` packets with `apply-answers`.
```
