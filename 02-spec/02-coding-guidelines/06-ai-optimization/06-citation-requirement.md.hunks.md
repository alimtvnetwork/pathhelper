# AI Merge Hunk Packet: `06-citation-requirement.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ > **/learn** Eliminate absolute filesystem paths, Windows drive letters, and `file:` URIs; anchor all decisions and rules directly to canonical `02-spec/` relative paths.
+ - [ ] `/learn` Never output absolute filesystem paths (`/home/...`, `<drive>:/...`) or `file:` URIs in any repository documentation or plans.
+ ### 1. Total Ban on Absolute Paths & `file:` URIs in Repository Files
+ - **TOTAL BAN:** NEVER write absolute filesystem paths (e.g. `/absolute/path/to/...`, `<USERPROFILE>/...`, `/home/...`) or absolute URI schemes (`file-uri:///absolute/path/to/work/...`, `file-uri:///absolute/path/to/`) inside markdown plans, subtask files, code comments, citations, or committed repository files.
+ - [SSH Commands](<file-uri>:///absolute/path/to/...) — Why: Defines required behavior.
+ - [App Error Docs](<file-uri>:///absolute/path/to/02-spec/05-coding-guidelines/04-error-handling.md) — Why: Standards for returning results.
+ - [cmd/main.go](<file-uri>:///absolute/path/to/cmd/main.go) — Why: Target file.
+ If an agent outputs absolute file paths (`<file-uri>:///` or drive letters) into repository markdown files or plans, or enforces a rule without citing a valid relative spec path, it has failed the anti-hallucination contract.
```
