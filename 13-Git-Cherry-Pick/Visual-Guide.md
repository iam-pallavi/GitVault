# Git Cherry-Pick — Visual Guide

Cherry-pick applies the change introduced by a selected commit onto the branch you are currently on.

## 1. Before

```text
main:       A ── B ── C
                   \
feature:            D ── E ── F
```

You want only the change introduced by E.

## 2. Select and apply

```bash
git log --oneline --all --graph
git switch main
git cherry-pick <E-commit-id>
```

## 3. After

```text
main:       A ── B ── C ── E'
                   \
feature:            D ── E ── F
```

E' is a new commit. E stays on the feature branch. The two commits can have equivalent changes but different IDs.

## 4. Main commands

| Goal | Command |
|---|---|
| Pick one commit | `git cherry-pick <id>` |
| Pick selected commits | `git cherry-pick <id1> <id2>` |
| Pick a range including first commit | `git cherry-pick <oldest>^..<newest>` |
| Apply without committing | `git cherry-pick --no-commit <id>` |
| Continue after conflict | `git cherry-pick --continue` |
| Cancel operation | `git cherry-pick --abort` |
| Skip current sequence item | `git cherry-pick --skip` |

## 5. Conflict path

```text
cherry-pick starts
      ↓
Git reports conflict
      ↓
git status
      ↓
Edit and resolve the file
      ↓
git add <resolved-file>
      ↓
git cherry-pick --continue
```

If you no longer want the operation, use `git cherry-pick --abort`.

## 6. Choose the right tool

```text
Need one specific change?       → cherry-pick
Need to integrate a branch?     → merge
Need to replay commits on base? → rebase
```

**Safety habit:** check your current branch and inspect the selected commit before applying it.
