# OpenClaw Contrib

用于向 OpenClaw 贡献代码、创建 Issue 和 PR 的技能工具集。

## 功能

- 向 OpenClaw 提交代码修复 bug
- 创建 Issue 报告问题
- 创建 Pull Request
- 贡献新功能
- 本地测试修改

## 快速开始

### 1. 创建 Issue

```bash
gh issue create --title "[Bug]: 问题标题" --body "..." --repo openclaw/openclaw
```

### 2. 创建修复分支

```bash
cd ~/self/openclaw
git checkout main
git pull origin main
git checkout -b fix/issue-XXXXX-description
```

### 3. 本地测试

```bash
# 构建项目
cd ~/self/openclaw
pnpm build

# 链接本地构建
openclaw link

# 重启 Gateway 测试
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

# 2. 链接本地构建到全局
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

<body>
```

类型：
- `fix:` - Bug 修复
- `feat:` - 新功能
- `docs:` - 文档更新
- `chore:` - 杂项修改
- `refactor:` - 代码重构
- `test:` - 测试相关

## 结构

```
.
├── SKILL.md    # 技能定义文件（详细使用说明）
├── README.md   # 说明文档
└── .git/       # Git 仓库
```

## 相关链接

- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [OpenClaw Docs](https://docs.openclaw.ai)
- [Contributing Guide](https://github.com/openclaw/openclaw/blob/main/CONTRIBUTING.md)
