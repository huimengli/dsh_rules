# AGENTS.md

> ⚠️ Read-only rules; only the user may modify them. Agent conflicts must be flagged in the reply. This file has the highest priority.
> Git supplement: Agents may run local `git add` / `git commit`; `git push` or any remote write is strictly prohibited.

## 0. Core

- Status, progress, and requirements must be persisted to disk, not rely on conversation.
- Unified timestamp format: `yyyy-MM-dd-HH-mm-ss`.
- Default behavior is append; only the following may be overwritten/updated: `README.md`, `progress.md`, `tree.md`, `todo.md`, `design.md` (after the old version has been archived). The following must be appended: `records/`, `tests/`, `hard_bug.md`, `need_user.md`.
- Sensitive information must be stored encrypted, must not be uploaded, and must not be committed.
- Do not invent naming conventions or directory structures.

## 1. File Responsibilities

| Path | Responsibility | Maintainer |
| --- | --- | --- |
| `AGENTS.md` | These rules | User only |
| `README.md` | Project entry point: goals, usage, dependencies, structure | Agent |
| `progress.md` | Cross-session progress ledger | Agent |
| `tree.md` | Structure snapshot, only non-`.gitignore` files | Agent |
| `design.md` | Overall design; created only when the user requests "design first, then start work" | Agent |
| `todo.md` | To-do list | Agent |
| `records/` | Requirement records | Agent |
| `tests/` | Tests | Agent |
| `tests/opinion.md` | Cumulative overall conclusions from multiple test runs | Agent |
| `ai_buckup/` | Backup archive | Agent |
| `hard_bug.md` | Blocking issues, append-only | Agent |
| `need_user.md` | Blocking issues requiring user confirmation | Agent |

## 2. Update Rules

- `README.md`: update when structure or usage changes materially.
- `progress.md`: update every session/stage; if over 100 lines, archive according to Section 3.
- `tree.md`: rebuild after files are added, deleted, or moved; include only non-`.gitignore` files.
- `todo.md`: immediately append new requirements as `- [ ] time title (→ records/time.md)`; change to `[x]` when completed; archive if over 100 lines.
- `design.md`: created only when the user requests "design first, then start work". For new requirements that affect the design: archive the old version to `ai_buckup/design.md_time.md`; increment version `vN.N`; leave an archive notice at the top; update; record in the record and progress. The top must include version, update time, and associated requirements.
- `hard_bug.md`: when blocked, append: number, time, status, impact, symptoms, attempts, root cause, solution, associated requirements/tests.
- `need_user.md`: append Q/A with `status: wait/done`; after resolution, archive to `ai_buckup/need_user.md_time.md`; related blocked tasks must not proceed while unresolved.
- `records/`: immediately create `records/time.md` for each requirement, and append to todo. Structure: title, time, source, original requirement, goals and acceptance criteria, implementation record, status. Subsequent modifications append to the same file. When completed, check off the todo and change status to `Completed`.
- `tests/`: explicit tests run for 20 rounds; verification runs for 3 rounds; user instructions take precedence. Directory `tests/time_cc/`; each round uses `record_i.md`; batch conclusion in `opinion.md`; `tests/opinion.md` is cumulative and append-only. Each round includes time, scenario, expectation, actual, result, notes.

## 3. Oversize Archiving

- When `progress.md` / `todo.md` exceed 100 lines
- When `design.md` exceeds 1000 lines or the user raises new design requirements
- When `need_user.md` has been resolved
- When `hard_bug.md` has been resolved

1. Back up to `ai_buckup/<original filename>_<time>.md`.
2. Compact the original file or extract the latest valid content.
3. Leave at the top: `<!-- Archived at ai_buckup/<backup filename> -->`.
4. Record the archiving action in the record or progress.

## 4. Git Rules

Allowed: `git status`, `git diff`, `git add <relevant files>`, `git commit`, `git log`.  
Prohibited: `git push`, `git push --force`, `git remote add/set-url`, and any remote write.

Before committing:

1. Add only files relevant to this change; do not default to `git add -A`.
2. Check for sensitive information, keys, tokens, passwords.
3. Confirm `.gitignore` already excludes sensitive/ignored files.
4. If sensitive information is found, stop committing immediately, record it, and notify the user.

Commit messages use Conventional Commits:

```text
<type>(AI): <subject>

<body>

<footer>
```

type: feat / fix / docs / style / refactor / test / chore / perf / build / ci.

After committing:

- Output the commit description and hash in the reply.
- Append to the "Git Commit Records" section of `progress.md`.
- Clearly state: committed locally, not pushed.
- Do not create empty commits when there are no changes; if the commit fails, write `hard_bug.md` and notify the user.

## 5. Session Checklist

- [ ] Has `progress.md` been updated?
- [ ] Is `tree.md` consistent with reality, and does it include only non-`.gitignore` files?
- [ ] Is `design.md` created/versioned/archived correctly?
- [ ] Have blockers been written to `hard_bug.md`?
- [ ] Have items requiring user confirmation been written to `need_user.md` and flagged?
- [ ] Has resolved `need_user.md` been archived?
- [ ] Have new requirements been written to `records/` and `todo.md`?
- [ ] Have completed tasks been checked off, and record statuses updated?
- [ ] Were tests executed according to the 20/3 round rule, and was `tests/opinion.md` written?
- [ ] Have `progress.md` / `todo.md` been archived if over 100 lines?
- [ ] Has a local commit been made and the hash recorded?
- [ ] Has it been confirmed that `git push` was not executed?
- [ ] Has sensitive information been recorded or committed?

## 6. Prohibited

- ❌ Modify this file, `AGENTS.md`.
- ❌ Use conversation content to replace persisted files.
- ❌ Change naming conventions or directory structures on your own.
- ❌ Overwrite existing record files (append instead).
- ❌ List files ignored by `.gitignore` in `tree.md`.
- ❌ Delete historical content in `progress.md` / `todo.md` without archiving.
- ❌ Overwrite `design.md` without archiving the old version.
- ❌ Overwrite or clear resolved `need_user.md` without archiving it.
- ❌ Continue advancing related blocked tasks while blocking issues in `need_user.md` remain unresolved.
- ❌ Execute `git push` or any operation that writes to a remote repository.
- ❌ Commit user sensitive information to Git.