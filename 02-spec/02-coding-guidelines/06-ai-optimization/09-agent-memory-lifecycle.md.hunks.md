# AI Merge Hunk Packet: `09-agent-memory-lifecycle.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ - [ ] `/goal` Transition completed tasks from `pending/` and `active/` directories into `completed/` upon subtask resolution.
+ - [ ] `/learn` Persist session chat histories (user prompts given, short discussion/responses, files read per task, files modified/created/deleted per task) into `.ai-memory/learned/` and index in `learned/readme.md`.
+ - **Pending/Active Tasks:** Files in `pending/` and `active/` must be moved to `completed/` upon task completion.
+ - **Session Chat History Persistence:** Session checkpoints MUST log chronological user prompts, short discussion/AI response summaries, files read per task, and files modified/created/deleted per task in `.ai-memory/learned/`.
+ <!-- ❌ FORBIDDEN: Leaving completed tasks in pending/ or omitting chat history & per-task file audits -->
+ <!-- ✅ REQUIRED: Moving completed tasks to completed/ & logging chat histories in learned/ -->
+ .ai-memory/plans/completed/01-resolved-task.md     # Archived in completed/
+ .ai-memory/learned/36-chat-history-session.md      # Prompts, discussion, files read/modified by task
```
