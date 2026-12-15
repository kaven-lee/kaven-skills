---
name: resolve-merge-conflicts
description: Handle conflicts already produced by a Git merge or rebase. Identify both sides' changes, merge compatible content, ask before a behavior tradeoff, then stage per file and verify.
disable-model-invocation: true
---

# Resolve an in-progress Git conflict

## 1. Confirm the operation and both sides

Start with `git status` to see the operation type and existing changes, and `git diff --name-only --diff-filter=U` to list unresolved paths. When there are no unresolved paths, report the current branch and operation state and stop. If the conflicts come from some other operation, explain the situation and stop.

Use `git rev-parse --git-path <path>` to locate Git state files, so worktrees are covered. Use `git ls-files -u` to see each path's index stages.

| Operation | Stage 2 (ours) | Stage 3 (theirs) |
| --- | --- | --- |
| merge | Current `HEAD`; branch from `git branch --show-current` | The incoming `MERGE_HEAD`; cross-check the source with `MERGE_MSG` |
| rebase | The target base plus commits already replayed, which is the current `HEAD` | The original-branch commit being replayed, usually `REBASE_HEAD` |

During a rebase, read the original branch and the target base from `head-name` and `onto` under `rebase-merge` or `rebase-apply`. When a branch name cannot be confirmed, report the commit ID. Do not guess the branch from ours/theirs.

## 2. Judge hunk by hunk, then ask in one pass

Read both sides' commit messages, the surrounding context, and edits already in the working tree. Use `git show ":1:path"` for the common base; stages 2 and 3 work the same way. When a stage is missing, use the status to check for an add, delete, or rename. Do not treat a missing stage as an empty file.

- Cases that can be handled directly include formatting or ordering with no semantic effect, one side already containing the other side's change, and changes whose intents can coexist. For generated files, resolve the source files first, then regenerate with the project's existing command.
- When behavior, copy, an API, or data are mutually exclusive, when a delete conflicts with a modification, when the conflict is binary, or when the intent cannot be judged, leave the hunk as it is. List every pending choice at once. For each item, give the file and location, what each side does, numbered options, and the reason for the recommendation. Wait for the user's choice before writing the related conflict hunks.

## 3. Resolve per path and verify

- Keep changes that are compatible on both sides, and keep edits the user already made. Handle mutually exclusive parts according to the user's choice. Do not introduce extra behavior.
- Check the whole file. Run `git add -- <path>` only after every conflict hunk is handled and no markers remain. When the path should be deleted, use `git rm -- <path>`. If staging would also pick up unrelated edits, leave the file as it is and say why.
- Use `git diff --cached --check -- <resolved paths>` to check for markers and whitespace problems, review the staged diff, and run the relevant tests. List unresolved paths again and check `git status`. Report that this round's conflicts are cleared only when the unresolved list is empty.
- Report both branches or commits, what was kept in each file, the staging state, the verification result, and any choices still pending. Unless the user explicitly asks, stop in the current operation: do not commit and do not run `git rebase --continue`.
