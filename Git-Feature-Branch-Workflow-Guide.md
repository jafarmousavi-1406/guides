# Git Feature Branch Workflow Guide

A comprehensive guide for best practices and flow of generating new branches for feature development and merging into the main branch.

---

## Table of Contents

1. [Branch Naming Convention](#branch-naming-convention)
2. [Complete Workflow](#complete-workflow)
3. [Do You Need to Push to Remote?](#do-you-need-to-push-to-remote)
4. [Complete Example Workflow](#complete-example-workflow)
5. [Key Best Practices](#key-best-practices)
6. [Merge Strategies](#merge-strategies)
7. [Troubleshooting](#troubleshooting)

---

## Branch Naming Convention

Use clear, descriptive names that reflect the feature or fix:

- `feature/user-authentication`
- `feature/payment-integration`
- `bugfix/login-redirect-issue`
- `hotfix/critical-security-patch`
- `chore/update-dependencies`
- `docs/api-documentation`

**Format:** `{type}/{description}` (lowercase, use hyphens, not underscores)

**Type Categories:**
- `feature/` - New features
- `bugfix/` - Bug fixes
- `hotfix/` - Critical production fixes
- `chore/` - Maintenance tasks
- `docs/` - Documentation updates
- `refactor/` - Code refactoring

---

## Complete Workflow

### Step 1: Prepare Your Local Repository

Update your local main branch with the latest remote changes:

```bash
# Fetch all updates from remote
git fetch origin

# Switch to main branch
git checkout main

# Pull latest changes
git pull origin main
```

### Step 2: Create a Feature Branch

Create and switch to a new branch from main:

```bash
# Create and switch to a new branch from main
git checkout -b feature/user-authentication

# OR: Create from a specific branch (if not main)
git checkout -b feature/user-authentication origin/develop
```

**Verify you're on the correct branch:**
```bash
git branch
# Output: * feature/user-authentication
```

### Step 3: Develop Your Feature

Make your code changes and commit regularly:

```bash
# Edit files, add new files, etc.
# Example: vim src/auth.ts

# Stage your changes
git add .

# OR: Stage specific files
git add src/auth.ts src/utils/jwt.ts

# Commit with a clear, descriptive message
git commit -m "feat: implement user authentication logic"

# Continue making commits as needed
git add src/auth/login.ts
git commit -m "feat: add login handler"

git add src/auth/validation.ts
git commit -m "feat: add email validation"
```

**Good Commit Message Examples:**
- `feat: add JWT token validation`
- `fix: resolve null pointer in auth middleware`
- `docs: update authentication API documentation`
- `test: add unit tests for password hashing`

### Step 4: Push to Remote Repository

Push your branch to the remote repository:

```bash
# Push your branch to remote (first time - sets upstream)
git push -u origin feature/user-authentication

# Subsequent pushes (upstream already set)
git push origin feature/user-authentication

# OR: Simply push (if upstream is set)
git push
```

**Why Push to Remote?**
- ✅ Backup your work
- ✅ Enable team collaboration
- ✅ Allow code reviews via Pull Requests
- ✅ Trigger CI/CD pipelines
- ✅ Share work across devices
- ✅ Prevent data loss

### Step 5: Create a Pull Request (PR)

On GitHub (or your Git platform):

1. Go to your repository on GitHub
2. Click the **"Pull Requests"** tab
3. Click **"New Pull Request"** button
4. Set:
   - **Base branch:** `main`
   - **Compare branch:** `feature/user-authentication`
5. Add a descriptive title: `Add user authentication feature`
6. Add description with details about changes
7. Request reviewers from your team
8. Click **"Create pull request"**

### Step 6: Code Review & Refinement

If reviewers request changes:

```bash
# Make the requested changes
# Edit files based on feedback

# Stage and commit changes
git add .
git commit -m "refactor: address review comments - improve error handling"

# Push the changes (same branch)
git push origin feature/user-authentication
```

The PR will automatically update with your new commits.

### Step 7: Merge into Main

**Choose one of these merge strategies:**

#### Option A: Squash Merge (Recommended for Clean History)

```bash
git checkout main
git pull origin main
git merge --squash feature/user-authentication
git commit -m "feat: add user authentication feature"
git push origin main
```

**Use when:** You have many small commits that should be combined.

#### Option B: Create Merge Commit (Preserves Branch History)

```bash
git checkout main
git pull origin main
git merge --no-ff feature/user-authentication
git push origin main
```

**Use when:** You want to preserve the branch history and commits.

#### Option C: Rebase & Fast-Forward (Linear History)

```bash
git checkout feature/user-authentication
git rebase main
git checkout main
git merge feature/user-authentication
git push origin main
```

**Use when:** You want a clean, linear history without merge commits.

#### Option D: Via GitHub PR (Recommended for Teams)

1. Go to your PR on GitHub
2. Review the changes one last time
3. Click **"Merge pull request"** button
4. Choose merge strategy from dropdown:
   - **Create a merge commit**
   - **Squash and merge**
   - **Rebase and merge**
5. Click **"Confirm merge"**

### Step 8: Clean Up

Delete the branch locally and on remote:

```bash
# Delete local branch
git branch -d feature/user-authentication

# OR: Force delete if not merged
git branch -D feature/user-authentication

# Delete remote branch
git push origin --delete feature/user-authentication

# Verify deletion
git branch -a  # Local and remote branches list
```

---

## Do You Need to Push to Remote?

| Scenario | Push to Remote? | Reason |
|----------|:---:|---|
| **Solo personal project** | Optional | Not necessary if working alone |
| **Team collaboration** | ✅ **Yes** | Others need to see/review your work |
| **Backup & data protection** | ✅ **Yes** | Protects against local data loss |
| **Creating a Pull Request** | ✅ **Yes** | Required to open a PR |
| **CI/CD pipeline** | ✅ **Yes** | Automated tests need access to code |
| **Using GitHub/GitLab** | ✅ **Yes** | Standard practice for team repositories |
| **Multiple devices** | ✅ **Yes** | Access code from different machines |

**Recommendation:** Always push to remote as a best practice, even for personal projects.

---

## Complete Example Workflow

Here's a complete end-to-end example:

```bash
# 1. Update main branch
git fetch origin
git checkout main
git pull origin main

# 2. Create feature branch
git checkout -b feature/dark-mode

# 3. Make changes and commit
echo "/* Dark mode styles */" > src/styles/theme.css
git add src/styles/theme.css
git commit -m "feat: add dark mode CSS styles"

# 4. Make more commits
echo "const darkMode = true;" > src/config/theme-config.ts
git add src/config/theme-config.ts
git commit -m "feat: add dark mode configuration"

# 5. Push to remote
git push -u origin feature/dark-mode

# 6. Create PR on GitHub (using web UI)
# - Go to GitHub repository
# - Click "New Pull Request"
# - Set base: main, compare: feature/dark-mode
# - Add title and description
# - Create PR

# 7. Get approval and make refinements if needed
git add src/styles/theme.css
git commit -m "refactor: improve dark mode contrast based on feedback"
git push origin feature/dark-mode

# 8. Merge via GitHub UI
# - Click "Merge pull request"
# - Choose "Squash and merge"
# - Confirm merge

# 9. Clean up local and remote branches
git checkout main
git pull origin main
git branch -d feature/dark-mode
git push origin --delete feature/dark-mode
```

---

## Key Best Practices

### ✅ Do:

- **Keep branches focused** - One feature per branch
- **Push regularly** - Prevent data loss and backup your work
- **Write clear commit messages** - Help others understand your changes
- **Use lowercase branch names** - With hyphens, not underscores
- **Delete branches after merging** - Keep repository clean
- **Pull main before creating branch** - Start with fresh, updated code
- **Use PRs for code review** - Enable team collaboration and quality checks
- **Commit frequently** - Easier to track changes and revert if needed
- **Test before pushing** - Ensure code works before sharing
- **Review your own PR first** - Check for obvious issues before requesting review

### ❌ Don't:

- **Commit directly to main** - Use branches for safety
- **Create overly long-lived branches** - Merge frequently
- **Mix multiple features in one branch** - Keep branches focused
- **Merge without testing/review** - Always validate changes
- **Force push to shared branches** - Can lose others' work
- **Leave branches undeleted** - Clutters the repository
- **Commit sensitive data** - Never push passwords, API keys, tokens
- **Skip writing commit messages** - Helps future developers
- **Create branches from old commits** - Always use latest main
- **Ignore merge conflicts** - Resolve them carefully

---

## Merge Strategies

### 1. Squash and Merge

```bash
git merge --squash feature/branch-name
git commit -m "feature description"
```

**Pros:**
- Clean, linear history
- One commit per feature
- Easy to understand

**Cons:**
- Loses individual commit history
- Harder to bisect if issues arise

**Best for:** Features with many small commits

---

### 2. Create Merge Commit (--no-ff)

```bash
git merge --no-ff feature/branch-name
git push
```

**Pros:**
- Preserves branch history
- Clear merge points
- Easier to revert entire feature

**Cons:**
- Cluttered history
- Extra merge commits

**Best for:** Important features you might need to revert

---

### 3. Rebase and Merge

```bash
git rebase main
git merge feature/branch-name
```

**Pros:**
- Linear history
- No merge commits
- Clean commit chain

**Cons:**
- Rewrites history
- Can be confusing for beginners
- Don't use on shared branches

**Best for:** Personal branches before merging

---

### 4. Fast-Forward Merge

```bash
git merge feature/branch-name
```

**Pros:**
- Simplest merge
- No extra commits

**Cons:**
- No record of branch
- Can lose feature context

**Best for:** Simple, quick features

---

## Troubleshooting

### Issue: Branch is behind main

```bash
# Update your branch with latest main changes
git fetch origin
git rebase origin/main

# OR: Use merge
git merge origin/main
```

### Issue: Merge conflicts

```bash
# When you see conflicts during merge/rebase
# 1. Open the conflicted files
# 2. Look for conflict markers: <<<<<<<, =======, >>>>>>>
# 3. Resolve by keeping desired code
# 4. Remove conflict markers

# After resolving:
git add .
git commit -m "resolve merge conflicts"
git push origin feature/branch-name
```

### Issue: Accidentally committed to main

```bash
# Undo last commit on main
git reset --soft HEAD~1

# Create a new branch with the changes
git checkout -b feature/intended-branch
git commit -m "intended commit message"

# Push new branch
git push -u origin feature/intended-branch
```

### Issue: Need to update branch with latest main

```bash
git checkout feature/branch-name
git fetch origin
git rebase origin/main
git push origin feature/branch-name --force-with-lease
```

### Issue: Accidentally deleted local branch

```bash
# Recover deleted branch (shows recent commits)
git reflog

# Find the commit hash and recreate
git checkout -b feature/branch-name <commit-hash>
```

### Issue: Push rejected - branch diverged

```bash
# Pull latest changes first
git pull origin feature/branch-name

# Then push again
git push origin feature/branch-name
```

---

## Quick Reference Commands

```bash
# Create and switch to branch
git checkout -b feature/name

# List all branches
git branch -a

# Switch to existing branch
git checkout feature/name

# Rename current branch
git branch -m new-name

# Delete local branch
git branch -d feature/name

# Delete remote branch
git push origin --delete feature/name

# Push new branch
git push -u origin feature/name

# Fetch all changes
git fetch origin

# Pull latest main
git pull origin main

# Check branch status
git status

# View commit history
git log --oneline

# Rebase on main
git rebase origin/main

# Abort rebase
git rebase --abort

# Continue rebase after resolving conflicts
git rebase --continue
```

---

## Summary

1. ✅ **Create branch** from updated main
2. ✅ **Develop feature** with regular commits
3. ✅ **Push to remote** regularly
4. ✅ **Create Pull Request** for review
5. ✅ **Address feedback** with new commits
6. ✅ **Merge** using chosen strategy
7. ✅ **Delete** branch after merge

This workflow ensures:
- Clean commit history
- Team collaboration
- Code quality through review
- Safe feature integration
- Easy rollback if needed

---

## Additional Resources

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Flow Guide](https://guides.github.com/introduction/flow/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Pro Git Book](https://git-scm.com/book/en/v2)

---

**Last Updated:** 2026-07-22  
**Version:** 1.0
