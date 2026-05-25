# Module 3: Git Essentials

## 🎯 Learning Objectives

By the end of this module, you will be able to:

- Understand the core Git workflow: stage → commit → push → pull
- Create and clone repositories effectively
- Use essential Git commands for daily development
- Check repository status and view change history
- Safely undo changes using various Git commands

## 📋 The 10 Commands You'll Use Most

These ten commands cover 90% of daily work. Learn these first; everything else builds on them.

| Command                      | What it does                                  | When to use it                                 |
| ---------------------------- | --------------------------------------------- | ---------------------------------------------- |
| `git status`                 | Shows what has changed                        | Run this**all the time** before doing anything |
| `git add path/to/file`       | Marks a specific file to be saved             | When you want to save a change                 |
| `git commit -m "message"`    | Saves the marked files with a note            | After `git add`                                |
| `git push`                   | Uploads your saved work to GitHub             | After `git commit`                             |
| `git pull`                   | Downloads the latest work from GitHub         | At the start of each day                       |
| `git clone <url>`            | Copies a project from GitHub to your computer | First time you set up a project                |
| `git branch`                 | Lists branches                                | When you want to see where you are             |
| `git checkout branch-name`   | Moves you to another branch                   | When changing what you're working on           |
| `git checkout -b new-branch` | Creates a new branch and moves to it          | When starting new work                         |
| `git log --oneline`          | Shows the history of saves                    | To see what has been done                      |

If you can do these ten things, you can work on a real team.

## 🔄 The Core Git Workflow

### Understanding Git's Three States

Every file in your Git repository can be in one of three states:

```
📁 Working Directory     📦 Staging Area     🗄️  Repository
   (Modified)          (Staged/Index)        (Committed)
        |                     |                   |
        |                     |                   |
    [git add] ──────────────→ |                   |
        |                     |                   |
        |              [git commit] ─────────────→ |
        |                     |                   |
        |                     |            [git push] ──→ 🌐 Remote
```

### The Four Essential Commands

1. **`git add`**: Move changes from working directory to staging area
2. **`git commit`**: Save staged changes to local repository
3. **`git push`**: Upload local commits to remote repository
4. **`git pull`**: Download changes from remote repository

### Basic Workflow Example

```bash
# 1. Make changes to files
echo "Hello World" > hello.txt

# 2. Check what changed
git status

# 3. Stage changes
git add hello.txt
# or stage all changes
git add .

# 4. Commit changes
git commit -m "Add hello world file"

# 5. Push to remote repository
git push origin main

# 6. Pull latest changes from remote
git pull origin main
```

## 📁 Creating and Cloning Repositories

### Creating a New Repository

#### Method 1: Initialize Local Repository

```bash
# Create new directory
mkdir my-project
cd my-project

# Initialize Git repository
git init

# Create initial file
echo "# My Project" > README.md

# Add and commit
git add README.md
git commit -m "Initial commit"

# Connect to remote repository
git remote add origin git@github.com:username/my-project.git
git branch -M main
git push -u origin main
```

#### Method 2: Clone Existing Repository

```bash
# Clone repository
git clone git@github.com:username/existing-project.git

# Change into directory
cd existing-project

# Start working!
```

### Understanding Clone vs Fork

| Action    | Purpose                         | When to Use                            |
| --------- | ------------------------------- | -------------------------------------- |
| **Clone** | Create local copy of repository | Working on projects you have access to |
| **Fork**  | Create your own copy on GitHub  | Contributing to projects you don't own |

```bash
# Clone (for repositories you have access to)
git clone git@github.com:company/project.git

# Fork process:
# 1. Click "Fork" on GitHub
# 2. Clone your fork
git clone git@github.com:yourusername/project.git
# 3. Add upstream remote
git remote add upstream git@github.com:company/project.git
```

## 📊 Checking Status and Logs

### Git Status - Your Best Friend

```bash
# Check repository status
git status

# Short status format
git status -s
```

**Understanding Git Status Output:**

```bash
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
    modified:   README.md
    new file:   src/app.js

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
    modified:   package.json

Untracked files:
  (use "git add <file>..." to include in what will be committed)
    config.json
```

**Status Indicators:**

- `M` = Modified
- `A` = Added (new file)
- `D` = Deleted
- `R` = Renamed
- `C` = Copied
- `??` = Untracked

### Git Log - Understanding History

```bash
# Basic log
git log

# One line per commit
git log --oneline

# Show last 5 commits
git log -5

# Show commits with file changes
git log --stat

# Show commits with actual changes
git log -p

# Graphical representation
git log --graph --oneline --all

# Filter by author
git log --author="John Doe"

# Filter by date
git log --since="2 weeks ago"
git log --until="yesterday"

# Filter by commit message
git log --grep="bug fix"

# Show commits affecting specific file
git log -- filename.txt
```

