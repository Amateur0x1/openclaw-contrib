# OpenClaw Contrib

用于向 OpenClaw 贡献代码、创建 Issue 和 PR 的技能工具集。

## 功能

- 向 OpenClaw 提交代码修复 bug
- 创建 Issue 报告问题
- 创建 Pull Request
- 贡献新功能

## 使用方法

查看 `SKILL.md` 了解详细使用方法。

## 结构

```
.
├── SKILL.md    # 技能定义文件
├── README.md   # 说明文档
└── .git/       # Git 仓库
```

## 快速开始

### 创建 Issue

```bash
gh issue create --title "[Bug]: 问题标题" --body "..." --repo openclaw/openclaw
```

### 创建修复分支

```bash
cd ~/self/openclaw
git checkout -b fix/issue-XXXXX-description
```

### 提交 PR

```bash
git push -u your-fork branch-name
gh pr create --title "fix: 修复标题" --body "..." --repo openclaw/openclaw
```
