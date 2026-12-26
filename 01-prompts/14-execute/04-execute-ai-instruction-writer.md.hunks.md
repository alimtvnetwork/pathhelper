# AI Merge Hunk Packet: `04-execute-ai-instruction-writer.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ [/goal](slashCommand;goal) Autonomously act as an AI instruction writer, decomposing complex requirements into actionable sub-agents and specs in a continuous N-step self-loop with strict no-build and no-test execution (NEVER run build commands like `go build` or `npm run build`, and NEVER run test suites like `go test ./...` or `pytest` during routine execution turns; all compilation and testing are verified locally; CI/CD is checked ONLY when CI/CD is working and public, otherwise verify locally and treat CI/CD as unavailable). Spawn autonomous subagents (A = 2, H = 2) for parallel reading and modular spec generation, use GitMap high-speed commands as primary, establish a single-agent blueprint in Phase 1 (first 50% steps budget), and execute disjoint refactoring in Phase 2 (remaining 50% steps budget) with continuous self-looping until 100% complete and finalized with an atomic push.
+ 2. Local Build & Test Verification (R1): Testing and verification: build and test LOCALLY. Do NOT rely on CI/CD checking. Check CI/CD ONLY when BOTH conditions hold: (1) CI/CD is working, AND (2) CI/CD is public. If either condition fails, verify locally and treat CI/CD as unavailable.
```
