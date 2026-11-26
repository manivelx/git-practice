# Exercise 4: Undoing changes

**Goal:** use the right undo command for each situation.

```bash
# 1. Throw away an unwanted edit
echo "oops" >> notes.txt
git restore notes.txt

# 2. Unstage a file you added by mistake
echo "draft" > draft.txt
git add draft.txt
git restore --staged draft.txt

# 3. Undo a commit safely (history is kept)
git add draft.txt && git commit -m "Add draft"
git revert HEAD

# 4. Redo the last commit locally (only if you have not pushed it)
echo "v2" > draft.txt
git commit -am "Update draft"
git reset --soft HEAD~1
git commit -am "Update draft properly"
```

**Check yourself**
- You know why `revert` is safe on shared branches and `reset` is not.
- Run `git reflog` to see every place `HEAD` has been; it is your safety net.
