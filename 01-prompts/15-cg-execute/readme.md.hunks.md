# AI Merge Hunk Packet: `readme.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ 1. **Autofixer-First Execution:** Run deterministic AST autofixers first on target files (`05-guideline-autofixer.py`, `08-naming-autofixer.py`, `07-relative-path-fixer.py`) to automatically resolve 80-90% of mechanical violations. (LF is enforced automatically by Git, `.gitattributes`, `.editorconfig`, IDE `"files.eol": "\n"`, and `gitmap cpf/cbf/cfr/cpc` — do NOT run `04-newline-fixer.py` after routine edits.)
+ 3. **Linter Verification & File Recording:** Execute targeted file-level linters/autofixers on specifically modified files (`exit 0`). Atomically record all modified files into `.ai-memory/temp/recent-file-changes.json` under lock (`python 03-ai-scripts/33-test-inventory-generator.py --record <files...>`). DO NOT run `06-cicd-local-runner.py`, build checks, or test suites during routine execution turns (verified locally; CI/CD is checked ONLY when CI/CD is working and public, otherwise verify locally and treat CI/CD as unavailable).
+ - [ ] **NO TEST RUNNING (TOTAL BAN):** NEVER run any tests using Python scripts (`06-cicd-local-runner.py`, `pytest`, runner scripts), Go (`go test ./...`), or any test runner during routine execution turns. Testing is verified locally; check CI/CD ONLY when CI/CD is working and public, otherwise verify locally and treat CI/CD as unavailable.
+ - [ ] **NO BUILD CHECKING (TOTAL BAN):** NEVER run build commands (`go build`, `npm run build`, compiler checks) to verify compilation. Build verification is done locally; check CI/CD ONLY when CI/CD is working and public, otherwise verify locally and treat CI/CD as unavailable.
+ - [ ] **LOCAL BUILD & TEST VERIFICATION (R1):** Testing and verification: build and test LOCALLY. Do NOT rely on CI/CD checking. Check CI/CD ONLY when BOTH conditions hold: (1) CI/CD is working, AND (2) CI/CD is public. If either condition fails, verify locally and treat CI/CD as unavailable.
+ - **NO BUILD CHECKING (TOTAL BAN):** NEVER run build commands (`go build`, `npm run build`, compiler checks) to verify compilation. Build verification is done locally; check CI/CD ONLY when CI/CD is working and public, otherwise verify locally and treat CI/CD as unavailable.
```
