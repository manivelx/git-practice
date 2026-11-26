# Exercise 2: Branching and merging

**Goal:** build a feature on a branch and merge it back.

```bash
git switch -c feature/greeting
echo "Hello from the feature branch" > greeting.txt
git add greeting.txt
git commit -m "Add greeting"
git switch main
git merge feature/greeting
git log --oneline --graph --all
git branch -d feature/greeting
```

**Check yourself**
- `greeting.txt` exists on `main` after the merge.
- You can tell a fast-forward merge from a merge commit. Try making a commit on `main` first and merge again to see the difference.
