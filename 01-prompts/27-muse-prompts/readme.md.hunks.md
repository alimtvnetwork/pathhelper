# AI Merge Hunk Packet: `readme.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ > **Verified Lessons:** Read the "Verified Lessons" section at the end of this file BEFORE acting. It records verified failures and mandatory pre-start learning. Do not skip it.
+ | 1 | Step 1 — GitLab GitMap Script Runner FIRST, 7-Zip & AGM | Verify `7z`; install GitMap FIRST cleanly via public GitLab script runner (`curl -fsSL https://gitlab.com/rup-gitlab/deploy-gitmap/-/raw/main/install.sh \| bash` / `irm https://gitlab.com/rup-gitlab/deploy-gitmap/-/raw/main/install.ps1 \| iex`); install AGM alongside via `rup-gitlab/deploy-antigravity-manager`; publish GitMap releases via `03-ai-scripts/78-gitmap-gitlab-deploy.py`; verify `gitmap version`, `agm version`, and `gh --version` | Internet / 7-Zip |
+ | 2 | Step 2 — Dual Login (GitHub & GitLab), SSH Keygen & Hard Gate | `gitmap login status`, `gh auth status`, `ssh -T git@github.com`, `glab auth status`, `ssh -T git@gitlab.com` fast-path bypass; if not logged in, ask user for SSH key format/sequence (`<operator>-muse<sequence>-<tag>`), generate key via GitMap or ssh-keygen, share public key immediately before learning, guide user to add to BOTH GitHub and GitLab, wait for user confirmation (`[DONE]`), verify dual SSH connectivity and CLI; strict ban on Gmail and unapproved personal email | Step 1 |
+ | 2.5 | Step 2.5 — Muse Approved Websites (28), Direct Protocols (8) & Approvals | Configure all 8 direct network protocols (`protocol_ssh` .. `protocol_socket`), all 28 approved websites (`approved_websites.json`), and all 5 interactive approval button labels (`Always allow`, `Approve in browser`, `Allow`, `Authorize`, `Authorize GitHub`) via `gitmap muse sync-permissions --all --sync-websites --probe`, `harvest-websites`, `approve`, and `doctor` | Step 2 |
+ | 3 | Step 3 — Clone Default Repositories & Establish Side Chats | Clone 13 default repos (`gitmap-v28` Root SSOT, `repo-cache`, `supabase-running-v2`, `lara-publishing-v1`, `lara-quick-public`, etc.) using `gitmap clone <url> <destination>`; seed side chats + vault repos; secondary repos require explicit approval | Step 2.5 |
+ | 4 | Step 4 — Pull All Repositories | Run `gitmap pa` cleanly (with plain `git pull --ff-only` per repo fallback for legacy binaries) | Step 3 |
+ 6. **Local Verification:** Build and test LOCALLY. Do NOT rely on CI/CD checking. Check CI/CD ONLY when BOTH conditions hold: (1) CI/CD is working, AND (2) CI/CD is public. If either condition fails, verify locally and treat CI/CD as unavailable.
+ ## Private vs General — Difference List
+ The `private/` and `general/` variants are the same prompt with personal details filled in (`private/`) or replaced by bracketed placeholders (`general/`). Every difference is personalization only; all sections not listed below are byte-identical between the variants.
+ ### Diff claim (computed from the current files, not asserted)
+ | Pair | Private lines | General lines | Differing lines | Private-only lines | General-only lines | Similarity |
+ | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
+ | `01-muse-master-prompt.md` | 1201 | 1196 | 205 | 105 | 100 | 0.9145 |
+ | `02-muse-execute-task.md` | 213 | 205 | 34 | 21 | 13 | 0.9187 |
+ | **Total** | **1414** | **1401** | **239** | **126** | **113** | — |
+ "Differing lines" = lines present in one variant only (deleted-from-private + inserted-in-general), counted with a line diff over the current files. "Similarity" = difflib ratio.
+ ### Section-by-section differences — `01-muse-master-prompt.md` (15 items)
+ 1. **Title header + opening block** — variant label `(PRIVATE)` vs `(GENERAL)`; operator-specific URLs (`karim-california`) vs placeholders (`<your-github-org>` / `[your-primary-cli-repo]`).
+ 2. **Actionable Agent Checklist** (6 lines) — Step 3 side-chat counts & custom-skill repo path (`gitmap-v28` vs `[your-primary-cli-repo]`).
+ 3. **§1 Identity & Mission** (10 lines) — operator: MD ALIM UL KARIM (`karim-california`, GMT+8) vs `[your name]`, `[your email]`, `[your-github-username]`.
+ 4. **§1.1 Runtime Execution Metadata & Operator Source Attribution** (2 lines) — operator identity line.
+ 5. **Step 1: GitLab Script Runner FIRST, AGM & 7-Zip** (3 lines) — source-build fallback clone URL (`karim-california/gitmap-v28` vs `<your-github-org>/[your-primary-cli-repo]`).
+ 6. **Step 2: Login Before Cloning & Hard Gate Protocol** (8 lines) — operator name / GitHub account and node-name examples.
+ 7. **Step 3: Clone Default Repositories & Establish Side Chats** (90 lines, the largest difference) — repo table (13 named repos + Supabase external-service note vs placeholder names), canonical guidelines URL, STALE REPO BAN target, repo counts, side-chat seeding.
+ 8. **Step 5: Read Master Prompt, Custom Skills & Ingest Operating Contract** (2 lines) — custom-skill paths (`gitmap-v28` vs `[your-primary-cli-repo]`).
+ 9. **Step 6: Memory Synchronization & Vault Training** (2 lines) — codebase paths for `gitmap llm train` / skills.
+ 10. **Step 7: Connect Email** (24 lines each side) — `go-email-reader` (private) vs `[your email CLI/tool]` (general).
+ 11. **Final status report** (10 lines) — GitHub/GitLab account, 13 Default Repos list (named repos) vs placeholders, side chats.
+ 12. **§4.3 Title Convention** (9 lines each side) — Literally / Letterly (private) vs the operator's app (general).
+ 13. **Phase 7 — Verification, Secrets Gate, Atomic Push & Local Verification** (2 lines) — date & time standard: GMT+8 display (private) vs `[your display timezone]` (general); "writes back to the user" vs "writes back to the operator".
+ 14. **Phase 8 — Muse Memory IO** (2 lines) — standing SMTP pre-approval tool: `go-email-reader` (private) vs `[your email CLI/tool]` (general).
+ 15. **Phase 9 — Master Verification Checklist** (6 lines) — V-05 canonical repo URL, V-10 email tool name.
+ *(Note: Both Step 2.5 Muse Approved Websites/Direct Protocols and §7.8 Gist Catalog now share authoritative `karim-california` Gist links & `approved_websites.json` / `buttons.json` defaults identically across `private/` and `general/`.)*
+ ### Section-by-section differences — `02-muse-execute-task.md` (2 items)
+ 1. **Title header + opening block** — variant label `(PRIVATE)` vs `(GENERAL)`; private block 56 lines, general block 55 lines.
+ 2. **Must Follow Execution Invariants** (17 lines) — GitMap clone details; item 11 **Operator Title Convention (Literally / Letterly)** exists only in private, so the items after it are renumbered in general.
+ ### Identical sections
+ All sections not listed above are byte-identical between the variants, including the 9-step ritual structure, the Turbo Mode matrix, coding standards, the V6 engine phases, the verification checklists, and all appendices.
+ Testing and verification: build and test LOCALLY. Do NOT rely on CI/CD checking. Check CI/CD ONLY when BOTH conditions hold: (1) CI/CD is working, AND (2) CI/CD is public. If either condition fails, verify locally and treat CI/CD as unavailable.
+ Verify locally with the repository runner script:
+ ### 3. GitMap GitLab Script Runner Primary & Developer Fallback
+ GitMap installs FIRST via the public zero-credential GitLab deployment script runner (`rup-gitlab/deploy-gitmap`), and updates publish via `78-gitmap-gitlab-deploy.py` (`scripts/deploy-gitlab.{ps1,sh}`):
+ - **Primary Installation (GitLab Deployment Script Runner):**
+ - **Publish GitMap Updates to GitLab:** `python 03-ai-scripts/78-gitmap-gitlab-deploy.py` (`scripts/deploy-gitlab.ps1` / `scripts/deploy-gitlab.sh`)
+ - **Developer Source Build Fallback:**
+   3. Clone `gitmap-v28` (`git clone git@github.com:karim-california/gitmap-v28.git ~/workspace/repos/gitmap-v28`).
+   4. Build from source (`cd cli && go build -o ../bin/gitmap .`) and swap cleanly:
+      gitmap swap-binary --from bin/gitmap --kill --force
+ ### 4. Workstation Bootstrapping via `repo-cache/scripts/` & Trailing AGM Orchestration
+ Muse leverages `repo-cache/01-os-optimization/scripts/` and `repo-cache/17-muse-automation-connect/scripts/` for OS/chat maintenance, and follows `.agents/skills/agm-test-and-deploy-orchestration/skill.md` inside AGM queues so E2E tests and deployments consolidate onto a single trailing `[AGM-CONSOLIDATED-E2E-TEST-AND-DEPLOY]` run (`agm test run --consolidated --force --parallel`).
+ ### 5. Universal Public Prompt & Muse Onboarding Gists
+ Authoritative GitHub Gists (updated in-place via `03-ai-scripts/74-publish-muse-gists.py` and `03-ai-scripts/72-update-gist-prompts.py`):
+ - **Muse Onboarding (General, public):** [`e75dbfc1ff43a8c8f88195f68e96a5f4`](https://gist.github.com/karim-california/e75dbfc1ff43a8c8f88195f68e96a5f4)
+ - **Muse Onboarding (Private, secret):** [`4d6e347794cedca220f78c1ad5a7dc35`](https://gist.github.com/karim-california/4d6e347794cedca220f78c1ad5a7dc35)
+ - **Universal Binary Deployment (secret):** [`029a817118a07a7ff270eb1d8b20a6eb`](https://gist.github.com/karim-california/029a817118a07a7ff270eb1d8b20a6eb)
+ ## 2026-11-14 update — verified lessons (read before using these prompts)
+ > Added 2026-11-14 after a verified live session (GitMap binary v6.681.2). The prompt files in this folder now carry a `Verified Lessons` section: a root-cause analysis of verified failures (SSH mistaken for API auth, HTTP 401 on repo creation, pushes to nonexistent remotes, ignored clone flag, destructive defaults), mandatory pre-start learning (MCP server, `gitmap` skill, LLM training, `gitmap` skills — via binary `--help` and status output before acting), and how repo creation actually works (auth-state check first, verify-before-push, exact failure modes). Read that section in `private/01-muse-master-prompt.md` or `general/01-muse-master-prompt.md` in this folder before acting. The installed binary's `--help` output is authoritative; never claim a URL without verification output.
```
