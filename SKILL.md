# OpenClaw Contrib Skill

用于向 OpenClaw 提交代码、创建 Issue 和 PR 的技能。

## 触发条件

当需要以下操作时使用此 skill：
- 向 OpenClaw 提交代码修复 bug
- 创建 Issue 报告问题
- 创建 Pull Request
- 贡献新功能

## 工作流程

### 1. 创建 Issue

```bash
# 在 openclaw/openclaw 仓库创建 Issue
gh issue create --title "[Bug]: 问题标题" \
  --body "## Summary

## Steps to reproduce

## Expected behavior

## Actual behavior

## Root cause

## Fix

## Impact and severity" \
  --repo openclaw/openclaw
```

### 2. 创建修复分支

```bash
cd ~/self/openclaw
git checkout -b fix/issue-XXXXX-description
```

### 3. 修改代码并提交

```bash
# 修改代码后
git add .
git commit -m "fix: 修复描述

## Summary
修复了什么问题

## Changes
- 具体修改内容"
```

### 4. 创建 PR

```bash
# 推送到 fork
git push -u your-fork branch-name

# 创建 PR
gh pr create --title "fix: 修复标题" \
  --body "## Summary

## Root cause

## Fix

## Changes

Closes #XXXXX" \
  --base main \
  --head your-fork:branch-name \
  --repo openclaw/openclaw
```

## 常用命令

```bash
# 列出所有分支
git branch -a

# 查看远程仓库
git remote -v

# 切换分支
git checkout branch-name

# 删除本地分支
git branch -d branch-name

# 查看 git log
git log --oneline -10
```

## Issue 模板

### Bug Report

```markdown
## Summary
简述问题

## How I discovered this
我是如何发现这个问题的（用第一人称）

## Steps to reproduce
1. 步骤 1
2. 步骤 2

## Expected behavior
期望行为

## Actual behavior
实际行为

## Root cause
根本原因（如果知道的话）

## Fix
修复方案（如果有的话）

## Testing
测试情况

## Impact and severity
影响和严重程度
```

### Feature Request

```markdown
## Summary
简述功能需求

## Use case
使用场景

## Proposed solution
建议的解决方案

## Alternatives considered
考虑过的替代方案

## Impact
可能的影响
```

## 注意事项

1. Issue 和 PR 使用英文描述
2. PR 需要关联对应的 Issue
3. 提交信息遵循 OpenClaw 的提交规范
4. 确保本地代码与上游同步
5. 测试通过后再提交 PR
