# Git 分支合并 - 场景详细参考

## 场景目录

1. [日常开发合并：dev → release](#场景1-日常开发合并)
2. [功能上线：feature → main](#场景2-功能分支上线)
3. [紧急修复：hotfix → main + dev](#场景3-hotfix-双向合并)
4. [长期分支同步：同步 main 的更新到 feature](#场景4-同步主干更新)
5. [合并后回滚](#场景5-合并后回滚)
6. [解决复杂冲突](#场景6-复杂冲突处理)

---

## 场景1：日常开发合并

**背景**：将 `dev` 分支的代码合并到 `release/1.2.0` 发布分支。

```bash
# Step 1: 检查本地状态
git status
# 如果有未提交内容，先暂存
git stash

# Step 2: 切换并更新目标分支
git checkout release/1.2.0
git pull origin release/1.2.0

# Step 3: 预览将要合并的提交（可选但推荐）
git log release/1.2.0..origin/dev --oneline

# Step 4: 执行合并
git merge origin/dev

# Step 5: 如无冲突，推送
git push origin release/1.2.0

# Step 6: 恢复之前暂存的内容（如有）
git stash pop
```

**验证**：
```bash
git log --oneline -10
git diff origin/release/1.2.0  # 应该没有差异
```

---

## 场景2：功能分支上线

**背景**：`feature/user-auth` 功能开发完成，合并入 `main`。

推荐使用 **Squash Merge**，让 `main` 分支历史保持整洁：

```bash
git checkout main
git pull origin main

# Squash：将 feature 的所有提交压缩为一个
git merge --squash feature/user-auth

# 编写有意义的提交信息
git commit -m "feat(auth): add user authentication module

- JWT token based login
- Password reset via email  
- Session management
Closes #42"

git push origin main
```

**优点**：main 分支每个 commit 对应一个完整功能，便于 revert。

---

## 场景3：Hotfix 双向合并

**背景**：`hotfix/payment-bug` 修复了生产 Bug，需同时合入 `main` 和 `dev`。

```bash
# === 合并到 main ===
git checkout main
git pull origin main
git merge hotfix/payment-bug
git push origin main

# 打 tag 标记修复版本（可选）
git tag -a v1.2.1 -m "hotfix: fix payment calculation bug"
git push origin v1.2.1

# === 合并到 dev（确保 dev 也包含此修复）===
git checkout dev
git pull origin dev
git merge hotfix/payment-bug
git push origin dev

# 删除已完成的 hotfix 分支（可选）
git branch -d hotfix/payment-bug
git push origin --delete hotfix/payment-bug
```

---

## 场景4：同步主干更新

**背景**：`feature/dashboard` 开发周期较长，需要把 `main` 的最新提交同步进来，避免后期大量冲突。

**方式一：Merge（保留历史，适合团队协作）**
```bash
git checkout feature/dashboard
git pull origin feature/dashboard
git merge origin/main
# 解决可能的冲突
git push origin feature/dashboard
```

**方式二：Rebase（线性历史，适合个人分支）**
```bash
git checkout feature/dashboard
git pull origin feature/dashboard
git rebase origin/main
# 解决可能的冲突，然后：
# git add <file>
# git rebase --continue
git push --force-with-lease origin feature/dashboard  
# 注意：需要 force push，告知团队成员
```

> ⚠️ `--force-with-lease` 比 `--force` 更安全，如果远程有你不知道的新提交，会拒绝 push。

---

## 场景5：合并后回滚

**如果发现合并有问题，如何撤销？**

### 5.1 合并刚完成，还未 push
```bash
# 方式一：直接重置到合并前的状态
git reset --hard ORIG_HEAD

# 方式二：保留工作区改动
git reset --merge ORIG_HEAD
```

### 5.2 已经 push 到远程
```bash
# 找到合并的 commit hash
git log --oneline -10

# Revert 合并提交（-m 1 表示保留第一个父提交，即 targetBranch）
git revert -m 1 <merge-commit-hash>
git push origin <targetBranch>
```

> ⚠️ 不要用 `git reset` + `force push` 来撤销已推送的合并，会影响其他人。

---

## 场景6：复杂冲突处理

### 使用可视化工具

```bash
# 使用内置 mergetool
git mergetool

# 或配置使用 VS Code
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'
git mergetool
```

### 查看三方对比
```bash
# 查看冲突文件的三个版本
git show :1:<file>  # 共同祖先
git show :2:<file>  # 当前分支（HEAD）
git show :3:<file>  # 被合并分支
```

### 批量接受一方的改动
```bash
# 全部使用当前分支（targetBranch）的版本
git checkout --ours <file>

# 全部使用来源分支（sourceBranch）的版本
git checkout --theirs <file>

git add <file>
```

---

## 分支命名约定参考

| 分支类型 | 命名格式 | 示例 |
|---------|---------|------|
| 功能开发 | `feature/<描述>` | `feature/user-login` |
| Bug 修复 | `fix/<描述>` | `fix/payment-error` |
| 紧急修复 | `hotfix/<描述>` | `hotfix/critical-crash` |
| 发布分支 | `release/<版本>` | `release/2.1.0` |
| 主干 | `main` 或 `master` | — |
| 开发集成 | `dev` 或 `develop` | — |
