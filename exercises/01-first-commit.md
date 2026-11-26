# Exercise 1: First repo and commit

**Goal:** create a repo, make two commits and read the history.

```bash
mkdir git-lab && cd git-lab
git init
echo "hello git" > notes.txt
git status
git add notes.txt
git commit -m "Add notes file"
echo "second line" >> notes.txt
git diff
git commit -am "Add second line"
git log --oneline
```

**Check yourself**
- `git status` shows a clean working tree.
- `git log --oneline` lists two commits.
- You can explain the difference between the working tree, the staging area and the repository.