**Useful Log Aliases:**

```bash
# Add these to your Git config
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
git config --global alias.lga "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --all"
```

### Git Diff - See What Changed

```bash
# Show unstaged changes
git diff

# Show staged changes
git diff --staged
# or
git diff --cached

# Compare specific commits
git diff commit1 commit2

# Compare branches
git diff main feature-branch

# Show changes for specific file
git diff filename.txt

# Show word-level differences
git diff --word-diff

# Show only file names that changed
git diff --name-only
```

## 🌐 Working with Remote Repositories

### Understanding Remotes

```bash
# List remote repositories
git remote -v

# Add remote repository
git remote add origin git@github.com:username/repo.git

# Add upstream remote (for forks)
git remote add upstream git@github.com:original/repo.git

# Change remote URL
git remote set-url origin git@github.com:username/new-repo.git

# Remove remote
git remote remove origin

# Rename remote
git remote rename origin destination
```

### Fetching vs Pulling

```bash
# Fetch: Download changes but don't merge
git fetch origin

# Pull: Fetch + merge in one command
git pull origin main

# Set up tracking branch
git branch --set-upstream-to=origin/main main
# Now you can just use:
git pull
```

**When to use Fetch vs Pull:**

- **Use `git fetch`** when you want to see what's changed before merging
- **Use `git pull`** when you're ready to merge remote changes immediately

### Pushing Changes

```bash
# Push to specific branch
git push origin main

# Push and set upstream tracking
git push -u origin feature-branch

# Push all branches
git push --all origin

# Push tags
git push --tags origin
```

## ↩️ Undoing Changes Safely

### The Golden Rule of Git

**Never rewrite history that has been shared with others!**

### Undoing Changes - Decision Tree

```
Has the change been committed?
├─ No (Working Directory)
│  ├─ Discard all changes: git restore .
│  ├─ Discard specific file: git restore filename
│  └─ Unstage file: git restore --staged filename
│
└─ Yes (Committed)
   └─ Create new commit that reverses it: git revert <commit>
       For multiple commits: git revert <commit1>..<commit2>
```

### Specific Undo Scenarios

#### 1. Unstaging Files

```bash
# Unstage specific file
git restore --staged filename.txt

# Unstage all files
git restore --staged .
```

#### 2. Discarding Working Directory Changes

```bash
# Discard changes to specific file
git restore filename.txt

# Discard all changes
git restore .

# Old syntax (still works)
git checkout -- filename.txt
```

#### 3. Reverting Commits (Safe for Shared History)

```bash
# Revert specific commit (creates new commit)
git revert abc123

# Revert without auto-commit (to modify message)
git revert --no-commit abc123

# Revert merge commit
git revert -m 1 abc123

# Revert range of commits
git revert HEAD~3..HEAD
```

## 🛠️ Essential Git Commands Reference

### Daily Commands

```bash
# Status and information
git status                    # Check repository status
git log --oneline            # View commit history
git diff                     # See unstaged changes
git diff --staged            # See staged changes

# Basic workflow
git add .                    # Stage all changes
git add filename             # Stage specific file
git commit -m "message"      # Commit with message
git push                     # Push to remote
git pull                     # Pull from remote

# Branch operations
git branch                   # List branches
git branch new-branch        # Create branch
git checkout branch-name     # Switch branch
git checkout -b new-branch   # Create and switch

# Merging
git merge branch-name        # Merge branch
```

### Information Commands

```bash
# Repository information
git remote -v                # Show remotes
git branch -a                # Show all branches
git tag                      # Show tags
git show commit-hash         # Show commit details

# File information
git blame filename           # Show who changed each line
git log --follow filename    # Show file history
git show HEAD:filename       # Show file at specific commit
```

### Configuration Commands

```bash
# View configuration
git config --list            # Show all config
git config user.name         # Show specific config

# Set configuration
git config --global user.name "Name"
git config --global user.email "email"
git config --global init.defaultBranch main
```

## 📋 Module 3 Exercises

### Exercise 1: Basic Workflow Practice

1. Create a new repository
2. Add several files
3. Practice staging changes selectively
4. Make multiple commits with meaningful messages
5. Push to remote repository

### Exercise 2: Status and Log Exploration

1. Make various changes to files
2. Use `git status` to understand different states
3. Use different `git log` options to explore history
4. Practice using `git diff` to see changes

### Exercise 3: Undo Operations

1. Create some commits
2. Practice undoing changes at different stages:
   - Unstaging files
   - Discarding working directory changes
   - Undoing commits (locally)
   - Reverting commits

### Exercise 4: Remote Operations

1. Clone a repository
2. Make changes and push them
3. Simulate conflicts by making changes in two places
4. Practice pulling and resolving issues

## 🔧 Troubleshooting Common Issues

