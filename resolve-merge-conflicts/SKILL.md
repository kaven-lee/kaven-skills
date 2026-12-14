---
name: resolve-merge-conflicts
description: 读取当前分支和合并来源分支，解决进行中的 merge 或 rebase 冲突。机械冲突直接解开并说明采用了哪一侧；行为取舍先问用户，提交留到用户明确要求之后。Use when resolving an in-progress git merge conflict or rebase conflict, or when the user says 解决冲突, 合并冲突, or merge conflict.
---

# 解决合并冲突

## 1. 读取双方分支

完成标准：说得出当前分支，以及合并或 rebase 的来源分支；列得出全部未解决文件。

- 当前分支：`git branch --show-current`
- 合并进行中：来源用 `git name-rev --name-only MERGE_HEAD`，必要时对照 `.git/MERGE_MSG`
- rebase 进行中：正在重放的分支在 `.git/rebase-merge/head-name` 或 `.git/rebase-apply` 的对应记录里，目标在 `onto`
- 未解决文件：`git diff --name-only --diff-filter=U`

工作区没有进行中的合并或 rebase，且没有未解决文件时：报告当前分支，说明当前没有可解的冲突，然后停止。

## 2. 给每个冲突块分类

完成标准：每个冲突块都标成「机械」或「取舍」。先读两侧提交说明和冲突周围的代码，弄清各自要保住的行为。

机械冲突直接解开，并在结果里写明采用了哪一侧：

- 空白、格式、import 或声明顺序
- 一侧的改动完整包含另一侧
- 生成文件可以按项目既有命令重新生成

取舍先问用户。选定之前，这个冲突块保持不动：

- 两侧都改了行为、文案、接口或数据，而且不能同时保留
- 二进制文件
- 看不出哪一侧符合这次合并的目的

一次问完全部分取舍。每一项给出文件、两侧分别做了什么，并给出一个推荐选项。用户回答后，只按选定的那一侧写。

## 3. 写入解法

完成标准：冲突标记已经消失；两侧意图能并存的都还在；没有写出两侧都不存在的新行为。

- 能同时保留时，合成一份
- 机械冲突按第 2 步的分类解开
- 取舍只按用户的选择写
- `git add` 已解决的文件，让 git 把它们标成已解决
- 停在工作区。合并提交和 `rebase --continue` 留到用户明确要求之后

## 4. 回报

完成标准：回报里有当前分支、来源分支、每个已解文件采用了哪一侧，以及还在等用户决定的取舍。
