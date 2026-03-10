# OpenClaw Contrib

A skill for contributing code, creating Issues and PRs to OpenClaw.

## Features

- Submit bug fixes to OpenClaw
- Create Issues to report problems
- Create Pull Requests
- Contribute new features
- Test modifications locally

## Quick Start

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

### 3. Local Testing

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

## Local Testing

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

## Contribution Guidelines

### Language
- **Issue and PR must use English**

### PR Issue Association
Use `Closes #XXXXX` to reference issues:
```
Closes #41685
Closes #41686
```

### Commit Message Format

```
<type>: <subject>
```

| Type | Description |
|------|-------------|
| `fix:` | Bug fix |
| `feat:` | New feature |
| `docs:` | Documentation |
| `chore:` | Miscellaneous |

## Structure

```
.
├── SKILL.md      # Skill definition (English only)
├── README.md     # English version
├── README-zh.md  # Chinese version
└── .git/         # Git repository
```

## Related Links

- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [OpenClaw Docs](https://docs.openclaw.ai)
- [Contributing Guide](https://github.com/openclaw/openclaw/blob/main/CONTRIBUTING.md)
