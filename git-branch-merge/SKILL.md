---
name: git-branch-merge
description: 用于处理 Git 分支合并的完整工作流 Skill。当用户提到"分支合并"、"merge 分支"、"将 dev 合并到"、"合并代码"、"git merge"、"合并到发布分支"、"发布前合并"，或描述需要把某个开发分支合入目标分支的场景时，必须使用此 skill。适用于日常开发合并、发布前合流、hotfix 合入主干等场景。即使用户没有明确说"skill"，只要涉及多分支合并操作，都应主动触发此 skill。
---

# Git 分支合并 Skill

本 Skill 帮助用户安全、规范地执行 Git 分支合并操作，包括：冲突检测与处理建议、合并前检查、合并命令生成、合并后验证步骤。

---

## 第一步：信息收集

在执行任何操作之前，先向用户确认以下信息（如果用户已提供，跳过对应问题）：

| 参数 | 说明 | 示例 |
|------|------|------|
| `sourceBranch` | 要合并进来的开发分支 | `feature/login`、`dev`、`hotfix/bug-123` |
| `targetBranch` | 目标分支（要合入的分支） | `release/1.0`、`main`、`master` |
| `remote` | 远程仓库名称（默认 `origin`） | `origin`、`upstream` |
| `mergeStrategy` | 合并策略（默认普通 merge） | `merge`、`squash`、`rebase` |
| `needPush` | 合并完成后是否推送到远程 | 是 / 否 |

> 如用户只提供了两个分支名，其余参数使用默认值并告知用户。

---

## 第二步：生成合并命令序列

根据收集到的参数，生成以下完整命令序列，并逐步解释每条命令的作用：

### 2.1 标准 Merge 流程（默认）

```bash
# ========== 合并前准备 ==========

# 1. 确保工作区干净（有未提交改动时先 stash）
git status

# 2. 切换到目标分支
git checkout <targetBranch>

# 3. 拉取目标分支最新代码
git pull <remote> <targetBranch>

# 4. （可选）查看源分支的最新提交情况
git log <remote>/<sourceBranch> --oneline -10

# ========== 执行合并 ==========

# 5. 将源分支合并进目标分支
git merge <remote>/<sourceBranch>
# 或者如果本地已有该分支：
# git merge <sourceBranch>

# ========== 合并后验证 ==========

# 6. 查看合并结果
git log --oneline -5

# 7. 推送到远程（如需要）
git push <remote> <targetBranch>
```

### 2.2 Squash Merge 流程（合并为单个提交）

```bash
git checkout <targetBranch>
git pull <remote> <targetBranch>
git merge --squash <sourceBranch>
git commit -m "feat: merge <sourceBranch> into <targetBranch>"
git push <remote> <targetBranch>
```

### 2.3 Rebase 流程（保持线性历史）

```bash
git checkout <sourceBranch>
git pull <remote> <sourceBranch>
git rebase <targetBranch>
# 处理冲突（如有）...
git checkout <targetBranch>
git merge <sourceBranch>  # Fast-forward merge
git push <remote> <targetBranch>
```

---

## 第三步：冲突处理指引

如果合并过程中出现冲突，按以下步骤引导用户：

### 3.1 查看冲突文件
```bash
git status
# 找到标记为 "both modified" 的文件
```

### 3.2 逐文件解决冲突

冲突标记格式：
```
<<<<<<< HEAD (targetBranch 的内容)
当前分支的代码
=======
sourceBranch 的代码
>>>>>>> sourceBranch
```

解决方式：
- **保留目标分支**：删除 `=======` 之后到 `>>>>>>>` 的内容及标记
- **保留源分支**：删除 `<<<<<<< HEAD` 到 `=======` 的内容及标记  
- **两者合并**：手动编辑保留需要的内容，删除所有冲突标记

### 3.3 标记冲突已解决并继续
```bash
git add <conflicted-file>
git merge --continue
# 或：git commit
```

### 3.4 放弃合并（回到合并前状态）
```bash
git merge --abort
```

---

## 第四步：常见场景快速参考

> 详细场景见 `references/scenarios.md`

| 场景 | 推荐命令 |
|------|---------|
| dev → release（日常发布） | 标准 merge |
| feature → main（功能上线） | Squash merge（保持 main 历史整洁） |
| hotfix → main + dev（紧急修复） | 标准 merge，需合并两个分支 |
| 多人协作 rebase | rebase + force-push（需团队对齐） |

---

## 第五步：输出格式规范

向用户输出时，按以下结构组织回复：

1. **📋 合并计划确认** — 列出 sourceBranch、targetBranch、策略
2. **🔧 完整命令序列** — 带注释的可直接执行的命令块
3. **⚠️ 注意事项** — 针对当前场景的风险提示（如 force-push 风险、需要 code review 等）
4. **✅ 验证步骤** — 合并完成后如何确认结果正确

---

## 注意事项

- **永远不要** 在未确认工作区干净的情况下直接执行 merge
- 合并到 `main`/`master` 前，建议先在测试环境验证
- Rebase 后 force-push 会重写历史，团队协作场景需谨慎
- 若目标是受保护分支（protected branch），通常需要通过 PR/MR 流程，无法直接 push

如需了解更多具体场景的处理方式，请查阅 `references/scenarios.md`。
