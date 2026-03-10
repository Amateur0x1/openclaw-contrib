# OpenClaw Contrib | OpenClaw 代码贡献工具

A skill for contributing code, creating Issues and PRs to OpenClaw.

用于向 OpenClaw 贡献代码、创建 Issue 和 PR 的技能工具集。

---

## Features | 功能

- Submit bug fixes to OpenClaw | 向 OpenClaw 提交代码修复 bug
- Create Issues to report problems | 创建 Issue 报告问题
- Create Pull Requests | 创建 Pull Request
- Contribute new features | 贡献新功能
- Test modifications locally | 本地测试修改

---

## Quick Start | 快速开始

### 1. Create Issue

```bash
gh issue create --title "[Bug]: Issue title" --body "..." --repo openclaw/openclaw
```

### 2. Create Fix Branch

```bash
cd ~/self/openclaw
git checkout main
git pull origin main
git checkout -b fix/issue-XXXXX-description
```

### 3. Local Testing | 本地测试

```bash
# Build project
cd ~/self/openclaw
pnpm build

# Link local build
openclaw link

# Restart Gateway
openclaw gateway restart
```

### 4. Commit Changes

```bash
git add .
git commit -m "fix: Fix description"
```

### 5. Create PR

```bash
git push -u your-fork branch-name
gh pr create --title "fix: Fix title" --body "..." --repo openclaw/openclaw
```

---

## Local Testing | 本地测试

Use `openclaw link` for local testing:

```bash
# 1. Build local code
cd ~/self/openclaw
pnpm build

# 2. Link local build
openclaw link

# 3. Restart Gateway
openclaw gateway restart

# 4. Test your changes

# 5. Unlink after testing (optional)
openclaw link --unlink
```

---

## Contribution Guidelines | 贡献规范

### Language | 语言
- **Issue and PR must use English** | **Issue 和 PR 必须使用英文**

### PR Issue Association | PR 与 Issue 关联
Use `Closes #XXXXX` to reference issues:

```
Closes #41685
Closes #41686
```

### Commit Message Format | 提交信息格式

```
<type>: <subject>
```

| Type | Description |
|------|-------------|
| `fix:` | Bug fix |
| `feat:` | New feature |
| `docs:` | Documentation |
| `chore:` | Miscellaneous |

---

## Structure | 结构

```
.
├── SKILL.md    # Skill definition (English only)
├── README.md   # This file (Chinese & English)
└── .git/       # Git repository
```

---

## Related Links | 相关链接

- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [OpenClaw Docs](https://docs.openclaw.ai)
- [Contributing Guide](https://github.com/openclaw/openclaw/blob/main/CONTRIBUTING.md)
