# Exercise 3: Merge conflicts

**Goal:** create a conflict on purpose and resolve it.

```bash
echo "color: blue" > settings.txt
git add settings.txt && git commit -m "Add settings"

git switch -c theme-red
echo "color: red" > settings.txt
git commit -am "Use red"

git switch main
echo "color: green" > settings.txt
git commit -am "Use green"

git merge theme-red
```

Git stops with a conflict. Open `settings.txt`; it contains markers like this:

```text
<<<<<<< HEAD
color: green
=======
color: red
>>>>>>> theme-red
```

Edit the file to the final value you want, delete the three marker lines, then:

```bash
git add settings.txt
git commit
```

**Check yourself**
- `git status` is clean and `git log --graph` shows the merge commit.
- Use `git merge --abort` to back out of a conflict you don't want to resolve.
