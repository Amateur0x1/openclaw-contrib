# OpenClaw Contrib

用于向 OpenClaw 贡献代码、创建 Issue 和 PR 的技能工具集。

## 功能

- 向 OpenClaw 提交代码修复 bug
- 创建 Issue 报告问题
- 创建 Pull Request
- 贡献新功能
- 寻找和评估 Issue
- 分析 Issue 价值和难度
- 本地测试修改

## 快速开始

### 1. 创建 Issue

```bash
gh issue create --title "[Bug]: Issue 标题" --body "..." --repo openclaw/openclaw
```

### 2. 创建修复分支

```bash
cd ~/self/openclaw
git checkout main
git pull origin main
git checkout -b fix/issue-XXXXX-描述
```

### 3. 本地测试

```bash
# 构建项目
cd ~/self/openclaw
pnpm build

# 链接本地构建
openclaw link

# 重启 Gateway
openclaw gateway restart
```

### 4. 提交修改

```bash
git add .
git commit -m "fix: 修复描述"
```

### 5. 创建 PR

```bash
git push -u your-fork branch-name
gh pr create --title "fix: 修复标题" --body "..." --repo openclaw/openclaw
```

## 本地测试

使用 `openclaw link` 进行本地测试：

```bash
# 1. 构建本地代码
cd ~/self/openclaw
pnpm build

# 2. 链接本地构建
openclaw link

# 3. 重启 Gateway
openclaw gateway restart

# 4. 测试你的修改

# 5. 完成后取消链接（可选）
openclaw link --unlink
```

## 贡献规范

### 语言
- **Issue 和 PR 必须使用英文描述**

### PR 与 Issue 关联
使用 `Closes #XXXXX` 关联 Issue：
```
Closes #41685
Closes #41686
```

### 提交信息格式

```
<type>: <subject>
```

| 类型 | 说明 |
|------|------|
| `fix:` | Bug 修复 |
| `feat:` | 新功能 |
| `docs:` | 文档更新 |
| `chore:` | 杂项修改 |

## 寻找合适的 Issue

```bash
# Good first issues（适合初学者）
gh issue list --repo openclaw/openclaw --label "good first issue" --state open

# Help wanted
gh issue list --repo openclaw/openclaw --label "help wanted" --state open

# 未分配的 Issue
gh issue list --repo openclaw/openclaw --state open --assignee "none"

# 查看 Issue 详情
gh issue view 41685 --repo openclaw/openclaw
```

### Issue 价值与难度

| 价值 | 说明 | 难度 | 说明 |
|------|------|------|------|
| High | 核心功能 | High | 需要深入了解代码库 |
| Medium | 部分用户受影响 | Medium | 中等修改 |
| Low | 小问题 | Low | 简单、隔离的修复 |
| - | - | Beginner | 适合首次贡献 |

## 结构

```
.
├── SKILL.md      # 技能定义（英文）
├── README.md     # 英文版本
├── README-zh.md  # 中文版本
└── .git/         # Git 仓库
```

## 相关链接

- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [OpenClaw 文档](https://docs.openclaw.ai)
- [贡献指南](https://github.com/openclaw/openclaw/blob/main/CONTRIBUTING.md)
