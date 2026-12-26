# AI Merge Hunk Packet: `skill.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ - **Standard Error Return Type:** All Go packages returning structured failure metadata MUST return `*apperror.AppError` / `*appfault.AppError`.
+ - **Package Naming:** Use `cli/apperror` (`apperror.AppError`) in GitMap or `04-code/golang/pkg/appfault` (`appfault.AppError`) to keep error contracts uniform and non-stuttering.
+ - **Monadic Result Containers:** Prefer single-return Result wrappers (`result.Wrap[T]`, `result.Result[T]`, `ResultSlice[T]`, `ResultMap[K, V]`) over raw error swallowing.
+ - **Leaf Error Sovereignty:** Catch and handle errors at the point of origin; never swallow errors or exit inside leaf functions.
+ | 9 | Go functions return `*apperror.AppError` / `*appfault.AppError` or monadic `Result[T]` / `result.Wrap[T]`. | [ ] |
+ | 12 | CI/CD pipelines remain enabled and green; `.ai-memory/coding-guidelines.md` == `.cursorrules` == `34-compiled-simple-coding-guidelines.md`. | [ ] |
```
