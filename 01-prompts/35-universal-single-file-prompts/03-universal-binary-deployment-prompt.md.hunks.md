# AI Merge Hunk Packet: `03-universal-binary-deployment-prompt.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ 11. **Trailing Consolidated E2E & Deploy Orchestration (`agm-test-and-deploy-orchestration`) + Canonical GitMap Runner:**
+    - When operating inside AGM-governed task queues, NEVER run raw tests/builds or trigger duplicate deploys mid-queue between queued prompts: enqueue separate test/deploy manifests via `agm test enqueue --stdin` -> `agm test` so E2E, full verification, and 1x consolidated local/GitLab deploy run **at the end** via `[AGM-CONSOLIDATED-E2E-TEST-AND-DEPLOY]` (`agm test run --consolidated --force --parallel`), skipping redundant LF-check loops.
+    - For **GitMap** releases, invoke `python 03-ai-scripts/78-gitmap-gitlab-deploy.py` (`scripts/deploy-gitlab.{ps1,sh}`); for **AGM**, invoke `python 03-ai-scripts/58-smart-build-and-deploy.py --gitlab` or `scripts/deploy-gitlab.ps1`.
```