### "Your branch is ahead of origin/main"

```bash
# You have local commits not pushed yet
git push origin main
```

### "Your branch is behind origin/main"

```bash
# Remote has new commits you don't have
git pull origin main
```

### "Your branch has diverged"

```bash
# Both local and remote have different commits
git pull origin main  # creates merge commit
```

### "Nothing to commit, working tree clean"

```bash
# No changes detected
# Check if you're in the right directory
pwd
git status
```

### "Fatal: not a git repository"

```bash
# You're not in a Git repository
# Either initialize one or navigate to existing repo
git init
# or
cd /path/to/git/repo
```

## ⚖️ Good Practice vs Bad Practice

### Bad: `git add .` → Good: `git add <file>`

This is the **most important rule** in this module.

**Why it's bad:** `git add .` means "save every single file in this folder, including ones I didn't even look at." That can include:

- `.env` files (your passwords and API keys)
- `secrets.json`, `credentials.json`
- Private SSH keys (`id_rsa`)
- Random junk your editor or operating system created (`.DS_Store`, `Thumbs.db`)

Once you push a secret to GitHub, **assume the secret is leaked**, even if you delete it later. You will have to change every password and key that was in the file.

**Do this instead:**

```bash
# Add one specific file
git add src/login.js

# Add a few specific files
git add src/login.js src/login.css

# Or, if you really want to review what's going in
git add -p
```

`git add -p` (the "p" is for "patch") asks you about each change one at a time. It is slower but it stops accidents.

> **Habit to build:** before every `git add`, run `git status` and read the list. If you see something you don't recognize (like `.env`), don't add it.

---

### Bad: committing secrets → Good: a `.gitignore` file before your first commit

A `.gitignore` is a list of files Git should pretend don't exist. **Set this up before your first commit.**

Create a file called `.gitignore` in your project folder, and paste at minimum:

```gitignore
# Secrets — NEVER commit these
.env
.env.local
.env.*.local
secrets.txt
credentials.json
*.key
*.pem
*.p12
id_rsa
id_ed25519

# Operating-system junk
.DS_Store
Thumbs.db

# Editor settings
.vscode/
.idea/

# Build output
node_modules/
dist/
build/
__pycache__/
```

If your project loads settings from `.env`, also create a file called `.env.example` containing just the **names** of the variables (not the values), and commit that. Teammates can copy it.

```bash
# .env (NEVER commit — contains real values)
DATABASE_PASSWORD=hunter2
STRIPE_API_KEY=sk_live_abc123

# .env.example (commit this — names only)
DATABASE_PASSWORD=
STRIPE_API_KEY=
```

---

### Bad: `git push --force` → Good: just `git push`

`git push --force` overwrites the project history on GitHub. If a teammate had pulled the old history, their copy is now broken and they may lose work.

**As a beginner: never type `--force`.** If a normal `git push` fails because someone else pushed first, the right answer is:

```bash
git pull
# resolve any conflicts
git push
```

---

### Bad: rewriting old saves → Good: make a new save that fixes things

Git has powerful tools to edit the past — `git reset --hard`, `git commit --amend`, `git rebase`. **Do not use these as a beginner.** They can permanently delete work, especially if you've already pushed.

If you made a mistake in an old commit, the **safe** way to fix it is:

```bash
# Undo a pushed commit by making a NEW commit that reverses it
git revert <commit-hash>
git push
```

`git revert` doesn't erase history — it adds a new save that says "this undoes the bad one." Safe for shared branches.

---

### Bad: stash → pull → stash pop on the wrong branch → Good: check out the right branch first, then pull, then start

This is one of the most common beginner mistakes. Someone tells you _"start from `dev`"_ or _"take a pull of `dev`"_, and you do this:

```bash
# BAD — you have unsaved changes on some other branch
git stash                  # hide my changes
git pull                   # pull (but you're still on the wrong branch!)
git stash pop              # bring my changes back
```

**Why this is bad:**

- You probably pulled into the **wrong branch** (whatever you happened to be on), not `dev`.
- `stash pop` then dumps your half-finished changes onto a branch they don't belong to.
- If anything conflicts, you now have a mess on a branch you didn't intend to touch — and your "real" branch is still out of date.
- Stash is meant for short, _temporary_ parking. Using it as a way to move work between branches is fragile.

**Do this instead** — when someone says "start from `dev`":

```bash
# GOOD — clean, predictable, no stashing
git checkout dev             # 1. go to dev
git pull                   # 2. get the latest dev from GitHub
git checkout -b feature/my-new-work   # 3. branch off the updated dev
# now start your work
```

**If you already have unsaved changes** when someone asks you to start fresh from `dev`:

