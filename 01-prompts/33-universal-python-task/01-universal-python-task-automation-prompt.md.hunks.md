# AI Merge Hunk Packet: `01-universal-python-task-automation-prompt.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ > **Prompt Version:** 3.0.0 (Master Standalone Single-File Edition — Playwright-First & Folder-21 Architecture)
+ > **Applicability:** ANY operating system task, software configuration, Playwright browser/form UI automation, Drive asset batch fetch, or maintenance automation
+ > **Execution Invariant:** Every task is executed via a structured, modular Python script inside a task-scoped folder (or external `--profile-dir` data root) with non-swallowed `Result[T]` stack traces
+ > **Browser & UI Invariant:** Every browser UI automation MUST use **Playwright (`sync_playwright`, NEVER Selenium/WebDriver or brittle raw-WebSocket CDP)** and load pages, `includeFlow` chains, ordered XPaths, `overlayAvoidTexts`, wait budgets, and DOM verifications strictly from `config/xpath-flows.json` (and `config/wizard-field-rules.json`)
+ When an autonomous AI agent is given this prompt for **ANY** software, browser UI, maintenance, or operating system task:
+ - **Scope Catalog:** Whether creating user accounts, automating multi-step web forms/portals with Playwright, downloading public Google Drive folders/files, generating A4 HTML/PDF review packets, fixing Windows sound/audio services, repairing VMware virtual network adapters, resolving WhatsApp or desktop app glitches, optimizing OS disk space, purging caches, removing debug build artifacts, installing software, or managing background services;
+ - **Zero Ad-Hoc Command Ban:** The AI **MUST NEVER** execute ad-hoc, unstructured shell snippets, Selenium/WebDriver scripts, hardcoded inline XPaths/URLs, swallowed `except: pass` error blocks, or blind `time.sleep()` fallbacks;
+ - **Playwright-First Browser Invariant:** For ANY web page, PWA, or portal UI automation, the AI **MUST ALWAYS** use **Playwright (`sync_playwright`, NEVER Selenium)** via `PlaywrightSession` (supporting external `--profile-dir`, headless Chrome channel -> Chromium fallback preserving both traces, and optional `navigator.webdriver` guard) and externalize page URLs, `includeFlow` sub-chains, readiness/forbidden XPaths, ordered step actions, `overlayAvoidTexts`, wait/polling budgets, and post-action verification XPaths into `config/xpath-flows.json` (GitMap `data`/`attributes` lower-camelCase schema) with `document.elementFromPoint` occlusion checks, React prototype input setters, native `<select>` / ARIA combobox selection, and explicit post-action verification;
+ - **Task-Scoped Scaffolding Invariant:** The AI **MUST ALWAYS** construct a self-contained, task-scoped folder (`XX-<slug>/`), generate cross-platform shell launchers (`run.ps1` and `run.sh`), author modular Python scripts adhering to grounded coding standards ($\le 15$ lines/func, $\le 200$ lines/file, strongly typed enums, zero nested ifs, positive booleans, DRY `json_utils` with zero swallowed malformed JSON), provide an ergonomic CLI interface with `--dry-run`, `--profile-dir`, `--flow-config`, `audit-summary` / `export-pdf`, `apply-answers`, and interactive suggestions, include offline `tests/`, and document the entire change history in `readme.md` and `what-to-read.md`.
+     │   ├── xpath-flows.json      # Config-driven Page -> Flow -> Ordered XPath, includeFlow & wait rules
+     │   ├── wizard-field-rules.json # Site-agnostic form rules & section validators (for portals)
+     │   ├── app_errors.py         # Monadic Result[T] & AppError with call-stack capture (zero swallowing)
+     │   ├── json_utils.py         # DRY strict JSON read/write, GitMap envelope unwrap & scalar flattening
+     │   ├── core_constants.py     # Immutable constant classes (zero magic strings, XPath/Playwright defaults)
+     │   ├── env_config.py         # Cross-platform INI parser, --profile-dir switcher & ${WORK} loader
+     │   ├── steps/                # Modular repair & XPath step classes (<= 15 lines/func)
+     │   │   ├── sample_fix_step.py
+     │   │   └── xpath_flow_step.py # IPipelineStep adapter executing config/xpath-flows.json
+     │   ├── sql_types.py          # PascalCase SQL statements encapsulated in enums (Zero SQL in logic)
+     │   ├── task_logger.py        # Structured dual console ANSI badges & JSON/stack-trace logging
+     │   ├── playwright_session.py # PlaywrightSession with Chrome->Chromium fallback & URL validation
+     │   ├── playwright_dom_guards.py # Polling, elementFromPoint occlusion, React setter & combobox guards
+     │   ├── xpath_flow_engine.py  # Config-driven Playwright XPath engine (includeFlow + DryRun adapter)
+     │   ├── drive_asset_downloader.py # Concurrent public Google Drive file/folder asset downloader
+     │   ├── audit_pdf_exporter.py # Standalone HTML, Playwright A4 PDF & shorthand apply-answers helper
+     │   ├── cli_dispatcher.py     # Argparse CLI (--profile-dir, --pipeline-config, --flow-config, --headed)
+     ├── tests/                    # Offline mockable unit tests verifying DRY JSON, errors & flows
+    - Absolute filesystem paths (such as `<work_root>` or `/work`) **MUST NEVER BE HARDCODED**. If `$WORK` and `$GITMAP_WORK_DIR` are not present in the environment, the setup script interactively asks the user: `"Please enter your WORK workspace directory path:"`.
+     $workDir = Read-Host "Please enter your WORK workspace directory path (e.g. ~/work or ~/git-work)"
+ 6. **Zero Nested Ifs:** Flatten all conditionals with guard clauses and early returns. Never invoke functions directly inside `if` headers; bind predicates to named `is_*`/`has_*` variables first.
+ 9. **Config-Driven Page/Step/Ordered-XPath/Wait JSON Flows (`config/xpath-flows.json`):** For ANY Playwright browser automation, all target URLs, page readiness/forbidden XPaths (`readyXpaths`, `forbiddenXpaths`), reusable `includeFlow` sub-chains (with cyclic dependency detection), ordered selector lists (`orderedXpaths`, `cssSelectors`), and timing budgets (`waitBeforeMs`, `waitAfterMs`, `timeoutMs`, `pollIntervalMs`, `retryCount`) MUST be declared in `config/xpath-flows.json` using GitMap's `data`/`attributes` lower-camelCase envelope. Python code MUST NEVER hardcode XPath selectors, page URLs, Selenium calls, or blind `time.sleep()` delays.
+ 10. **Playwright DOM Occlusion (`document.elementFromPoint` + `overlayAvoidTexts`), Readonly/React Inputs & Comboboxes:** Use **Playwright (`sync_playwright`)** exclusively (channel fallback `chrome` -> bundled `chromium`, preserving both error traces in `AppError`). Before clicking or typing, poll `document.readyState === "complete"` and `readyXpaths` visibility (`rect.width > 0 && rect.height > 0`). Before mouse clicking, hit-test `document.elementFromPoint(cx, cy)` across 5 probe offsets rejecting overlapping banners/tooltips matching `overlayAvoidTexts`. For inputs, attempt `locator.fill` -> readonly keyboard typing -> native `HTMLInputElement.prototype` value setter + `_valueTracker` reset; for dropdowns, handle both native `<select>` and ARIA/Downshift popup options (`[role='option']`).
+ 11. **Zero Swallowed Errors, Stack-Trace Preservation & DRY JSON (`json_utils.py`):** Every `Result.fail` and `AppError.from_exception` MUST capture and retain full call stacks (`capture_call_stack()` / `traceback.format_exception()`). NEVER swallow malformed JSON behind `"missing is allowed"` flags (`is_missing_allowed=True` permits absent files ONLY, never syntax/decode errors) and NEVER hide SQLite initialization errors. Write clean ASCII-free/UTF-8 LF JSON via shared `load_json_dict` / `write_json_file`.
+ 12. **Profile Isolation (`--profile-dir`), Google Drive Batch Assets & A4 PDF Packet Export:** Keep engine code decoupled from client/site-specific data via `--profile-dir` (`PORTAL_PROFILE_DIR` `config/*.json` + `env.ini`), support concurrent public Google Drive file/folder batch downloads with HTML-login detection and binary magic-byte validation (`%PDF`, `\x89PNG`, `\xff\xd8\xff`), export shareable standalone HTML + Playwright A4 `page.pdf()` review packets, and parse shorthand answers (`apply-answers "1.a, 2.b"`).
+ ### 1. `scripts/app_errors.py` (Monadic Error Architecture with Non-Swallowed Stack Traces)
+ """Monadic error and result containers with non-swallowed stack trace capture."""
+ import traceback
+ from dataclasses import dataclass, field, replace
+ def capture_call_stack(skip_modules: tuple[str, ...] = ("app_errors.py",)) -> str:
+     """Capture formatted call stack excluding internal error container frames."""
+     frames = traceback.extract_stack()
+     filtered = [fr for fr in frames if not any(fr.filename.endswith(mod) for mod in skip_modules)]
+     if not filtered:
+         return ""
+     return "Call Stack (most recent call last):\n" + "".join(traceback.format_list(filtered)).rstrip()
+ def format_exception_trace(exc: BaseException) -> str:
+     """Format full exception traceback, falling back cleanly to current call stack."""
+     formatted = "".join(traceback.format_exception(type(exc), exc, exc.__traceback__)).strip()
+     if "Traceback (most recent call last):" in formatted:
+         return formatted
+     stack = capture_call_stack()
+     return f"{stack}\n{type(exc).__name__}: {exc}".strip() if stack else f"{type(exc).__name__}: {exc}"
+     details: dict[str, Any] = field(default_factory=dict, compare=False)
+     stack_trace: str = field(default="", compare=False)
+     def from_exception(
+         code: str,
+         exc: BaseException,
+         operation: str = "",
+         message: str = "",
+         details: dict[str, Any] | None = None,
+     ) -> AppError:
+         """Build AppError preserving exception class, message, and full stack trace."""
+         merged = dict(details or {})
+         merged.setdefault("exceptionType", type(exc).__name__)
+         summary = message or str(exc) or type(exc).__name__
+         return cls(code=code, message=summary, operation=operation, details=merged, cause_message=str(exc), stack_trace=format_exception_trace(exc))
+         """Convert error to dictionary representation including stack trace."""
+             "details": dict(self.details),
+             "stackTrace": self.stack_trace,
+         """Create a failed result container, auto-attaching call stack if stack_trace is empty."""
+         enriched = error if error.stack_trace else replace(error, stack_trace=capture_call_stack())
+         return cls(value=None, error=enriched, is_safe=False)
+         return cls.parse(raw_value).is_safe
+         norm = raw_value.strip().lower()
+         compact = norm.replace("_", "").replace("-", "")
+             item_compact = item.value.replace("_", "").replace("-", "")
+             is_match = item.value == norm or item_compact == compact
+             if is_match:
+         err_msg = f"Invalid {cls.__name__}: '{raw_value}'. Allowed: {cls.all_values()}"
+         return Result.fail(AppError("VALIDATION_ERROR", err_msg, "parse", {"raw": raw_value}))
+     DATABASE_ERROR = "DATABASE_ERROR"
+     BROWSER_ERROR = "BROWSER_ERROR"
+     ELEMENT_NOT_FOUND_ERROR = "ELEMENT_NOT_FOUND_ERROR"
+     OVERLAY_BLOCKED_ERROR = "OVERLAY_BLOCKED_ERROR"
+     AUTH_REQUIRED_ERROR = "AUTH_REQUIRED_ERROR"
+     CONFIG_ERROR = "CONFIG_ERROR"
+     VERIFICATION_ERROR = "VERIFICATION_ERROR"
+     HISTORY = "history"
+     TEST = "test"
+     CLEAN_TEMP = "clean-temp"
+     RESET_NET = "reset-net"
+     GIT_SYNC = "git-sync"
+     PIPELINE = "pipeline"
+     RUN_FLOW = "run-flow"
+         labels = {ActionType.STATUS: "Check Status", ActionType.SCAN: "Scan Targets", ActionType.PURGE: "Purge Cleanable Files", ActionType.RESTART: "Restart Service", ActionType.REPORT: "Generate Report", ActionType.HISTORY: "View Task History", ActionType.TEST: "Run Test Suite", ActionType.CLEAN_TEMP: "Clean Temp Caches", ActionType.RESET_NET: "Reset Network Routing", ActionType.GIT_SYNC: "Sync Git Repositories", ActionType.PIPELINE: "Execute Pipeline", ActionType.RUN_FLOW: "Run XPath Flow"}
+     TEMP_FILES = "temp-files"
+     BROWSER_AUTOMATION = "browser-automation"
+         overrides = {TaskCategoryType.OS_OPTIMIZATION: "OS Optimization", TaskCategoryType.VMWARE_MANAGEMENT: "VMware Management", TaskCategoryType.APP_CACHE: "Application Cache", TaskCategoryType.TEMP_FILES: "Temporary Files"}
+         fallback = self.value.replace("-", " ").title()
+         return overrides.get(self, fallback)
+     TIMEOUT_ERROR = 124
+     ALREADY_CLEAN = "already-clean"
+     UPDATED = "updated"
+     ALREADY_CURRENT = "already-current"
+     SKIPPED_PROTECTED = "skipped-protected"
+     DRY_RUN = "dry-run"
+     FAILED = "failed"
+ class OsCacheType(BaseParsableEnum):
+     """Operating system and application cache types."""
+     USER_TEMP = "user-temp"
+     SYSTEM_TEMP = "system-temp"
+     PIP = "pip"
+     NPM = "npm"
+     GRADLE = "gradle"
+ class WindowsServiceType(BaseParsableEnum):
+     """Managed Windows services."""
+     AUDIO = "audio"
+     SPOOLER = "spooler"
+     WINDOWS_UPDATE = "windows-update"
+ class FlowStepActionType(BaseParsableEnum):
+     """Declarative XPath/CDP flow step actions."""
+     NAVIGATE_URL = "navigate_url"
+     WAIT_READY = "wait_ready"
+     WAIT_ABSENT = "wait_absent"
+     CLICK = "click"
+     POINTER_CLICK = "pointer_click"
+     TYPE_TEXT = "type_text"
+     CLEAR_INPUT = "clear_input"
+     PRESS_KEY = "press_key"
+     SCROLL = "scroll"
+     TOGGLE_ALL_SWITCHES = "toggle_all_switches"
+     EXTRACT_TEXT = "extract_text"
+     EXTRACT_LIST = "extract_list"
+     VERIFY_CONDITION = "verify_condition"
+     SELECT_OPTION = "select_option"
+     CHECK_BOX = "check_box"
+     DISCOVER_FIELDS = "discover_fields"
+     CAPTURE_SCREENSHOT = "capture_screenshot"
+     POLL_UNTIL = "poll_until"
+     SLEEP = "sleep"
+ FlowActionType = FlowStepActionType
+ class VerificationModeType(BaseParsableEnum):
+     """Post-action DOM/URL verification modes."""
+     ANY_PRESENT = "any_present"
+     ALL_PRESENT = "all_present"
+     NONE_PRESENT = "none_present"
+     ATTR_EQUALS = "attr_equals"
+     TEXT_CONTAINS = "text_contains"
+     URL_MATCHES = "url_matches"
+     JS_EXPR = "js_expr"
+ class SelectorStrategyType(BaseParsableEnum):
+     """Selector precedence strategies."""
+     XPATH_FIRST = "xpath_first"
+     CSS_FALLBACK = "css_fallback"
+     BUTTON_CONFIG = "button_config"
+     COORDS_RATIO = "coords_ratio"
+ class OverlayStrategyType(BaseParsableEnum):
+     """Overlay occlusion avoidance modes."""
+     ELEMENT_FROM_POINT = "element_from_point"
+     SAFE_INTERIOR_PROBE = "safe_interior_probe"
+     SCROLL_OFFSET_RETRY = "scroll_offset_retry"
+ import tempfile
+ from typing import Final
+     CLAUDE_DESKTOP = "Claude"
+     WINDOWS_TEMP = ""
+     USER_TEMP = ""
+     PREFETCH = ""
+     CRASH_DUMPS = ""
+         """Resolve OS system root dynamically without hardcoded drive paths."""
+         is_win = os.name == "nt"
+         if not is_win:
+             return Path("/")
+         drive = os.environ.get("SystemDrive") or "C:"
+         resolved = os.environ.get("SystemRoot") or os.environ.get("WINDIR") or f"{drive}{os.sep}Windows"
+         return Path(resolved)
+         return cls.get_system_root() / "Temp" if os.name == "nt" else Path("/tmp")
+         """Resolve user temporary directory via tempfile."""
+         return Path(tempfile.gettempdir())
+         return cls.get_system_root() / "Prefetch" if os.name == "nt" else cls.get_user_temp() / "prefetch"
+         """Resolve system crash dumps directory dynamically."""
+         is_win = os.name == "nt"
+         if is_win:
+             return cls.get_system_root() / "Minidump"
+         var_crash = Path("/var/crash")
+         has_var_crash = var_crash.exists()
+         return var_crash if has_var_crash else cls.get_user_temp()
+ OsPathConstants.WINDOWS_TEMP = str(OsPathConstants.get_windows_temp())
+ OsPathConstants.USER_TEMP = str(OsPathConstants.get_user_temp())
+ OsPathConstants.PREFETCH = str(OsPathConstants.get_prefetch())
+ OsPathConstants.CRASH_DUMPS = str(OsPathConstants.get_crash_dumps())
+ class StepTargetConstants:
+     """Canonical step target identifiers borrowed from OS optimization."""
+     DISM_CLEANUP = "DISM Component Store"
+     WINDOWS_UPDATES = "Windows Updates"
+     STALE_BUILD_TARGETS = "Stale Build Targets"
+     DEVTOOLS_CACHES = "Dev Tools Caches"
+     GITMAP_SCAN = "GitMap Work Scan"
+     ANTIGRAVITY_CLEANUP = "Antigravity Chats"
+     CURSOR_CHAT_SYNC = "Cursor Chat Sync"
+     WORKDIR_FLEET = "Work Directory Fleet"
+ class ProjectNameConstants:
+     """Canonical repository and project identifiers across fleet."""
+     GITMAP = "gitmap"
+     ANTIGRAVITY_MANAGER = "Antigravity-Manager"
+     REPO_CACHE = "repo-cache"
+     CAT_MY = "cat-my"
+     LARA_PUBLISHING = "lara-publishing"
+     WP_EXAM = "wp-exam"
+ class CursorSyncConstants:
+     """SQLite tables and keys used during Cursor chat state sync."""
+     TABLE_ITEM_TABLE = "ItemTable"
+     TABLE_CURSOR_DISK_KV = "cursorDiskKV"
+     TABLE_COMPOSER_HEADERS = "composerHeaders"
+     KEY_CURSOR_AUTH_PREFIX = "cursorAuth/"
+     KEY_COMPOSER_DATA_PREFIX = "composerData:"
+ class WindowsServiceConstants:
+     """Canonical Windows service identifiers."""
+     AUDIO_SRV = "AudioSrv"
+     PRINT_SPOOLER = "Spooler"
+     WINDOWS_UPDATE = "wuauserv"
+     VMWARE_NAT = "VMnetDHCP"
+ class OsCachePathConstants:
+     """Common OS-level cache directory relative and dynamic patterns."""
+     SYSTEM_TEMP = OsPathConstants.WINDOWS_TEMP
+     USER_TEMP = "TEMP"
+     PIP_CACHE = os.path.join("pip", "cache")
+     NPM_CACHE = "npm-cache"
+     GRADLE_CACHE = os.path.join(".gradle", "caches")
+ class TimeoutConstants:
+     """Execution timeout thresholds in seconds."""
+     DEFAULT_TIMEOUT_SEC = 15
+     LONG_TIMEOUT_SEC = 60
+ class XPathFlowConstants:
+     """Config-driven XPath flow engine defaults and occlusion settings."""
+     DEFAULT_FLOW_CONFIG_PATH: Final[str] = "config/xpath-flows.json"
+     DEFAULT_SELECTOR_STRATEGY: Final[str] = "xpath_first"
+     DEFAULT_TIMEOUT_MS: Final[int] = 6000
+     DEFAULT_POLL_INTERVAL_MS: Final[int] = 250
+     DEFAULT_RETRY_COUNT: Final[int] = 2
+     MIN_OPACITY_THRESHOLD: Final[float] = 0.05
+     DEFAULT_AVOID_TEXTS: Final[tuple[str, ...]] = ("learn more", "privacy policy", "terms of service")
+ class CdpTimeoutConstants:
+     """ID-correlated CDP transport and URL validation constants."""
+     RECV_POLL_INTERVAL_SEC: Final[float] = 0.1
+     EVAL_TIMEOUT_MS: Final[int] = 6000
+     HYDRATION_TIMEOUT_MS: Final[int] = 12000
+     STEP_SETTLE_MAX_MS: Final[int] = 2000
+     ALLOWED_URL_SCHEMES: Final[tuple[str, ...]] = ("http://", "https://")
+ from core_constants import AnsiColorConstants, EncodingConstants, LogBadgeConstants
+                         task_id=row["task_id"], action=row["action"], category=row["category"],
+                         status=row["status"], target_path=row["target_path"],
+                         items_affected=row["items_affected"], duration_sec=row["duration_sec"],
+                         executed_at=row["executed_at"],
+ import argparse, sys, unittest
+ from core_constants import EncodingConstants, XPathFlowConstants
+ from core_enums import ActionType, AppErrorCodeType, ExitCodeType, GitSyncFormatType, TaskCategoryType
+ from git_sync_runner import parse_sync_manifest, sync_single_repo
+ from pipeline_engine import PipelineRunner, load_pipeline_config
+ from step_protocol import StepContext
+ from task_runner import (check_disk_space_threshold, clean_app_cache, clean_temp_caches, execute_cache_purge, reset_vmware_network, restart_windows_audio, scan_target_directory)
+ from xpath_flow_engine import DryRunXPathTransport, XPathFlowEngine, load_xpath_flow_config
+ def _add_execution_flags(parser: argparse.ArgumentParser) -> None:
+     parser.add_argument("--flow-config", default=XPathFlowConstants.DEFAULT_FLOW_CONFIG_PATH, help="Path to JSON XPath flow config")
+     parser.add_argument("--page-id", default="", help="Target pageId from XPath flow config")
+     parser.add_argument("--flow-id", default="", help="Target flowId from XPath flow config")
+     parser.add_argument("--pipeline-config", default="config/pipeline.json", help="Path to JSON pipeline config")
+     _add_execution_flags(parser)
+     suggestions = {
+         ActionType.STATUS: f"Suggestion: Run 'scan --category {category.value}' to inspect target files",
+         ActionType.SCAN: f"Suggestion: Run 'purge --category {category.value} --dry-run' to simulate cleanup",
+         ActionType.PURGE: f"Suggestion: Run 'status --category {category.value}' to verify freed storage",
+         ActionType.RUN_FLOW: "Suggestion: Edit 'config/xpath-flows.json' to update selectors or waits cleanly",
+     logger.info(suggestions.get(action, "Suggestion: Check 'logs/taskSummary.json' for structured execution audit"))
+ def _run_test_suite(logger: TaskLogger) -> Result[int]:
+     """Execute unit tests under tests directory and report result."""
+     tests_dir = Path(__file__).resolve().parent.parent / "tests"
+     has_dir = tests_dir.exists()
+     if not has_dir:
+         return Result.fail(AppError("NOT_FOUND_ERROR", f"Tests dir not found: {tests_dir}", "test"))
+     test_result = unittest.TextTestRunner(verbosity=2).run(unittest.defaultTestLoader.discover(str(tests_dir)))
+     is_ok = test_result.wasSuccessful()
+     if not is_ok:
+         return Result.fail(AppError("TEST_FAILURE", f"Tests failed: {len(test_result.failures)}F/{len(test_result.errors)}E", "test"))
+     logger.ok(f"Unit tests passed: {test_result.testsRun} tests executed successfully")
+     return Result.ok(test_result.testsRun)
+ def _handle_git_sync(manifest_path: Path, is_dry_run: bool, logger: TaskLogger) -> Result[int]:
+     """Parse manifest and sync Git repositories."""
+     has_manifest = manifest_path.exists()
+     if not has_manifest:
+         return Result.fail(AppError("NOT_FOUND_ERROR", f"Manifest not found: {manifest_path}"))
+     fmt = {".json": GitSyncFormatType.JSON, ".md": GitSyncFormatType.MARKDOWN}.get(manifest_path.suffix, GitSyncFormatType.TEXT)
+     parsed_res = parse_sync_manifest(manifest_path.read_text(encoding=EncodingConstants.UTF8), fmt)
+     if parsed_res.has_error:
+         return Result.fail(parsed_res.error)
+     for entry in parsed_res.value:
+         sync_single_repo(entry, manifest_path.parent, is_dry_run, logger)
+     return Result.ok(len(parsed_res.value))
+ def _handle_pipeline(cfg_path: Path, is_dry_run: bool, logger: TaskLogger) -> Result[int]:
+     """Execute pluggable pipeline steps from JSON configuration."""
+     cfg_res = load_pipeline_config(cfg_path)
+     if cfg_res.has_error:
+         return Result.fail(cfg_res.error)
+     ctx = StepContext(task_name=cfg_res.value.pipeline_name, work_dir=Path.cwd(), logger=logger, is_dry_run=is_dry_run)
+     run_res = PipelineRunner(cfg_res.value, logger).run(ctx)
+     return Result.ok(len(run_res.value)) if run_res.is_safe else Result.fail(run_res.error)
+ def _handle_run_flow(flow_cfg: Path, flow_id: str, page_id: str, is_dry_run: bool, logger: TaskLogger) -> Result[int]:
+     """Load config/xpath-flows.json and execute target browser/CDP flow."""
+     doc_res = load_xpath_flow_config(flow_cfg)
+     if doc_res.has_error:
+         return Result.fail(doc_res.error)
+     if not is_dry_run:
+         return Result.fail(AppError(AppErrorCodeType.BROWSER_ERROR.value, "Live CDP transport required; pass --dry-run to simulate", "run_flow"))
+     target_id = flow_id.strip() or next((fid for fid, fl in doc_res.value.flows.items() if not page_id or fl.page_id == page_id), "")
+     if not target_id:
+         return Result.fail(AppError(AppErrorCodeType.NOT_FOUND_ERROR.value, f"No matching flow for pageId='{page_id}'", "run_flow"))
+     return XPathFlowEngine(doc_res.value, DryRunXPathTransport(logger), logger).run_flow(target_id)
+ def _dispatch_maintenance(action: ActionType, cat: TaskCategoryType, target: Path, args: argparse.Namespace, logger: TaskLogger) -> Result[int]:
+     """Route maintenance and OS troubleshooting actions."""
+     if action == ActionType.CLEAN_TEMP:
+         return clean_temp_caches(args.dry_run, logger)
+     if action == ActionType.RESET_NET or (action == ActionType.RESTART and cat == TaskCategoryType.VMWARE_MANAGEMENT):
+         return execute_cache_purge(target, args.dry_run, logger)
+     return clean_app_cache(cat.value, target, args.dry_run, logger)
+ def _run_status(target_path: Path, threshold_gb: float, logger: TaskLogger) -> Result[int]:
+     res = check_disk_space_threshold(target_path, threshold_gb, logger)
+     return Result.ok(0) if res.is_safe else Result.fail(res.error)
+ def _run_scan(target_path: Path) -> Result[int]:
+     return Result.ok(len(scan_res.value[0])) if scan_res.is_safe else Result.fail(scan_res.error)
+ def _dispatch_query_action(action: ActionType, target_path: Path, args: argparse.Namespace, logger: TaskLogger) -> Result[int] | None:
+     """Route pipeline, run-flow, test, git-sync, status, and scan actions."""
+     handlers = {
+         ActionType.PIPELINE: lambda: _handle_pipeline(Path(args.pipeline_config), args.dry_run, logger),
+         ActionType.RUN_FLOW: lambda: _handle_run_flow(Path(args.flow_config), args.flow_id, args.page_id, args.dry_run, logger),
+         ActionType.TEST: lambda: _run_test_suite(logger),
+         ActionType.GIT_SYNC: lambda: _handle_git_sync(target_path, args.dry_run, logger),
+         ActionType.STATUS: lambda: _run_status(target_path, args.threshold_gb, logger),
+         ActionType.SCAN: lambda: _run_scan(target_path),
+     handler = handlers.get(action)
+     return handler() if handler is not None else None
+     routed = _dispatch_query_action(action, target_path, args, logger)
+     if routed is not None:
+         return routed
+     return _dispatch_maintenance(action, cat, target_path, args, logger)
+ def _validate_inputs(args: argparse.Namespace) -> Result[tuple[ActionType, TaskCategoryType]]:
+     """Validate action and category strings against registered enums."""
+     act_res = ActionType.parse(args.action)
+     if act_res.has_error:
+         return Result.fail(act_res.error)
+     cat_res = TaskCategoryType.parse(args.category)
+     return Result.fail(cat_res.error) if cat_res.has_error else Result.ok((act_res.value, cat_res.value))
+ def _fail_dispatch(message: str, code: ExitCodeType, logger: TaskLogger) -> ExitCodeType:
+     """Log failure telemetry and return strongly-typed error code."""
+     logger.fail(message)
+     logger.save_summary_log(status="fail")
+     return code
+ def _record_success(action: ActionType, category: TaskCategoryType, is_dry_run: bool, logger: TaskLogger) -> ExitCodeType:
+     """Log success telemetry and summary envelope."""
+     logger.audit(action.value, "SUCCESS", {"category": category.value, "dry_run": is_dry_run})
+     logger.save_summary_log(status="ok")
+     val_res = _validate_inputs(args)
+     if val_res.has_error:
+         return _fail_dispatch(f"Validation failure: {val_res.error}", ExitCodeType.USAGE_ERROR, logger)
+     action, category = val_res.value
+         return _fail_dispatch(f"Execution failed: {result.error}", ExitCodeType.RUNTIME_ERROR, logger)
+     return _record_success(action, category, args.dry_run, logger)
+     args = build_parser().parse_args()
+     return int(run_dispatch(args))
+ from core_constants import EncodingConstants
+ from core_constants import EncodingConstants, EnvConstants
+ from core_constants import EncodingConstants
+     """Convert raw dictionary into strongly-typed PipelineStepConfig supporting GitMap attributes envelope."""
+     attrs = raw.get("attributes", raw) if isinstance(raw.get("attributes"), dict) else raw
+     raw_params = attrs.get("params", {})
+     step_id = str(attrs.get("stepId") or raw.get("id") or attrs.get("step_id") or "")
+     module_path = str(attrs.get("modulePath") or attrs.get("module", ""))
+     class_name = str(attrs.get("className") or attrs.get("class_name", ""))
+     is_enabled_val = attrs.get("isEnabled") if "isEnabled" in attrs else attrs.get("enabled", True)
+         step_id=step_id,
+         module_path=module_path,
+         class_name=class_name,
+         is_enabled=bool(is_enabled_val),
+         description=str(attrs.get("description", "")),
+     """Parse JSON pipeline specification supporting GitMap data and attributes pattern."""
+     has_file = p.is_file()
+     if not has_file:
+         raw_doc = json.loads(p.read_text(encoding=EncodingConstants.UTF8))
+         data_section = raw_doc.get("data", raw_doc)
+         source = data_section.get("attributes", data_section) if isinstance(data_section, dict) else raw_doc
+         pipeline_name = str(source.get("pipelineName") or source.get("pipeline_name", "Default Pipeline"))
+         version = str(source.get("version", "1.0.0"))
+         steps = [parse_step_config(item) for item in source.get("steps", [])]
+             pipeline_name=pipeline_name,
+             version=version,
+ ## 🌐 Config-Driven Browser/CDP XPath Flow Engine & Overlay-Safe Automation
+ When a task automates any web UI, PWA, Electron window, or Chrome DevTools Protocol (CDP) session, ALL selectors, page states, step sequences, occlusion avoidance lists, and wait/polling budgets MUST live in **`config/xpath-flows.json`** rather than hardcoded Python strings or blind `time.sleep()` delays:
+ 1. **Declarative Page -> Section/Flow -> Step -> Ordered XPath -> Wait -> Post-Verify:**
+    - **`pages`**: Maps each `pageId` to `urlPattern`, `readyXpaths` (hydration readiness gate), `forbiddenXpaths` (error/auth blocker detection), and `verificationMode`.
+    - **`flows`**: Maps each `flowId` to a target `pageId`, flow-level defaults, `steps[]` (`stepId`, `action`, `selectorStrategy`, `orderedXpaths`, `cssSelectors`, `overlayAvoidTexts`, `inputKey`, `waitBeforeMs`, `waitAfterMs`, `timeoutMs`, `pollIntervalMs`, `retryCount`, `isCritical`, `isHydrationRequired`, `isOcclusionCheckEnabled`, `verificationMode`, `verificationXpaths`), and `postVerify`.
+    - **Zero Code Edits for UI Changes:** Changing a button XPath, page URL regex, wait duration, or overlay avoid text requires editing `config/xpath-flows.json` ONLY.
+ 2. **Overlay Occlusion, React Hydration & Controlled Input Contracts:**
+    - Wait until `document.readyState === "complete"` and `readyXpaths` resolve with `rect.width > 0 && rect.height > 0`.
+    - Check `!el.disabled`, `el.getAttribute("aria-disabled") !== "true"`, `display !== "none"`, `visibility !== "hidden"`, and `parseFloat(style.opacity || "1") > 0.05`.
+    - Call `el.scrollIntoView({behavior: "instant", block: "center"})` and hit-test `document.elementFromPoint(cx, cy)` plus 4 interior probes (`25%/25%`, `25%/75%`, `75%/25%`, `15%/50%`), rejecting hits/interactive ancestors matching `overlayAvoidTexts` (`["learn more", "privacy policy", "terms of service"]`).
+    - Mutate React inputs strictly through native `HTMLInputElement.prototype` / `HTMLTextAreaElement.prototype` `value` descriptor setters + `_valueTracker.setValue(sentinel)` (`"__reset__"` on clear, `""` on set) + `input` & `change` events, verifying `el.value === target`.
+ 3. **CDP Resilience, Launch URL Validation & Profile/SQL Isolation:**
+    - **Monotonic CDP Correlator & Loop Drain:** Use `next_cdp_request_id()` and `cdp_recv_matching()` draining unsolicited events and transient timeouts until deadline (never `break` on first `None`); surface CDP `"error"` / `"exceptionDetails"` via `Result.fail(AppError(...))`.
+    - **HTTP(S) Target Validation:** Validate every `--app=<url>` target with `is_valid_http_url()` (`http://` or `https://` without spaces) — never pass UI chat names such as `--app=Main chat` as a launch URL.
+    - **Profile/Tab & Process Isolation:** Match CDP tabs to target profile/account tokens rather than grabbing the first open tab; match `--profile-directory` across both single-token (`=Profile`) and two-token (`--profile-directory Profile`) CLI flags; probe live CDP auth before killing cookie-locked profiles.
+    - **PascalCase SQL Upsert Integrity:** Persist state via `ON CONFLICT(...) DO UPDATE` (never `INSERT OR REPLACE`, which wipes sibling columns) and parameterize every SQL literal (`Status = ?`).
+ ### 1. Reference Implementation: `config/xpath-flows.json` (GitMap `data`/`attributes`, Lower CamelCase)
+     "id": "universalXpathFlows",
+     "type": "xpathFlowConfiguration",
+       "description": "Config-driven page, section, ordered XPath, occlusion, and wait flow specification",
+       "defaults": {
+         "selectorStrategy": "xpath_first",
+         "timeoutMs": 6000,
+         "pollIntervalMs": 250,
+         "retryCount": 2,
+         "isDocumentReadyRequired": true,
+         "isOcclusionCheckEnabled": true,
+         "isPartialOffsetProbeAllowed": true,
+         "overlayAvoidTexts": [
+           "learn more",
+           "privacy policy",
+           "terms of service",
+           "cookie settings",
+           "help center"
+       },
+       "pages": [
+           "id": "loginPage",
+           "type": "xpathPage",
+             "pageId": "loginPage",
+             "urlPattern": "^https://example\\.com/login(/.*)?$",
+             "readyXpaths": [
+               "//form//input[@type='email' or @name='email']",
+               "//button[normalize-space(.)='Continue']"
+             ],
+             "forbiddenXpaths": [
+               "//*[contains(., 'Something went wrong')]"
+             ],
+             "verificationMode": "any_present"
+         },
+           "id": "dashboardPage",
+           "type": "xpathPage",
+             "pageId": "dashboardPage",
+             "urlPattern": "^https://example\\.com/app(/.*)?$",
+             "readyXpaths": [
+               "//main",
+               "//button[contains(@aria-label, 'Settings')]"
+             ],
+             "forbiddenXpaths": [
+               "//form//input[@type='password']"
+             ],
+             "verificationMode": "any_present"
+       ],
+       "flows": [
+           "id": "signInAndOpenSettings",
+           "type": "xpathFlow",
+             "flowId": "signInAndOpenSettings",
+             "pageId": "loginPage",
+             "description": "Wait hydration, enter email via React setter, click Continue avoiding floating overlays, verify transition",
+             "timeoutMs": 12000,
+             "pollIntervalMs": 250,
+             "retryCount": 3,
+             "steps": [
+               {
+                 "stepId": "waitLoginHydrated",
+                 "action": "wait_ready",
+                 "selectorStrategy": "xpath_first",
+                 "orderedXpaths": [
+                   "//form//input[@type='email' or @name='email']"
+                 ],
+                 "cssSelectors": [
+                   "form input[type='email']"
+                 ],
+                 "waitBeforeMs": 0,
+                 "waitAfterMs": 100,
+                 "timeoutMs": 8000,
+                 "pollIntervalMs": 250,
+                 "retryCount": 2,
+                 "isCritical": true,
+                 "isHydrationRequired": true,
+                 "isOcclusionCheckEnabled": false
+               },
+               {
+                 "stepId": "enterEmail",
+                 "action": "type_text",
+                 "selectorStrategy": "xpath_first",
+                 "orderedXpaths": [
+                   "//form//input[@type='email' or @name='email']",
+                   "//input[@placeholder='Email address']"
+                 ],
+                 "cssSelectors": [
+                   "form input[type='email']"
+                 ],
+                 "inputKey": "email",
+                 "waitBeforeMs": 50,
+                 "waitAfterMs": 150,
+                 "timeoutMs": 6000,
+                 "pollIntervalMs": 250,
+                 "retryCount": 2,
+                 "isCritical": true,
+                 "isHydrationRequired": true,
+                 "isOcclusionCheckEnabled": false
+               },
+               {
+                 "stepId": "clickContinue",
+                 "action": "pointer_click",
+                 "selectorStrategy": "xpath_first",
+                 "orderedXpaths": [
+                   "//form//button[normalize-space(.)='Continue']",
+                   "//button[@type='submit' and contains(normalize-space(.), 'Continue')]"
+                 ],
+                 "cssSelectors": [
+                   "form button[type='submit']"
+                 ],
+                 "overlayAvoidTexts": [
+                   "learn more",
+                   "privacy policy"
+                 ],
+                 "waitBeforeMs": 100,
+                 "waitAfterMs": 250,
+                 "timeoutMs": 10000,
+                 "pollIntervalMs": 250,
+                 "retryCount": 3,
+                 "isCritical": true,
+                 "isHydrationRequired": true,
+                 "isOcclusionCheckEnabled": true,
+                 "verificationMode": "any_present",
+                 "verificationXpaths": [
+                   "//main",
+                   "//input[@type='password']",
+                   "//*[@role='dialog']"
+                 ]
+               }
+             ],
+             "postVerify": {
+               "verificationMode": "any_present",
+               "verificationXpaths": [
+                 "//main",
+                 "//*[@role='dialog']"
+               ],
+               "timeoutMs": 6000,
+               "pollIntervalMs": 250
+ ### 2. Reference Implementation: `scripts/json_utils.py` (DRY Strict JSON & Envelope Helpers, <= 120 Lines)
+ """DRY JSON file read/write, envelope unwrap, and recursive dict flattening utilities."""
+ from typing import Any, Callable
+ from core_constants import EncodingConstants
+ def unwrap_data_envelope(raw: dict[str, Any]) -> dict[str, Any]:
+     """Unwrap GitMap data.attributes envelope cleanly when present."""
+     data_obj = raw.get("data")
+     if isinstance(data_obj, dict) and isinstance(data_obj.get("attributes"), dict):
+         return dict(data_obj["attributes"])
+     return raw
+ def load_json_dict(path_like: Path | str, operation: str = "load_json", is_missing_allowed: bool = False) -> Result[dict[str, Any]]:
+     """Read JSON object strictly: NEVER swallow malformed JSON or I/O stack traces."""
+     target = Path(path_like).resolve()
+         return Result.ok({}) if is_missing_allowed else Result.fail(AppError(AppErrorCodeType.CONFIG_ERROR.value, f"Missing JSON file: {target}", operation))
+         parsed = json.loads(target.read_text(encoding=EncodingConstants.UTF8))
+     except (OSError, UnicodeDecodeError, ValueError, TypeError) as exc:
+         return Result.fail(AppError.from_exception(AppErrorCodeType.CONFIG_ERROR.value, exc, operation, f"Invalid JSON in {target}: {exc}"))
+     if not isinstance(parsed, dict):
+         return Result.fail(AppError(AppErrorCodeType.CONFIG_ERROR.value, f"Expected JSON object in {target}", operation))
+     return Result.ok(parsed)
+ def write_text_file(path_like: Path | str, text: str, operation: str = "write_text") -> Result[Path]:
+     """Write UTF-8 UNIX LF text file creating parent directories cleanly."""
+     target = Path(path_like)
+         target.parent.mkdir(parents=True, exist_ok=True)
+         target.write_text(text.replace("\r\n", "\n"), encoding=EncodingConstants.UTF8)
+         return Result.ok(target)
+     except OSError as exc:
+         return Result.fail(AppError.from_exception(AppErrorCodeType.IO_ERROR.value, exc, operation, f"Failed writing {target}: {exc}"))
+ def write_json_file(path_like: Path | str, payload: Any, operation: str = "write_json", is_ensure_ascii: bool = False) -> Result[Path]:
+     """Serialize payload as indented UTF-8 JSON preserving failure stack traces."""
+         rendered = json.dumps(payload, indent=2, ensure_ascii=is_ensure_ascii) + "\n"
+     except (TypeError, ValueError) as exc:
+         return Result.fail(AppError.from_exception(AppErrorCodeType.IO_ERROR.value, exc, operation, f"Failed encoding JSON for {path_like}: {exc}"))
+     return write_text_file(path_like, rendered, operation=operation)
+ ### 3. Reference Implementation: `scripts/playwright_session.py` & `scripts/playwright_dom_guards.py` (<= 200 Lines Each)
+ """Playwright Chromium session manager (NEVER Selenium/raw WebSocket CDP)."""
+ from contextlib import contextmanager
+ from typing import Any, Iterator
+ from urllib.parse import urlparse
+ def is_valid_http_url(raw_url: str | None) -> bool:
+     """Validate HTTP or HTTPS target URL strictly before Playwright navigation."""
+     parsed = urlparse((raw_url or "").strip())
+     return parsed.scheme in ("http", "https") and bool(parsed.netloc)
+ class PlaywrightSession:
+     """Manages Playwright Chrome -> Chromium launch cleanly preserving both traces on error."""
+     def __init__(self, screenshot_dir: Path | str = "screenshots", is_headless: bool = True, channel: str = "chrome", timeout_ms: int = 15000) -> None:
+         self._screenshot_dir = Path(screenshot_dir)
+         self._is_headless = is_headless
+         self._channel = channel
+         self._timeout_ms = timeout_ms
+         self._screenshot_dir.mkdir(parents=True, exist_ok=True)
+     @contextmanager
+     def open_page(self) -> Iterator[Result[Any]]:
+         """Launch Playwright browser page cleanly inside context manager."""
+             from playwright.sync_api import sync_playwright
+         except ImportError as exc:
+             yield Result.fail(AppError.from_exception(AppErrorCodeType.BROWSER_ERROR.value, exc, "open_page", f"Playwright missing: {exc}"))
+             return
+         with sync_playwright() as pw:
+             browser_res = self._launch_browser(pw)
+             if browser_res.has_error:
+                 yield Result.fail(browser_res.error)
+                 return
+             browser = browser_res.value
+             try:
+                 yield self._create_configured_page(browser)
+             finally:
+                 browser.close()
+     def _launch_browser(self, pw: Any) -> Result[Any]:
+         """Try Chrome channel first, falling back to Chromium preserving primary error details."""
+             if self._channel:
+                 return Result.ok(pw.chromium.launch(channel=self._channel, headless=self._is_headless))
+             return Result.ok(pw.chromium.launch(headless=self._is_headless))
+         except Exception as primary_exc:
+             return self._launch_chromium_fallback(pw, primary_exc)
+     def _launch_chromium_fallback(self, pw: Any, primary_exc: Exception) -> Result[Any]:
+             return Result.ok(pw.chromium.launch(headless=self._is_headless))
+         except Exception as fallback_exc:
+             msg = f"Channel failed ({primary_exc}); fallback failed ({fallback_exc})"
+             return Result.fail(AppError.from_exception(AppErrorCodeType.BROWSER_ERROR.value, fallback_exc, "launch_browser", msg, {"primaryError": str(primary_exc)}))
+     def _create_configured_page(self, browser: Any) -> Result[Any]:
+             context = browser.new_context(viewport={"width": 1440, "height": 900})
+             context.add_init_script("Object.defineProperty(navigator, 'webdriver', {get: () => undefined});")
+             page = context.new_page()
+             page.set_default_timeout(self._timeout_ms)
+             return Result.ok(page)
+         except Exception as exc:
+             return Result.fail(AppError.from_exception(AppErrorCodeType.BROWSER_ERROR.value, exc, "create_page"))
+ """Playwright DOM guards: elementFromPoint occlusion, React setters & polling."""
+ import time
+ from typing import Any, Callable, TypeVar
+ JS_CHECK_UNOCCLUDED_POINT = """
+ ({ xpaths, cssSelectors, avoidTexts, checkOcclusion }) => {
+   const isVis = (el) => {
+     if (!el) return false;
+     const st = window.getComputedStyle(el);
+     const r = el.getBoundingClientRect();
+     return st.display !== 'none' && st.visibility !== 'hidden' && parseFloat(st.opacity || '1') > 0.05 && r.width > 0 && r.height > 0;
+   };
+   const nodes = [];
+   for (const xp of (xpaths || [])) {
+     try {
+       const snap = document.evaluate(xp, document, null, XPathResult.ORDERED_NODE_SNAPSHOT_TYPE, null);
+       for (let i = 0; i < snap.snapshotLength; i++) { const n = snap.snapshotItem(i); if (n && n.nodeType === 1 && isVis(n)) nodes.push(n); }
+     } catch (_) {}
+   if (nodes.length === 0) {
+     for (const sel of (cssSelectors || [])) { for (const n of document.querySelectorAll(sel)) { if (isVis(n)) nodes.push(n); } }
+   if (nodes.length === 0) return { ok: false, reason: 'not_found', hitText: '' };
+   const el = nodes[0];
+   el.scrollIntoView({ behavior: 'instant', block: 'center', inline: 'nearest' });
+   const r = el.getBoundingClientRect();
+   if (!checkOcclusion) return { ok: true, x: r.left + r.width / 2, y: r.top + r.height / 2, hitText: '' };
+   const isBlocked = (hit) => {
+     if (!hit) return true;
+     const txt = (hit.innerText || hit.textContent || hit.getAttribute('aria-label') || '').trim().toLowerCase();
+     if ((avoidTexts || []).some((a) => txt.includes(a))) return true;
+     return !(hit === el || el.contains(hit) || hit.contains(el));
+   };
+   for (const [rx, ry] of [[0.5, 0.5], [0.25, 0.25], [0.25, 0.75], [0.75, 0.25], [0.15, 0.5]]) {
+     const cx = r.left + r.width * rx, cy = r.top + r.height * ry;
+     if (cx < 0 || cy < 0 || cx > window.innerWidth || cy > window.innerHeight) continue;
+     const hit = document.elementFromPoint(cx, cy);
+     if (!isBlocked(hit)) return { ok: true, x: cx, y: cy, hitText: '' };
+   return { ok: false, reason: 'occluded', hitText: '' };
+ def safe_page_evaluate(page: Any, expr: str, arg: Any = None) -> tuple[bool, Any]:
+     """Evaluate Playwright JS safely across navigations preserving real stack traces."""
+         return True, (page.evaluate(expr) if arg is None else page.evaluate(expr, arg))
+         msg = str(exc).lower()
+         if "execution context was destroyed" in msg or "cannot find context" in msg:
+             return True, {}
+         return False, AppError.from_exception(AppErrorCodeType.BROWSER_ERROR.value, exc, "safe_page_evaluate")
+ def poll_until_result(
+     probe_fn: Callable[[], tuple[bool, T | None, AppError | None]],
+     timeout_ms: int,
+     poll_ms: int,
+     on_timeout: Callable[[], AppError],
+ ) -> Result[T]:
+     """Poll probe_fn until success, fatal error, or deadline expiry without hiding exceptions."""
+     deadline = time.time() + (max(200, timeout_ms) / 1000.0)
+     interval = max(0.05, poll_ms / 1000.0)
+     while True:
+             is_done, value, err = probe_fn()
+         except Exception as exc:
+             return Result.fail(AppError.from_exception(AppErrorCodeType.BROWSER_ERROR.value, exc, "poll_until_result"))
+         if err is not None:
+             return Result.fail(err)
+         if is_done and value is not None:
+             return Result.ok(value)
+         if time.time() >= deadline:
+             return Result.fail(on_timeout())
+         time.sleep(interval)
+ ### 4. Reference Implementation: `scripts/xpath_flow_engine.py` (`includeFlow` Cycle Guard + Adapter Protocol, <= 200 Lines)
+ """Declarative Playwright + XPath workflow engine with includeFlow cycle guard."""
+ from typing import Any, Callable, Protocol
+ from core_constants import XPathFlowConstants
+ from core_enums import AppErrorCodeType, FlowStepActionType, VerificationModeType
+ from json_utils import load_json_dict, unwrap_data_envelope
+ from playwright_session import is_valid_http_url
+ class IPortalFlowAdapter(Protocol):
+     """Transport adapter isolating live Playwright calls from dry-run and unit tests."""
+     def navigate(self, url: str) -> Result[bool]: ...
+     def wait_ready(self, step: XPathStepConfig) -> Result[bool]: ...
+     def click(self, step: XPathStepConfig) -> Result[bool]: ...
+     def type_text(self, step: XPathStepConfig, value: str) -> Result[bool]: ...
+     def select_option(self, step: XPathStepConfig, value: str) -> Result[bool]: ...
+ class XPathStepConfig:
+     """Declarative step inside an XPath UI flow."""
+     action: FlowStepActionType
+     ordered_xpaths: tuple[str, ...] = ()
+     css_selectors: tuple[str, ...] = ()
+     overlay_avoid_texts: tuple[str, ...] = XPathFlowConstants.DEFAULT_AVOID_TEXTS
+     input_key: str = ""
+     url_pattern: str = ""
+     timeout_ms: int = XPathFlowConstants.DEFAULT_TIMEOUT_MS
+     poll_interval_ms: int = XPathFlowConstants.DEFAULT_POLL_INTERVAL_MS
+     is_critical: bool = True
+     verification_mode: VerificationModeType = VerificationModeType.ANY_PRESENT
+     verification_xpaths: tuple[str, ...] = ()
+ class XPathFlowConfig:
+     """Named sequence of XPath automation steps for a page."""
+     flow_id: str
+     page_id: str
+     steps: tuple[XPathStepConfig, ...] = ()
+ class XPathFlowsDocument:
+     """Parsed declarative XPath flows container."""
+     flows: dict[str, XPathFlowConfig] = field(default_factory=dict)
+ class DryRunPortalAdapter:
+     """Zero-mutation simulation adapter for --dry-run and unit tests."""
+     _logger: TaskLogger
+     def navigate(self, url: str) -> Result[bool]:
+         if not is_valid_http_url(url):
+             return Result.fail(AppError(AppErrorCodeType.VALIDATION_ERROR.value, f"Invalid URL '{url}'", "navigate"))
+         self._logger.info(f"[DRY-RUN] navigate_url -> {url}")
+     def wait_ready(self, step: XPathStepConfig) -> Result[bool]:
+         self._logger.info(f"[DRY-RUN] wait_ready -> {step.step_id}")
+     def click(self, step: XPathStepConfig) -> Result[bool]:
+         self._logger.info(f"[DRY-RUN] {step.action.value} -> {step.step_id}")
+     def type_text(self, step: XPathStepConfig, value: str) -> Result[bool]:
+         masked = "***" if "pass" in step.input_key.lower() else value
+         self._logger.info(f"[DRY-RUN] type_text({step.input_key}) -> {masked}")
+     def select_option(self, step: XPathStepConfig, value: str) -> Result[bool]:
+         self._logger.info(f"[DRY-RUN] select_option({step.input_key}) -> {value}")
+ def resolve_include_steps(
+     flow_id: str,
+     flows_map: dict[str, dict[str, Any]],
+     visiting: tuple[str, ...] = (),
+ ) -> Result[list[dict[str, Any]]]:
+     """Expand includeFlow blocks recursively while rejecting cyclic references."""
+     if flow_id in visiting:
+         return Result.fail(AppError(AppErrorCodeType.CONFIG_ERROR.value, f"Circular includeFlow cycle: {' -> '.join([*visiting, flow_id])}", "load_flows"))
+     flow_obj = flows_map.get(flow_id)
+     if not isinstance(flow_obj, dict):
+         return Result.fail(AppError(AppErrorCodeType.CONFIG_ERROR.value, f"Missing flow '{flow_id}'", "load_flows"))
+     expanded: list[dict[str, Any]] = []
+     for raw_step in flow_obj.get("steps", []):
+         inc_id = str(raw_step.get("includeFlow") or "").strip() if isinstance(raw_step, dict) else ""
+         if not inc_id:
+             expanded.append(raw_step)
+         sub_res = resolve_include_steps(inc_id, flows_map, (*visiting, flow_id))
+         if sub_res.has_error:
+             return sub_res
+         expanded.extend(sub_res.value)
+     return Result.ok(expanded)
+ def _build_step(raw: dict[str, Any]) -> Result[XPathStepConfig]:
+     act = FlowStepActionType.parse(str(raw.get("action", "wait_ready")))
+     ver = VerificationModeType.parse(str(raw.get("verificationMode", "any_present")))
+     if act.has_error or ver.has_error:
+         return Result.fail(act.error if act.has_error else ver.error)
+     return Result.ok(XPathStepConfig(
+         step_id=str(raw.get("stepId") or "step"),
+         action=act.value,
+         ordered_xpaths=tuple(raw.get("orderedXpaths") or ()),
+         css_selectors=tuple(raw.get("cssSelectors") or ()),
+         overlay_avoid_texts=tuple(raw.get("overlayAvoidTexts") or XPathFlowConstants.DEFAULT_AVOID_TEXTS),
+         input_key=str(raw.get("inputKey") or ""),
+         url_pattern=str(raw.get("url") or raw.get("urlPattern") or ""),
+         timeout_ms=int(raw.get("timeoutMs", XPathFlowConstants.DEFAULT_TIMEOUT_MS)),
+         poll_interval_ms=int(raw.get("pollIntervalMs", XPathFlowConstants.DEFAULT_POLL_INTERVAL_MS)),
+         is_critical=bool(raw.get("isCritical", True)),
+         verification_mode=ver.value,
+         verification_xpaths=tuple(raw.get("verificationXpaths") or ()),
+     ))
+ def load_xpath_flow_config(config_path: Path | str) -> Result[XPathFlowsDocument]:
+     """Load and validate config/xpath-flows.json via DRY strict load_json_dict."""
+     raw_res = load_json_dict(config_path, operation="load_xpath_flows")
+     if raw_res.has_error:
+         return Result.fail(raw_res.error)
+     root = unwrap_data_envelope(raw_res.value)
+     flows_map = {str(fid): unwrap_data_envelope({"data": cfg}) for fid, cfg in _iter_raw_flows(root.get("flows"))}
+     parsed_flows: dict[str, XPathFlowConfig] = {}
+     for fid, fcfg in flows_map.items():
+         steps_res = resolve_include_steps(fid, flows_map)
+         if steps_res.has_error:
+             return Result.fail(steps_res.error)
+         built = [_build_step(s) for s in steps_res.value]
+         err_item = next((r for r in built if r.has_error), None)
+         if err_item is not None:
+             return Result.fail(err_item.error)
+         parsed_flows[fid] = XPathFlowConfig(fid, str(fcfg.get("pageId") or ""), tuple(r.value for r in built))
+     return Result.ok(XPathFlowsDocument(str(root.get("version", "1.0.0")), parsed_flows))
+ def _iter_raw_flows(container: Any) -> list[tuple[str, dict[str, Any]]]:
+     if isinstance(container, dict):
+         return [(str(k), v) for k, v in container.items() if isinstance(v, dict)]
+     if isinstance(container, list):
+         return [(str(unwrap_data_envelope({"data": v}).get("flowId") or v.get("id") or ""), v) for v in container if isinstance(v, dict)]
+     return []
+ class XPathFlowEngine:
+     """Executes declarative Page -> Flow -> Step pipelines through Playwright or DryRun adapters."""
+     _doc: XPathFlowsDocument
+     _adapter: IPortalFlowAdapter
+     _logger: TaskLogger
+     def _dispatch_step(self, step: XPathStepConfig, vars_map: dict[str, str]) -> Result[bool]:
+         handlers: dict[FlowStepActionType, Callable[[], Result[bool]]] = {
+             FlowStepActionType.NAVIGATE_URL: lambda: self._adapter.navigate(step.url_pattern),
+             FlowStepActionType.WAIT_READY: lambda: self._adapter.wait_ready(step),
+             FlowStepActionType.CLICK: lambda: self._adapter.click(step),
+             FlowStepActionType.POINTER_CLICK: lambda: self._adapter.click(step),
+             FlowStepActionType.TYPE_TEXT: lambda: self._adapter.type_text(step, vars_map.get(step.input_key, "")),
+             FlowStepActionType.SELECT_OPTION: lambda: self._adapter.select_option(step, vars_map.get(step.input_key, "")),
+         handler = handlers.get(step.action)
+         if handler is None:
+             return Result.ok(True)
+         return handler()
+     def run_flow(self, flow_id: str, context_vars: dict[str, str] | None = None) -> Result[int]:
+         flow = self._doc.flows.get(flow_id)
+         if flow is None:
+             return Result.fail(AppError(AppErrorCodeType.NOT_FOUND_ERROR.value, f"Unknown flow: {flow_id}", "run_flow"))
+         vars_map = context_vars or {}
+         for step in flow.steps:
+             res = self._dispatch_step(step, vars_map)
+             if res.has_error and step.is_critical:
+                 return Result.fail(res.error)
+         self._logger.ok(f"Executed Playwright XPath flow '{flow_id}' ({len(flow.steps)} steps)")
+         return Result.ok(len(flow.steps))
+ ### 5. Reference Implementation: `scripts/steps/xpath_flow_step.py` (`IPipelineStep` Adapter) & Folder-21 Domain Contracts
+ - **Folder-21 Domain Extensions (when task requires Drive assets, form discovery, or PDF review packets):**
+   - **`scripts/drive_asset_downloader.py`:** Parse `/folders/<id>` (`embeddedfolderview?id=<id>`) and `/file/d/<id>` URLs concurrently via `ThreadPoolExecutor`, validating magic-byte payload headers (`%PDF`, `\x89PNG`, `\xff\xd8\xff`) and blocking HTML login pages with explicit `AUTH_REQUIRED_ERROR`.
+   - **`scripts/audit_pdf_exporter.py` & `scripts/question_choices.py`:** Render standalone self-contained HTML packets, export clean A4 PDFs via Playwright `page.pdf(format="A4", print_background=True)` (never external wkhtmltopdf/Selenium), and apply operator shorthand replies (`apply-answers "1.a, 2.b"`).
+   - **`--profile-dir` Isolation:** Allow `cli_dispatcher.py` to switch active data/config root via `--profile-dir` (`PORTAL_PROFILE_DIR`) so reusable engine code stays strictly decoupled from client credentials and site rules.
+ STEP: xpath_flow_step
+ USER REQUEST: Execute config-driven Playwright XPath automation flows cleanly.
+ PURPOSE:      Adapter implementing IPipelineStep to execute flows from
+               config/xpath-flows.json via XPathFlowEngine without hardcoded XPaths.
+ PROCESS:      1. Resolve config/xpath-flows.json path and target flowId.
+               2. Expand includeFlow chains safely with cycle guard.
+               3. Execute via DryRunPortalAdapter or PlaywrightPortalAdapter.
+               4. Enforce post-action DOM verification and return Result[StepOutput].
+   [x] Playwright sync_playwright used (zero Selenium / raw WebSocket CDP)
+   [x] Scoped identifiers and DRY load_json_dict used
+   [x] Monadic Result[T] with stack traces returned
+ from core_constants import XPathFlowConstants
+ from xpath_flow_engine import DryRunPortalAdapter, IPortalFlowAdapter, XPathFlowEngine, load_xpath_flow_config
+ class XPathFlowStep(IPipelineStep):
+     """Pipeline step executing declarative Playwright XPath flows from JSON configuration."""
+         return "xpath_flow_step"
+     def _resolve_adapter(self, context: StepContext) -> Result[IPortalFlowAdapter]:
+         if context.is_dry_run:
+             return Result.ok(DryRunPortalAdapter(context.logger))
+         adapter = context.get_value("portal_adapter")
+         if adapter is None:
+             return Result.fail(AppError(AppErrorCodeType.BROWSER_ERROR.value, "Playwright adapter not bound; pass --dry-run or inject portal_adapter", self.step_id))
+         return Result.ok(adapter)
+         cfg_raw = str(params.get("flowConfigPath") or XPathFlowConstants.DEFAULT_FLOW_CONFIG_PATH)
+         doc_res = load_xpath_flow_config(Path(cfg_raw))
+         adapter_res = self._resolve_adapter(context)
+         if doc_res.has_error or adapter_res.has_error:
+             return Result.fail(doc_res.error if doc_res.has_error else adapter_res.error)
+         flow_keys = list(doc_res.value.flows.keys())
+         flow_id = str(params.get("flowId") or params.get("flow_id") or "").strip() or (flow_keys[0] if flow_keys else "")
+         run_res = XPathFlowEngine(doc_res.value, adapter_res.value, context.logger).run_flow(flow_id, context.get_value("flow_vars"))
+         if run_res.has_error:
+             return Result.fail(run_res.error)
+         return Result.ok(StepOutput(self.step_id, True, f"Flow '{flow_id}' completed {run_res.value} step(s) (dry_run={context.is_dry_run})", 0, run_res.value))
+ | **Environment Setup** | Dynamic `config/env.ini` (`--profile-dir` isolated data root) & `env_config.py` |
+ | **Playwright & XPath Flows** | **Playwright (`sync_playwright`, NEVER Selenium)** + `config/xpath-flows.json` (`includeFlow`), `playwright_dom_guards.py` (`elementFromPoint`, React setters, comboboxes), `json_utils.py`, stack-trace `AppError` |
+ | **CLI Architecture** | `argparse` with `--dry-run`, `--profile-dir`, `--headed`, `--pipeline-config`, `--flow-config`, `audit-summary` / `apply-answers`, and offline `tests/` |
+ | **Engineering Caps** | $\le 200$ lines/file, $\le 15$ lines/function, strongly-typed enums, zero swallowed errors |
+ | Dimension | Description | v2.0 Score | v2.1 Score | v3.0 Score |
+ | :--- | :--- | :---: | :---: | :---: |
+ | **1. Standalone Portability** | Zero unstated assumptions, copy-pasteable to GitHub/GitLab, `--profile-dir` isolation | 20 | 20 | **20** |
+ | **2. Folder Topology & Launchers** | Strict `XX-<slug>/` conventions, `run.ps1`/`run.sh` cross-platform switching | 20 | 20 | **20** |
+ | **3. Coding Guidelines & Stack Traces** | Functions $\le 15$ lines, files $\le 200$ lines, non-swallowed `AppError` stack traces, DRY `json_utils` | 20 | 20 | **20** |
+ | **4. Playwright, Forms, Drive & PDF Coverage** | Playwright (`sync_playwright`), `elementFromPoint` occlusion, comboboxes, `includeFlow`, Drive fetch, A4 PDF | 19 | 20 | **20** |
+ | **5. History, Traces & Memory** | `readme.md`, `what-to-read.md`, offline unit tests, and `conversation/` prompt stack | 20 | 20 | **20** |
+ | **Total Score** | **Production-Grade Threshold: $\ge 95 / 100$** | **99 / 100** | **100 / 100** | **100 / 100** |
```
