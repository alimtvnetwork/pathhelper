# AI Merge Hunk Packet: `readme.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ | [`11-execute-pending-task-by-number-blind.md`](11-execute-pending-task-by-number-blind.md) | 1.2.0 | One Task by Number | Blind instruction: execute ONLY the numbered task(s) the user names ("do task N"), fresh `gitmap pull` before every task (`gitmap pa` when stale), no builds/tests/E2E, one atomic commit + push per task, finished tasks go to `review/` as "Done — In Review" and reach `completed/` only on user approval. |
+ ├── 11-execute-pending-task-by-number-blind.md  # One numbered task per command; STEP 0 pull-first; review lifecycle.
```