```bash
# 1. Commit them on a proper branch first (don't lose them in a stash)
git checkout -b wip/temporary-save
git add path/to/files
git commit -m "WIP: save before switching to dev"

# 2. Now go update dev cleanly
git checkout dev
git pull

# 3. Branch off dev for your real work
git checkout -b feature/my-new-work
```

---

### Bad: pushing directly to `main` or `dev` → Good: push your own branch and open a Pull Request

`main` is the "live" / production version. `dev` is the shared integration branch the whole team builds on. **Never push commits directly to either of them** — even if Git lets you.

**Why it matters:**

- A bad push to `main` can break production for real users.
- A bad push to `dev` breaks every teammate the moment they pull.
- There is no code review, no CI check, no second pair of eyes.
- Reverting a bad push from a shared branch is messy and embarrassing.

**Always do this instead:**

```bash
# 1. Start from the latest dev (or main, depending on the team's flow)
git checkout dev
git pull

# 2. Make a new branch named for what you're doing
git checkout -b fix/login-button-color

# 3. Do your work, commit on the branch, push the branch
git add src/login.css
git commit -m "Fix login button color on mobile"
git push -u origin fix/login-button-color

# 4. Open a Pull Request on GitHub
#    A teammate reviews → CI runs → it gets merged into dev (or main)
```

Branch names should describe what you're doing: `feature/user-profile`, `fix/login-bug`, `docs/readme-update`.

---

### Bad: pushing secrets, even by accident → Good: assume any pushed secret is leaked forever

This is worth its own callout, separate from the `.gitignore` rule earlier.

**The danger:** the moment you run `git push` with a secret in your commit, it is on a public-facing server. Even if you delete the file in the next commit, the secret is still in the project's history — anyone who clones the repo gets it. GitHub also indexes content fast, and bots actively scan for leaked keys.

**Files you must NEVER push:**

- `.env`, `.env.local`, `.env.production`, `.env.*` — anything starting with `.env`
- `secrets.txt`, `secrets.json`, `credentials.json`
- Vault files: `vault.json`, `*.vault`, anything from a password manager export
- Private keys: `*.pem`, `*.key`, `*.p12`, `id_rsa`, `id_ed25519`
- Cloud config with credentials: `aws-credentials`, `.aws/credentials`, `gcp-key.json`, `firebase-adminsdk-*.json`
- Database dumps that contain real user data

**Three layers of defense — use all of them:**

1. **Add them to `.gitignore` before the first commit** (see the secrets section above).
2. **Run `git status` before every `git add`** and read the list. If you see `.env` or `*.key`, _stop_.
3. **Never use `git add .`** — it's the #1 way secrets get pushed.

**If you ever do push a secret:**

- **Rotate the secret immediately.** Change the password, revoke the API key, generate a new private key. Treat the old one as compromised.
- _Then_, separately, ask a senior teammate to help scrub it from the Git history. Don't try `git reset --hard` or `git push --force` on your own — that's how you make the situation worse.

---

### Bad: vague commit messages → Good: short sentence describing the change

```bash
# Bad
git commit -m "stuff"
git commit -m "fix"
git commit -m "asdf"
git commit -m "final FINAL v2"

# Good
git commit -m "Fix login button alignment on mobile"
git commit -m "Add password validation to signup form"
git commit -m "Update README with install instructions"
```

A good rule: imagine someone reads the commit list six months from now. Will they understand what each one did?

---

## 💡 Best Practices

### Commit Best Practices

1. **Make atomic commits**: Each commit should represent one logical change
2. **Write descriptive commit messages**: Explain what and why, not how
3. **Commit frequently**: Small, frequent commits are easier to manage
4. **Test before committing**: Ensure your code works before committing

### Working Directory Best Practices

1. **Keep working directory clean**: Commit or stash changes before switching branches
2. **Use .gitignore**: Prevent accidental commits of unwanted files
3. **Review changes before staging**: Use `git diff` to review what you're committing
4. **Stage related changes together**: Group related changes in single commits

### Remote Repository Best Practices

1. **Pull before pushing**: Always get latest changes before pushing yours
2. **Use descriptive branch names**: Make branch purpose clear
3. **Don't force push to shared branches**: Respect others' work
4. **Communicate with team**: Let others know about significant changes

## ✅ Module 3 Checklist

Before moving to Module 4, ensure you can:

- [ ] Understand Git's three states (working, staging, committed)
- [ ] Execute the basic Git workflow (add, commit, push, pull)
- [ ] Create and clone repositories
- [ ] Use git status, log, and diff effectively
- [ ] Safely undo changes at different stages
- [ ] Work with remote repositories
- [ ] Troubleshoot common Git issues
- [ ] Follow basic Git best practices

---

**Next Module**: [Module 4: Branching &amp; Merging](../04-branching/README.md)

# Example branch naming

feature/new-feature
fix/bug-description
hotfix/urgent-fix
