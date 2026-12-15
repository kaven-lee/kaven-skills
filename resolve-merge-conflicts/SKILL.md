---
name: resolve-merge-conflicts
description: Read the current branch and the merge source branch, then resolve an in-progress merge or rebase conflict. Resolve mechanical conflicts directly and say which side was kept. Ask the user before choosing when both sides change behavior. Leave the commit until the user explicitly asks. Use when resolving an in-progress git merge conflict or rebase conflict, or when the user says 解决冲突, 合并冲突, or merge conflict.
---

# Resolve merge conflicts

## 1. Read both branches

Done when the current branch, the merge or rebase source branch, and every unmerged file are known.

- Current branch: `git branch --show-current`
- Merge in progress: source from `git name-rev --name-only MERGE_HEAD`, cross-check `.git/MERGE_MSG` when the name is ambiguous
- Rebase in progress: the branch being replayed is in `.git/rebase-merge/head-name` or the matching `.git/rebase-apply` record; the target is `onto`
- Unmerged files: `git diff --name-only --diff-filter=U`

When no merge or rebase is in progress and no file is unmerged, report the current branch, say there is nothing to resolve, and stop.

## 2. Classify each hunk

Done when every hunk is marked mechanical or a tradeoff. Read both commit messages and the code around the conflict first, so each side's intended behavior is clear.

Resolve a mechanical conflict directly, and record which side was kept:

- Whitespace, formatting, or import and declaration order
- One side already contains the other side's change
- A generated file that the project's existing command can regenerate

Ask the user before a tradeoff. Leave that hunk untouched until they choose:

- Both sides change behavior, copy, an API, or data, and both cannot be kept
- A binary file
- Neither side clearly matches the purpose of this merge

Ask every tradeoff in one pass. For each one, name the file, say what each side did, and give one recommended option. After the user answers, write only the side they chose.

## 3. Write the resolution

Done when conflict markers are gone, every intent that can coexist is still present, and the resolution adds no behavior that neither side had.

- Where both intents can coexist, combine them
- Resolve mechanical hunks using the classification from step 2
- Write tradeoff hunks only as the user chose
- `git add` resolved files so git marks them resolved
- Stop in the working tree. Leave the merge commit and `rebase --continue` until the user explicitly asks

## 4. Report

Done when the report names the current branch, the source branch, which side was kept for each resolved file, and any tradeoff still waiting on the user.
