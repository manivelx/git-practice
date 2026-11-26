# Exercise 5: Stash and remotes

**Goal:** park unfinished work, then push and pull with GitHub.

```bash
# Stash unfinished work to switch tasks
echo "half-done" >> notes.txt
git stash push -m "half-done notes"
git status               # clean again
git stash pop            # bring the work back

# Connect to a new, empty GitHub repo and push
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main

# Later, update from the remote
git pull --rebase
```

**Check yourself**
- `git remote -v` shows `origin`.
- You can explain `fetch` (download only) versus `pull` (fetch and integrate).
