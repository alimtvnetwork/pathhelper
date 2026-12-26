# AI Merge Hunk Packet: `38-map-dispatch-and-handler-lookup.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ - **R1 Zero Builds or Test Suites (TOTAL BAN).** NEVER run `go build`, `npm run build`, `vite build`, `go test ./...`, `pytest`, `npm test`, or `03-ai-scripts/06-cicd-local-runner.py`. Verify builds and suites locally; check CI/CD ONLY when CI/CD is working and public, otherwise verify locally and treat CI/CD as unavailable. Routine turns must never waste time on heavy compilation/tests. Only explicit user command lifts this.
+ - [ ] LOCAL BUILD & TEST VERIFICATION (R1): Testing and verification: build and test LOCALLY. Do NOT rely on CI/CD checking. Check CI/CD ONLY when BOTH conditions hold: (1) CI/CD is working, AND (2) CI/CD is public. If either condition fails, verify locally and treat CI/CD as unavailable.
```
