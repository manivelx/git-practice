# Git Cheatsheet

## Setup

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

## Everyday

| Task | Command |
|---|---|
| Start a repo | `git init` |
| Copy a repo | `git clone <url>` |
| See changes | `git status`, `git diff` |
| Stage files | `git add <file>` or `git add -p` |
| Commit | `git commit -m "message"` |
| History | `git log --oneline --graph --all` |

## Branches

| Task | Command |
|---|---|
| List branches | `git branch` |
| New branch and switch | `git switch -c feature/name` |
| Switch branch | `git switch main` |
| Merge into current branch | `git merge feature/name` |
| Delete merged branch | `git branch -d feature/name` |

## Undo

| Situation | Command |
|---|---|
| Discard edits in a file | `git restore <file>` |
| Unstage a file | `git restore --staged <file>` |
| Fix the last commit message | `git commit --amend` |
| Undo a commit, keep the history | `git revert <commit>` |
| Move the branch back, keep changes | `git reset --soft HEAD~1` |

`git reset --hard` deletes uncommitted work. Check `git status` first.

## Remotes

```bash
git remote add origin <url>
git push -u origin main
git pull --rebase
git fetch --prune
```

## Stash

```bash
git stash push -m "wip"
git stash list
git stash pop
```
