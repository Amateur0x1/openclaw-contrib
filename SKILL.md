# OpenClaw Contrib Skill

用于向 OpenClaw 提交代码、创建 Issue 和 PR 的技能。

## 触发条件 / Trigger

当需要以下操作时使用此 skill：
- 向 OpenClaw 提交代码修复 bug
- 创建 Issue 报告问题
- 创建 Pull Request
- 贡献新功能

---

## 工作流程 / Workflow

### 1. 创建 Issue（英文描述 / English Description）

```bash
gh issue create --title "[Bug]: 问题标题 / Issue title" \
  --body "## Summary

## How I discovered this

## Steps to reproduce

## Expected behavior

## Actual behavior

## Root cause

## Fix

## Testing

## Impact and severity" \
  --repo openclaw/openclaw
```

### 2. 创建修复分支 / Create Fix Branch

```bash
cd ~/self/openclaw

# 从 main 分支创建新分支
git checkout main
git pull origin main
git checkout -b fix/issue-XXXXX-description

# 或者从 upstream 创建
git fetch upstream
git checkout -b fix/issue-XXXXX-description upstream/main
```

### 3. 修改代码并提交（英文描述 / English Description）

```bash
# 修改代码后
git add .
git commit -m "fix: 修复描述 / Fix description

## Summary
修复了什么问题 / What was fixed

## Changes
- 具体修改内容 / Specific changes"
```

### 4. 本地测试 / Local Testing

在提交 PR 前，建议使用 `openclaw link` 进行本地测试：

```bash
# 构建项目 / Build project
cd ~/self/openclaw
pnpm build

# 链接本地构建到全局 / Link local build globally
openclaw link

# 这样 Gateway 会使用你本地的代码进行测试
# Gateway will use your local code for testing
openclaw gateway restart

# 测试完成后可以取消链接 / Unlink after testing
openclaw link --unlink
```

### 5. 创建 PR

```bash
# 推送到 fork / Push to fork
git push -u your-fork branch-name

# 创建 PR（英文描述 / English Description）
gh pr create --title "fix: 修复标题" \
  --body "## Summary

## Root cause

## Fix

## Changes

## Testing

Closes #XXXXX" \
  --base main \
  --head your-fork:branch-name \
  --repo openclaw/openclaw
```

---

## PR 与 Issue 关联 / PR Issue Association

使用以下关键词关闭 Issue：
Use keywords to close issues:

- `Closes #XXXXX` - 关闭指定 Issue / Close specified issue
- `Fixes #XXXXX` - 修复指定 Issue / Fix specified issue
- `Resolves #XXXXX` - 解决指定 Issue / Resolve specified issue

示例 / Example：
```
Closes #41685
Closes #41686
```

---

## 提交信息规范 / Commit Message Convention

### 格式 / Format

```
<type>: <subject>

<body>
```

### 类型 / Type

| Type | 说明 / Description |
|------|-------------------|
| `fix:` | Bug 修复 / Bug fix |
| `feat:` | 新功能 / New feature |
| `docs:` | 文档更新 / Documentation |
| `chore:` | 杂项修改 / Miscellaneous |
| `refactor:` | 代码重构 / Code refactoring |
| `test:` | 测试相关 / Testing |

### 示例 / Example

```bash
git commit -m "fix: only show registered agents in sessions.list

Previously, sessions.list would scan all agent directories from disk,
including unregistered agents. This caused the Control UI to display
sessions from agent directories that were not properly registered.

Now sessions.list only returns sessions for agents explicitly configured
in openclaw.json."
```

---

## 本地开发测试 / Local Development Testing

### 使用 openclaw link 进行测试 / Testing with openclaw link

```bash
# 1. 在本地 OpenClaw 代码中构建
# Build local OpenClaw code
cd ~/self/openclaw
pnpm build

# 2. 链接本地构建
# Link local build
openclaw link

# 3. 重启 Gateway 使用新代码
# Restart Gateway to use new code
openclaw gateway restart

# 4. 测试你的修改
# Test your changes
# - 测试 CLI 命令 / Test CLI commands
# - 测试 Gateway API / Test Gateway API
# - 测试 Control UI / Test Control UI

# 5. 测试完成后取消链接（可选）
# Unlink after testing (optional)
openclaw link --unlink
```

### 测试注意事项 / Testing Notes

- 确保 Gateway 使用的是你本地链接的代码 / Ensure Gateway uses your locally linked code
- 可以通过 `openclaw gateway status` 确认 / Check with `openclaw gateway status`
- 如果遇到问题，检查 `openclaw logs` 查看日志 / Check `openclaw logs` for issues

---

## 常用命令 / Common Commands

```bash
# 列出所有分支 / List all branches
git branch -a

# 查看远程仓库 / View remote repositories
git remote -v

# 切换分支 / Switch branches
git checkout branch-name

# 删除本地分支 / Delete local branch
git branch -d branch-name

# 查看 git log / View git log
git log --oneline -10

# 同步 upstream / Sync upstream
git fetch upstream
git rebase upstream/main
```

---

## Issue 模板 / Issue Templates

### Bug Report（英文 / English）

```markdown
## Summary
Brief description of the problem

## How I discovered this
I was doing X when I noticed Y...

## Steps to reproduce
1. Step 1
2. Step 2

## Expected behavior
What should happen

## Actual behavior
What actually happened

## Root cause
If known

## Fix
If you have a fix

## Testing
How you tested it

## Impact and severity
Low/Medium/High
```

### Feature Request（英文 / English）

```markdown
## Summary
Brief description of the feature

## Use case
When I need to X, I currently have to Y...

## Proposed solution
Description of the proposed solution

## Alternatives considered
Other approaches you considered

## Impact
Potential impact on existing functionality
```

---

## 注意事项 / Notes

1. **Issue 和 PR 使用英文描述** / **Issue and PR must use English** - 这是 OpenClaw 项目的官方语言
2. **PR 需要关联对应的 Issue** / **PR must reference corresponding Issue** - 使用 `Closes #XXXXX`
3. **提交信息遵循 OpenClaw 的提交规范** / **Follow OpenClaw commit message convention** - 使用 type: subject 格式
4. **确保本地代码与上游同步** / **Ensure local code syncs with upstream** - 提交前 rebase main
5. **测试通过后再提交 PR** / **Test before submitting PR** - 使用 openclaw link 本地测试
6. **保持 PR 简洁** / **Keep PR concise** - 单一职责，每次只做一个修复
