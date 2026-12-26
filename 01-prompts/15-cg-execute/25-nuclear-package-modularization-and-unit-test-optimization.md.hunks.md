# AI Merge Hunk Packet: `25-nuclear-package-modularization-and-unit-test-optimization.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ - **R1 Zero Builds or Test Suites (TOTAL BAN).** NEVER run `go build`, `npm run build`, `vite build`, `go test ./...`, `pytest`, `npm test`, or `03-ai-scripts/06-cicd-local-runner.py`. Verify builds and suites locally; check CI/CD ONLY when CI/CD is working and public, otherwise verify locally and treat CI/CD as unavailable. Routine turns must never waste time on heavy compilation/tests. Only explicit user command lifts this.
+ - [ ] NO TEST RUNNING (TOTAL BAN): Never run any tests using Python scripts (`06-cicd-local-runner.py`, `pytest`, runner scripts), Go (`go test ./...`), or any test runner during routine execution turns. Testing is verified locally; check CI/CD ONLY when CI/CD is working and public, otherwise verify locally and treat CI/CD as unavailable.
+ - [ ] NO BUILD CHECKING (TOTAL BAN): Never run build commands (`go build`, `npm run build`, compiler checks) to verify compilation. Build verification is done locally; check CI/CD ONLY when CI/CD is working and public, otherwise verify locally and treat CI/CD as unavailable.
+ - [ ] LOCAL BUILD & TEST VERIFICATION (R1): Testing and verification: build and test LOCALLY. Do NOT rely on CI/CD checking. Check CI/CD ONLY when BOTH conditions hold: (1) CI/CD is working, AND (2) CI/CD is public. If either condition fails, verify locally and treat CI/CD as unavailable.
```
