# Git & GitHub Complete Workflow Guide 🚀

This repository contains a **step-by-step guide for using Git and GitHub** from scratch.  
It covers initializing a repository, creating branches, pushing code, tagging versions, and common Git workflows.

---

# 1. Install Git

Download Git from the official website:

https://git-scm.com/downloads

Verify installation:

```bash
git --version
```

---

# 2. Configure Git (First Time Setup)

Set your username and email:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Check configuration:

```bash
git config --list
```

---

# 3. Create a New Project Directory

```bash
mkdir my-project
cd my-project
```

Or create/open the folder using **VS Code**.

---

# 4. Initialize Git Repository

Initialize Git in your project folder:

```bash
git init
```

This creates a hidden **.git** folder that tracks all changes.

---

# 5. Create a Repository on GitHub

Go to GitHub and create a new repository.

Example repository URL:

```
https://github.com/username/my-project.git
```

---

# 6. Connect Local Project to GitHub

Add the GitHub repository as a remote:

```bash
git remote add origin https://github.com/username/my-project.git
```

Check the remote connection:

```bash
git remote -v
```

---

# 7. Add Files to Git

Add all files:

```bash
git add .
```

Add a specific file:

```bash
git add filename
```

---

# 8. Commit Changes

Save the changes in Git history:

```bash
git commit -m "Initial commit"
```

---

# 9. Create a New Branch

Create a branch:

```bash
git branch version-1
```

Switch to the branch:

```bash
git checkout version-1
```

Create and switch in one command:

```bash
git checkout -b version-1
```

---

# 10. Check Current Branch

```bash
git branch
```

The `*` indicates the current branch.

---

# 11. Push Branch to GitHub

Push your branch to GitHub:

```bash
git push -u origin version-1
```

After this, you can simply use:

```bash
git push
```

---

# 12. Pull Latest Changes

Get latest updates from the remote repository:

```bash
git pull origin version-1
```

---

# 13. Switch Between Branches

```bash
git checkout branch-name
```

Example:

```bash
git checkout version-2
```

---

# 14. Create Branch From Another Branch

Example: create **version-5** from **version-4**

```bash
git checkout version-4
git checkout -b version-5
```

---

# 15. Merge Branches

Example: merge version-5 into main

```bash
git checkout main
git merge version-5
```

---

# 16. Create Git Tags (Version Releases)

Create a tag:

```bash
git tag v1.0
```

Push tag to GitHub:

```bash
git push origin v1.0
```

Push all tags:

```bash
git push --tags
```

---

# 17. Check Git History

Full history:

```bash
git log
```

Short version:

```bash
git log --oneline
```

---

# 18. Check File Status

```bash
git status
```

Shows:
- modified files
- staged files
- untracked files

---

# 19. Remove File From Git

```bash
git rm filename
```

Commit the change:

```bash
git commit -m "Removed file"
```

---

# 20. Clone an Existing Repository

```bash
git clone https://github.com/username/repository-name.git
```

---

# 21. Typical Daily Git Workflow

```bash
git add .
git commit -m "Updated project"
git push
```

---

# Example Branch Workflow

```
main
 ├── version-1
 ├── version-2
 ├── version-3
 ├── version-4
 └── version-5
```

Each branch represents a **new version or feature update**.

---

# Useful Git Commands Summary

```bash
git init
git add .
git commit -m "message"
git branch
git checkout branch-name
git checkout -b new-branch
git push origin branch-name
git pull
git log --oneline
git tag v1.0
git push --tags
```

---

# Recommended GitHub Workflow

1. Create a repository on GitHub  
2. Initialize Git locally  
3. Connect remote repository  
4. Create feature/version branches  
5. Commit changes  
6. Push branches  
7. Merge when ready  
8. Tag releases  

---

⭐ This guide is useful for **beginners learning Git with VS Code and GitHub**.
