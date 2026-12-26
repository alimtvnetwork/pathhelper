# AI Merge Hunk Packet: `01-universal-wordpress-elementor-modification-prompt.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ ## 🔍 9. Playwright Visual Capture & Pillow Screenshot Diffing
+ Use **Playwright (`sync_playwright`, NEVER Selenium or raw CLI `chrome.exe` subprocess calls)** to scroll-hydrate lazy Elementor blocks (`.e-lazyloaded`), sample computed styles (`getComputedStyle`), capture clean multi-viewport screenshots, and compute pixel differences:
+ │  Playwright Capture    │      │  Playwright Capture    │
+ │  (Base / Before PNG)   │      │  (After + Scroll Hydr) │
+ ### 9A. Elementor Field-Tested Root Causes & Decision Rules (Awansoft Distilled)
+ 1. **Prototype in Live Playwright DOM First:** Attach semantic classes (`.sec-hero`), inject `<style id="live-prototype">` via Playwright, verify computed styles + bounding boxes + hover states, and **only then** commit `_elementor_data` (`css_classes` on containers, `_css_classes` on widgets) or Code Snippets (`POST /wp-json/code-snippets/v1/snippets/<id>` + Atomic Dual-Purge: Elementor CSS clear + page cache purge).
+ 2. **Scroll-Hydrate Before Measuring:** Elementor's `.e-con.e-parent:nth-of-type(n+3):not(.e-lazyloaded) * { background-image: none!important }` hides backgrounds pre-scroll; always scroll `400px` increments in Playwright before reading `backgroundImage`.
+ 3. **Clear `.e-con::before` Default Border on Hover Sweeps:** Flex containers inherit `border: 1px solid #e2e8f0` (`box-sizing: border-box`) on `::before`, eating 100% of thin `1px`/`2px` gradient sweeps unless `border: 0 !important; outline: 0 !important; box-shadow: none !important;` is reset and `.e-con > .e-con-inner { z-index: 2; padding: 0; }`.
+ 4. **Heading Spans & Animated Keys:** Target gradient accent phrases via `<em class="shared-gradient-text">` (or wrapper + inner element) using `background-image` + `background-size: 200% 100%` — NEVER put `!important` on animated `background-position` or `opacity`.
+ 5. **Stacking Contexts & Astra Width:** Use `isolation: isolate` on `.pointer-fill` buttons (`::before` `z-index: 1`, `.elementor-button-text` `z-index: 2`), `max-width: 100%; padding: 0;` on `.ast-container` for full-bleed bands, and strict `body.page-id-<ID> .elementor-<ID>` scoping to prevent cross-page regressions.
+ ### 10.12 `scripts/visual_diff.py` (Playwright Capture & Pillow Headless Diffing)
+ """Headless Playwright screenshot capture (NEVER Selenium) and Pillow visual diff calculator."""
+ def capture_playwright_screenshot(
+     url: str,
+     output_png: Path,
+     width: int = 1440,
+     height: int = 900,
+ ) -> Result[Path]:
+     """Capture scroll-hydrated screenshot via Playwright sync_playwright with Chrome->Chromium fallback."""
+         from playwright.sync_api import sync_playwright
+     except ImportError as exc:
+         return Result.fail(AppError("BROWSER_ERROR", f"Playwright missing: {exc}"))
+         output_png.parent.mkdir(parents=True, exist_ok=True)
+         with sync_playwright() as pw:
+             browser = _launch_chromium(pw)
+                 _scroll_and_screenshot(browser, url, output_png, width, height)
+             finally:
+                 browser.close()
+         return Result.ok(output_png)
+     except Exception as exc:
+         return Result.fail(AppError("BROWSER_ERROR", f"Playwright capture failed: {exc}"))
+ def _launch_chromium(pw: Any) -> Any:
+         return pw.chromium.launch(channel="chrome", headless=True)
+     except Exception:
+         return pw.chromium.launch(headless=True)
+ def _scroll_and_screenshot(browser: Any, url: str, output_png: Path, width: int, height: int) -> None:
+     ctx = browser.new_context(viewport={"width": width, "height": height})
+     ctx.add_init_script("Object.defineProperty(navigator, 'webdriver', {get: () => undefined});")
+     page = ctx.new_page()
+     page.goto(url, wait_until="domcontentloaded", timeout=30000)
+     page.wait_for_selector("h1, h2, section, .elementor", timeout=15000)
+     page.evaluate("async () => { for (let y = 0; y <= document.body.scrollHeight; y += 400) { window.scrollTo(0, y); await new Promise(r => setTimeout(r, 120)); } window.scrollTo(0, 0); }")
+     page.screenshot(path=str(output_png), full_page=True)
+ | **5. Playwright & Visual Diff Quality** | **Playwright (`sync_playwright`, NEVER Selenium)** + Pillow `ImageChops`, Awansoft `.e-con::before`/`.e-lazyloaded` guards, 0 nested ifs, $\le 15$ line funcs | **20 / 20** |
```
