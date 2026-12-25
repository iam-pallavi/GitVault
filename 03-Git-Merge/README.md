<div align="center">
<img src="../assets/git-merge-animated.svg" width="100%" alt="Git merge workflow"/>
# Git Merge
**Git merge combines changes from one branch into the branch currently checked out.**
</div>

---

## 📌 What This Section Covers
- Meaning and purpose of Git merge
- Source branch and destination branch
- Fast-forward and three-way merge
- Merge conflicts and resolution
- Merge abort, verification, practice, and interview questions

## 1. 🧠 What is Git Merge?
A merge integrates changes from one branch into another. The branch currently checked out is the destination; the branch name supplied to `git merge` is the source.

## 2. 🔄 Basic Merge Workflow
<div align="center"><img src="../assets/git-merge-animated.svg" width="100%" alt="Git merge diagram"/></div>

```bash
git status
git switch main
git merge feature-login
git status
git log --oneline --graph --decorate
```

## 3. 🚀 Fast-Forward Merge
A fast-forward is possible when the destination branch has not diverged. Git simply moves its pointer forward; it does not need a merge commit.

```text
A---B  main
     \
      C---D  feature

After:
A---B---C---D  main
```

```bash
git switch main
git merge --ff-only feature
```

`--ff-only` refuses to create a merge commit if fast-forward is not possible.

## 4. 🔀 Three-Way Merge
When both branches have new commits, Git uses the common ancestor and both branch tips to combine the histories. The result is usually recorded as a merge commit.

```text
          C---D  feature
         /     \
A---B---+-------M  main
```

```bash
git switch main
git merge --no-ff feature
```

`--no-ff` creates a merge commit even when Git could fast-forward.

## 5. ⚠️ Merge Conflicts
A conflict occurs when Git cannot automatically combine changes, often because the same lines were edited differently.

```text
<<<<<<< HEAD
Current branch content
=======
Incoming branch content
>>>>>>> feature-login
```

- `<<<<<<< HEAD` begins the current branch version.
- `=======` separates the versions.
- `>>>>>>> feature-login` ends the incoming version.

## 6. 🛠️ Resolve a Merge Conflict
1. Start the merge and inspect `git status`.
2. Open every conflicted file.
3. Choose or combine the intended content.
4. Remove all conflict markers and save the file.
5. Stage the resolved file.
6. Complete the merge if Git has not already completed it.
7. Verify the result.

```bash
git switch main
git merge feature-login
git status
# Edit conflicted files and remove the markers
git add <file-name>
git commit
git status
git log --oneline --graph --decorate
```

> Do not blindly keep one side. Understand both changes and preserve the intended behaviour.

## 7. 🧯 Abort an In-Progress Merge
If a merge is still in progress and you want to return to the pre-merge state:

```bash
git merge --abort
```

If the merge commit has already been created, `git merge --abort` is no longer applicable. Consider a carefully reviewed revert instead.

## 8. 🔍 Useful Merge Commands
| Command | Purpose |
|---|---|
| `git merge <branch>` | Merge source branch into current branch |
| `git merge --ff-only <branch>` | Permit only fast-forward |
| `git merge --no-ff <branch>` | Force a merge commit |
| `git merge --abort` | Cancel an in-progress merge |
| `git status` | Inspect merge/conflict state |
| `git log --oneline --graph --all` | Visualize branch history |

## 9. 🧪 Hands-on Practice
Use a temporary folder so the exercise cannot affect an important project.

```bash
mkdir merge-practice
cd merge-practice
git init
git switch -c main
echo "Project started" > app.txt
git add app.txt
git commit -m "Initial commit"
git switch -c feature
echo "Feature work" >> app.txt
git add app.txt
git commit -m "Add feature work"
git switch main
git merge feature
git log --oneline --graph --all
```

For conflict practice, create two branches from a common commit and edit the same line differently. Merge one branch into the other, resolve the conflict, stage the file, and finish the merge.

## 10. 🎯 Interview Questions
**Q1. What is Git merge?**
It integrates changes from another branch into the currently checked-out branch.

**Q2. Which branch receives the changes?**
The current branch receives the changes; the branch named in the merge command is the source.

**Q3. What is a fast-forward merge?**
Git moves the destination branch pointer forward because no divergent history needs to be combined.

**Q4. What is a three-way merge?**
Git uses the common ancestor and both branch tips to create a combined result, usually with a merge commit.

**Q5. What causes a merge conflict?**
Git cannot automatically reconcile competing changes, often edits to the same lines.

**Q6. How do you resolve a conflict?**
Edit the conflicted files, remove markers, stage the resolution, and complete the merge.

**Q7. How do you cancel an in-progress merge?**
Run `git merge --abort`.

**Q8. Difference between `--ff-only` and `--no-ff`?**
`--ff-only` refuses a non-fast-forward merge; `--no-ff` creates a merge commit even when fast-forward is possible.

**Q9. Does `git merge feature` merge feature into itself?**
No. It merges feature into the branch currently checked out.

**Q10. How do you visualize merge history?**
Run `git log --oneline --graph --decorate --all`.

## 🧠 Memory Trick
**Switch to destination → Merge source → Resolve if needed → Verify**

## ✅ Git Merge Completion Checklist
- [ ] Understand source and destination branches
- [ ] Perform a basic merge
- [ ] Identify a fast-forward merge
- [ ] Understand a three-way merge
- [ ] Resolve a merge conflict
- [ ] Abort an in-progress merge
- [ ] Inspect merge history
- [ ] Complete the hands-on practice

> **Folder status: 🟡 In progress — complete the concepts and hands-on practice.**

<div align="center">
### Understand the history. Merge with confidence. 🚀
**GitVault — Learn Git by understanding and practicing.**
</div>