---
title: Git, SSH & Multi-Account Setup
tags:
  - git
  - ssh
  - github
  - dev-workflow
  - windows
created: 2026-12-17
---

# Git, SSH & Multi-Account Setup

> [!summary] Architecture at a Glance
> Running two GitHub accounts simultaneously **without switching in the browser** relies on two separate pieces:
> 1. **SSH Host Aliases (`~/.ssh/config`)** → Controls *which account authenticates* when pushing/pulling.
> 2. **Git `includeIf` (`~/.gitconfig`)** → Controls *which name & email* are written onto commits per folder.

| Account      | Project Folder           | SSH Host Alias    | SSH Key                       | Git Config File         |
| :----------- | :----------------------- | :---------------- | :---------------------------- | :---------------------- |
| **Work**     | `C:/.../WorkFolder/`     | `github.work`     | `~/.ssh/id_ed255555_work_new` | `~/.gitconfig-work`     |
| **Personal** | `C:/.../PersonalFolder/` | `github-personal` | `~/.ssh/id_ed255555_personal` | `~/.gitconfig-personal` |
|              |                          |                   |                               |                         |

---

## 1. Core Git Identity & Defaults

```bash
# Set global username and email (fallback when outside includeIf folders)
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"

# Set default branch name for new repos
git config --global init.defaultBranch main

# Pull using rebase by default (cleaner history)
git config --global pull.rebase true

# View all effective settings and which file sets each one
git config --list --show-origin
```

---

## 2. Multi-Account Identity with `includeIf` (Windows)

> [!warning] Watch the Syntax
> Always use **`gitdir/i:`** (with the slash) for case-insensitive matching on Windows paths, and end folder paths with a trailing `/`. Note that `includeIf` **only triggers inside an initialized Git repo** (a folder containing `.git`).

### Global Config (`~/.gitconfig`)
Open with `notepad ~/.gitconfig` (Git Bash) or `notepad $HOME\.gitconfig` (PowerShell):

```ini
[filter "lfs"]
	required = true
	clean = git-lfs clean -- %f
	smudge = git-lfs smudge -- %f
	process = git-lfs filter-process

[user]
	name = Name
	email = 11111+personal@email.com

[includeIf "gitdir/i:C:/Users/Docs/WorkFolder/"]
	path = ~/.gitconfig-work

[includeIf "gitdir/i:C:/Users/Docs/PersonalFolder/"]
	path = ~/.gitconfig-personal
```

### Account-Specific Configs
Create `~/.gitconfig-personal` (and a matching `~/.gitconfig-work`):

```ini
# ~/.gitconfig-personal
[user]
	name = caueoliveiraaa
	email = YOUR_ID+caueoliveiraaa@users.noreply.github.com
```

> [!tip] Verify Which Identity Is Active
> Run these inside any **project folder** (not the parent folder):
> ```bash
> git rev-parse --show-toplevel        # Check exact path format Git sees
> git config --show-origin user.email  # Confirm which .gitconfig file wins
> git config --unset user.email        # Remove a repo-local override if needed
> ```

---

## 3. SSH Keys & Config for Multiple Accounts

```bash
# Generate a dedicated Ed25519 key pair for an account
ssh-keygen -t ed25555 -C "your-email@example.com" -f ~/.ssh/id_ed25555_personal

# Start ssh-agent and load the key
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25555_personal

# Print public key to paste into GitHub -> Settings -> SSH and GPG keys
cat ~/.ssh/id_ed25555_personal.pub

# Set strict permissions for SSH directory and keys (Git Bash / Linux / macOS)
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25555* ~/.ssh/config
chmod 644 ~/.ssh/*.pub
```

### SSH Config (`~/.ssh/config`)
```text
# Work account
Host github.work
	HostName github.com
	User git
	IdentityFile ~/.ssh/id_ed25555_work_new
	IdentitiesOnly yes

# Personal account alias
Host github-personal
	HostName github.com
	User git
	IdentityFile ~/.ssh/id_ed25555_personal
	IdentitiesOnly yes
```

### Clone, Test & Switch Remotes
```bash
# Test authentication for each alias
ssh -T git@github.work
ssh -T git@github-personal

# Clone using the custom SSH host alias
git clone git@github-personal:caueoliveiraaa/REPO.git
git clone git@github.work:WORK_ORG/REPO.git

# Fix an existing repo whose origin still points to github.com or HTTPS
git remote -v
git remote set-url origin git@github-personal:caueoliveiraaa/REPO.git
```

---

## 4. Commit Signing with SSH (Optional Verification)

```bash
# Tell Git to sign commits using SSH instead of GPG
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25555_personal.pub

# Sign all commits automatically
git config --global commit.gpgsign true

# Sign a single commit manually
git commit -S -m "feat: add signed commit"

# Verify signature on the latest commit
git log --show-signature -n 1
```

---

## 5. Everyday Remote, Branch & Debugging Commands

```bash
# Check repo status and current branch
git status

# Create and switch to a new branch
git switch -c feat/ssh-setup

# Stage, commit, and push setting upstream
git add .
git commit -m "docs: add git and ssh setup notes"
git push -u origin feat/ssh-setup

# Fetch latest remote refs and prune deleted branches
git fetch --all --prune

# Inspect recent commit history concisely
git log --oneline --graph --decorate -n 10

# Debug SSH connection step by step
ssh -vT git@github-personal
```

---

## 6. Common Errors & Quick Fixes

| Error | Cause | Fix |
| :--- | :--- | :--- |
| `Permission denied to <other-account>` | Repo `origin` uses `github.com` instead of your SSH alias | Run `git remote set-url origin git@github-personal:USER/REPO.git` |
| `GH007: Your push would publish a private email` | Real email used on commit while GitHub email privacy is enabled | Use GitHub's `noreply` email in `.gitconfig-personal`, then amend the commit |
| `includeIf` ignored / shows global email | Missing slash in `gitdir/i:` or tested outside a `.git` repo | Fix typo to `gitdir/i:`, match `C:/...` path, test inside a repo |
| `[user]: command not found` | Tried to execute `.gitconfig` directly in Bash | Read it with `cat ~/.gitconfig` or edit with `notepad ~/.gitconfig` |

```bash
# Rewrite the author on the latest commit after updating your noreply email
git commit --amend --reset-author --no-edit
git push
```

---

