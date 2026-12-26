# AI Merge Hunk Packet: `readme.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ > **Reference Version:** 1.1.0
+ This directory provides the canonical reference architecture for autonomous, cross-platform Python task automation. Whenever an AI or engineer is tasked with building an automated task—such as Windows audio troubleshooting, VMware network resets, application cache cleanup, OS disk space optimization, account provisioning, or browser/CDP UI automation—this directory serves as the executable blueprint.
+ │       • Argparse CLI (--pipeline-config / --flow-config)    │
+ │       • Top-Level Error Unwrapping & ExitCodeType Exit      │
+ │  task_runner & xpath_engine  │ │   scripts/task_logger.py   │
+ │ • Config-Driven JSON Flows   │ │ • Structured logs/task.log │
+ │ • Occlusion & Hydration Gate │ │ • JSON Audit Telemetry     │
+ 1. **Leaf Error Sovereignty:** Leaf functions in `scripts/task_runner.py` and `scripts/xpath_flow_engine.py` return `Result[T]`. They NEVER call `sys.exit()` or swallow exceptions.
+ 3. **Zero Magic Strings:** All strings (actions, categories, exit codes, flow actions, verification modes, badges, paths, packages) derive from enums ending in `Type` or constant classes.
+ 4. **Config-Driven Browser & XPath Automation:** All page URLs, page signatures, ordered XPath locators, `overlayAvoidTexts`, and wait/polling timings reside in `config/xpath-flows.json` (never hardcoded in Python).
+ 5. **Strict Hygiene Invariants:** Every function $\le 15$ lines, every file $\le 200$ lines, positive booleans (`is_*`, `has_*`), zero nested `if` statements, 100% UNIX LF (`\n`, 0 CRLF).
+ ├── config/
+ │   ├── env.ini                     # Cross-platform environment variables (${WORK} dynamic paths)
+ │   ├── pipeline.json               # Pluggable pipeline step configuration (GitMap data/attributes)
+ │   └── xpath-flows.json            # Config-driven Page -> Flow -> Ordered XPath & wait contract
+ │   ├── env_config.py               # Dynamic INI loader and ${WORK} interpolation
+ │   ├── lazy_regex.py               # Cached lazy regex compiler
+ │   ├── pipeline_engine.py          # Configurable JSON pipeline step orchestrator
+ │   ├── step_protocol.py            # IPipelineStep protocol and StepContext/StepOutput
+ │   ├── steps/
+ │   │   ├── __init__.py
+ │   │   ├── sample_fix_step.py      # Sample cleanup IPipelineStep implementation
+ │   │   └── xpath_flow_step.py      # IPipelineStep adapter executing config/xpath-flows.json
+ │   ├── xpath_cdp_helpers.py        # Monotonic CDP IDs, frame correlator, HTTP(S) URL & JS helpers
+ │   ├── xpath_flow_engine.py        # Overlay-safe XPath engine, React setters & config loader
+ │   └── cli_dispatcher.py           # Argparse CLI with pipeline, run-flow, history & suggestions
+ ├── tests/                          # Automated unit test suite (pure standard library)
+    - Replicate the topology: `config/`, `conversation/`, `logs/`, `scripts/`, `run.ps1`, `run.sh`, `what-to-read.md`, `readme.md`.
+    - In `scripts/core_constants.py`, declare domain constants (registry keys, service names, file paths, CDP/XPath thresholds).
+ 3. **Declare Browser Flows in JSON (`config/xpath-flows.json`):**
+    - For any web, Electron, or CDP browser UI automation, define `pages`, `flows`, `orderedXpaths`, `overlayAvoidTexts`, `waitBeforeMs`, `waitAfterMs`, `timeoutMs`, and `verificationXpaths` in `config/xpath-flows.json` using GitMap's `data`/`attributes` lower-camelCase schema (zero underscores in keys).
+ 4. **Implement Modular Handlers:**
+    - In `scripts/task_runner.py` or `scripts/steps/*.py`, implement discrete steps $\le 15$ lines each.
+ 5. **Wire the CLI Dispatcher:**
+    - In `scripts/cli_dispatcher.py`, map the new actions, `--flow-config`, `--page-id`, `--flow-id`, and `--pipeline-config`.
+ 6. **Verify Locally:**
+    - Test `./run.ps1 run-flow --category browser-automation --flow-config config/xpath-flows.json --dry-run`.
+ 1. **SQL Statements in Enums (`scripts/sql_types.py`):** Every SQL statement is declared as an enum member of `TaskSqlType`.
+ 2. **Interface Protocol (`scripts/task_repository.py`):** `ITaskRepository(Protocol)` defines intention-named methods: `record_task()`, `list_latest()`, `list_by_category()`.
+ 3. **Monadic Error Handling:** All SQLite errors are caught inside `SqliteTaskRepository` and surfaced as `Result.fail(AppError(AppErrorCodeType.DATABASE_ERROR, ...))`.
+ 1. **Unicode Safety:** Executes with `errors="replace"` to prevent Windows `UnicodeDecodeError`.
+ 2. **Timeout Enforcement:** Captures timeout events gracefully, returning `SubprocessResult(is_timeout=True)`.
+ ## 4.3 Config-Driven Browser/CDP XPath Flow Engine (`scripts/xpath_flow_engine.py`)
+ Every browser, Electron, or CDP UI workflow runs through `XPathFlowEngine` and `config/xpath-flows.json`:
+ 1. **GitMap JSON Schema (`config/xpath-flows.json`):** Uses `data`/`attributes` envelope with lower-camelCase keys and zero underscores (`orderedXpaths`, `waitBeforeMs`, `waitAfterMs`, `pollIntervalMs`, `timeoutMs`, `overlayAvoidTexts`, `isCritical`).
+ 2. **Hydration & Interactability Gates:** Verifies `document.readyState === 'complete'`, non-zero bounding rectangle, `!el.disabled`, `aria-disabled !== 'true'`, `display !== 'none'`, `visibility !== 'hidden'`, and `opacity > 0.05`.
+ 3. **Overlay Occlusion Avoidance (`document.elementFromPoint`):** Calls `scrollIntoView({block: 'center'})` and hit-tests center plus 4 safe interior probes against `overlayAvoidTexts` (`["learn more", "privacy policy", "terms of service"]`) so floating pills never intercept clicks.
+ 4. **React Controlled Input Setters:** Invokes native `HTMLInputElement.prototype` / `HTMLTextAreaElement.prototype` value descriptor setters, resets `_valueTracker`, dispatches `input` + `change`, and asserts `el.value === target`.
+ 5. **ID-Correlated CDP & HTTP(S) Guards:** `next_cdp_request_id()`, `cdp_recv_matching()` (draining unsolicited frames until deadline instead of exiting on first `None`), `quote_xpath_literal()`, and `is_valid_http_url()` (preventing invalid launch targets like `--app=Main chat`).
+ 6. **Zero Fake Success:** Checks `verificationXpaths` via `VerificationModeType` (`any_present`, `all_present`, `none_present`) and returns `AppErrorCodeType.VERIFICATION_ERROR` or `OVERLAY_BLOCKED_ERROR` on failure.
+ # Execute automated unit test suite
+ # Execute declarative pipeline from config/pipeline.json
+ ./run.ps1 pipeline --pipeline-config config/pipeline.json --dry-run
+ # Execute config-driven XPath flow from config/xpath-flows.json
+ ./run.ps1 run-flow --category browser-automation --flow-config config/xpath-flows.json --flow-id signInAndOpenSettings --dry-run
+ # Safely simulate cleanup with verbose logging
+ ./run.ps1 purge --category os-optimization --target ./temp --dry-run --verbose
+ - [ ] Browser/CDP flows read URLs, XPaths, `overlayAvoidTexts`, and waits exclusively from `config/xpath-flows.json`.
```
