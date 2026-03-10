# OpenClaw Contrib

用于向 OpenClaw 贡献代码、创建 Issue 和 PR 的技能工具集。

A skill for contributing code, creating Issues and PRs to OpenClaw.

## 功能 / Features

- 向 OpenClaw 提交代码修复 bug / Submit bug fixes to OpenClaw
- 创建 Issue 报告问题 / Create Issue to report problems
- 创建 Pull Request / Create Pull Requests
- 贡献新功能 / Contribute new features
- 本地测试修改 / Test modifications locally

## 快速开始 / Quick Start

### 1. 创建 Issue

```bash
gh issue create --title "[Bug]: 问题标题" --body "..." --repo openclaw/openclaw
```

### 2. 创建修复分支 / Create Fix Branch

```bash
cd ~/self/openclaw
git checkout main
git pull origin main
git checkout -b fix/issue-XXXXX-description
```

### 3. 本地测试 / Local Testing

```bash
# 构建项目 / Build project
cd ~/self/openclaw
pnpm build

# 链接本地构建 / Link local build
openclaw link

# 重启 Gateway 测试 / Restart Gateway for testing
openclaw gateway restart
```

### 4. 提交修改 / Commit Changes

```bash
git add .
git commit -m "fix: 修复描述"
```

### 5. 创建 PR / Create PR

```bash
git push -u your-fork branch-name
gh pr create --title "fix: 修复标题" --body "..." --repo openclaw/openclaw
```

## 本地测试 / Local Testing

使用 `openclaw link` 进行本地测试：

```bash
# 1. 构建本地代码 / Build local code
cd ~/self/openclaw
pnpm build

# 2. 链接本地构建到全局 / Link local build globally
openclaw link

# 3. 重启 Gateway / Restart Gateway
openclaw gateway restart

# 4. 测试你的修改 / Test your changes

# 5. 完成后取消链接（可选）/ Unlink after testing (optional)
openclaw link --unlink
```

## 贡献规范 / Contribution Guidelines

### 语言 / Language
- **Issue 和 PR 必须使用英文描述** / **Issue and PR must use English**

### PR 与 Issue 关联 / PR Issue Association
使用 `Closes #XXXXX` 关联 Issue：

```
Closes #41685
Closes #41686
```

### 提交信息格式 / Commit Message Format

```
<type>: <subject>

<body>
```

类型 / Types：

| Type | 说明 / Description |
|------|-------------------|
| `fix:` | Bug 修复 / Bug fix |
| `feat:` | 新功能 / New feature |
| `docs:` | 文档更新 / Documentation |
| `chore:` | 杂项修改 / Miscellaneous |
| `refactor:` | 代码重构 / Code refactoring |
| `test:` | 测试相关 / Testing |

## 结构 / Structure

```
.
├── SKILL.md    # 技能定义文件（详细使用说明）
├── README.md   # 说明文档
└── .git/       # Git 仓库
```

## 相关链接 / Related Links

- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [OpenClaw Docs](https://docs.openclaw.ai)
- [Contributing Guide](https://github.com/openclaw/openclaw/blob/main/CONTRIBUTING.md)
