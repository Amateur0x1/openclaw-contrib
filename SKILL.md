# OpenClaw Contrib Skill

Skill for contributing code, creating Issues and PRs to OpenClaw.

## Trigger

Use this skill when you need to:
- Submit bug fixes to OpenClaw
- Create Issues to report problems
- Create Pull Requests
- Contribute new features
- Find and evaluate issues to work on
- Analyze issue complexity and value

---

## Workflow

### 1. Find and Evaluate Issues

```bash
# Search for issues
gh issue list --repo openclaw/openclaw --search "bug" --limit 20

# List issues by label
gh issue list --repo openclaw/openclaw --label "bug" --limit 10
gh issue list --repo openclaw/openclaw --label "good first issue" --limit 10
gh issue list --repo openclaw/openclaw --label "help wanted" --limit 10
```

#### Issue Value and Difficulty Analysis

When evaluating an issue, consider:

**Value (Impact):**
| Level | Description |
|-------|-------------|
| High | Affects many users, core functionality broken |
| Medium | Some users affected, workaround exists |
| Low | Minor issue, cosmetic or edge case |

**Difficulty (Complexity):**
| Level | Description |
|-------|-------------|
| High | Requires deep codebase understanding, multi-component changes |
| Medium | Moderate changes, some component knowledge needed |
| Low | Simple fix, well-isolated, good for beginners |
| Beginner | Perfect for first contribution |

**Labels to look for:**
| Label | Value | Difficulty |
|-------|-------|------------|
| `bug` | Medium-High | Medium |
| `good first issue` | Any | Beginner |
| `help wanted` | Any | Any |
| `feature` | High | Medium-High |
| `documentation` | Low-Medium | Low |
| `refactor` | Medium | Medium-High |

#### Evaluate Issue Commands

```bash
# View issue details
gh issue view 41685 --repo openclaw/openclaw

# View issue comments (for context)
gh issue view 41685 --repo openclaw/openclaw --comments

# Check related PRs
gh issue view 41685 --repo openclaw/openclaw --json timeline

# Search issues with specific keywords
gh issue list --repo openclaw/openclaw --search "title:fix" --limit 10

# Issues with no assignee (available)
gh issue list --repo openclaw/openclaw --state open --assignee "none" --limit 20
```

### 2. Create Issue

```bash
gh issue create --title "[Bug]: Issue title" \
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

### 3. Create Fix Branch

```bash
cd ~/self/openclaw

# Create from main
git checkout main
git pull origin main
git checkout -b fix/issue-XXXXX-description

# Or from upstream
git fetch upstream
git checkout -b fix/issue-XXXXX-description upstream/main
```

### 4. Make Changes and Commit

```bash
git add .
git commit -m "fix: Fix description

## Summary
What was fixed

## Changes
- Specific changes"
```

### 5. Local Testing

Before submitting PR, test locally with `openclaw link`:

```bash
# Build project
cd ~/self/openclaw
pnpm build

# Link local build globally
openclaw link

# Restart Gateway to use local code
openclaw gateway restart

# Test your changes

# Unlink after testing (optional)
openclaw link --unlink
```

### 6. Create PR

```bash
# Push to fork
git push -u your-fork branch-name

# Create PR
gh pr create --title "fix: Fix title" \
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

## Finding Good Issues to Work On

### Recommended Search

```bash
# Good first issues (beginner friendly)
gh issue list --repo openclaw/openclaw --label "good first issue" --state open

# Help wanted (needs contribution)
gh issue list --repo openclaw/openclaw --label "help wanted" --state open

# Bug issues
gh issue list --repo openclaw/openclaw --label "bug" --state open

# Recent issues
gh issue list --repo openclaw/openclaw --state open --limit 20 --sort created --direction desc

# Unassigned issues
gh issue list --repo openclaw/openclaw --state open --assignee "none"
```

### Issue Evaluation Checklist

When choosing an issue, evaluate:

- [ ] **Do I understand the problem?** Read the issue twice
- [ ] **Can I reproduce it?** Try to understand the steps
- [ ] **Is it still relevant?** Check for duplicates or already fixed
- [ ] **Do I have the environment?** Required tools, access, etc.
- [ ] **Is the scope manageable?** Avoid "big refactor" issues for first contribution
- [ ] **Are there any PRs already?** Check if someone is already working on it

---

## PR Issue Association

Use keywords to close issues:

- `Closes #XXXXX` - Close specified issue
- `Fixes #XXXXX` - Fix specified issue
- `Resolves #XXXXX` - Resolve specified issue

---

## Commit Message Convention

### Format

```
<type>: <subject>

<body>
```

### Type

| Type | Description |
|------|-------------|
| `fix:` | Bug fix |
| `feat:` | New feature |
| `docs:` | Documentation |
| `chore:` | Miscellaneous |
| `refactor:` | Code refactoring |
| `test:` | Testing |

---

## Common Commands

```bash
# List all branches
git branch -a

# View remote repositories
git remote -v

# Switch branches
git checkout branch-name

# Delete local branch
git branch -d branch-name

# View git log
git log --oneline -10

# Sync upstream
git fetch upstream
git rebase upstream/main
```

---

## Issue Templates

### Bug Report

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

### Feature Request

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

## Notes

1. **Issue and PR must use English** - This is the official language of OpenClaw
2. **PR must reference corresponding Issue** - Use `Closes #XXXXX`
3. **Follow OpenClaw commit message convention** - Use type: subject format
4. **Ensure local code syncs with upstream** - Rebase main before submitting
5. **Test before submitting PR** - Use openclaw link for local testing
6. **Keep PR concise** - Single responsibility, one fix per PR
7. **Start small** - Choose beginner/low difficulty issues for first contributions
