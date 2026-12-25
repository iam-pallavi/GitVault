<div align="center">
# Git Merge — Animated Visual Guide
### Understand how Git combines branch histories.
</div>

> Use this guide alongside [Git Merge README](README.md). The README explains commands; this page focuses on the visual flow.

---

## 1. Branches before merging
<img src="../assets/git-merge-animated.svg" width="100%" alt="Git merge branch diagram"/>

**What happens:** The feature branch contains work that is not yet part of the destination branch.

## 2. Fast-forward merge
```text
Before:
A---B  main
     \
      C---D  feature

After:
A---B---C---D  main
```

**What happens:** If the destination branch has not diverged, Git moves its pointer forward. No merge commit is needed.

## 3. Three-way merge
```text
          C---D  feature
         /     \
A---B---+-------M  main
```

**What happens:** Git uses the common ancestor and both branch tips to combine changes. The result is recorded in merge commit `M`.

## 4. Merge conflict markers
```text
<<<<<<< HEAD
Current branch content
=======
Incoming branch content
>>>>>>> feature
```

**What happens:** Git pauses because it needs you to decide what the final content should be. Edit the file, remove the markers, stage the resolution, and complete the merge.

## 5. Complete merge workflow
```text
Check current branch
        ↓
Switch to destination branch
        ↓
Run git merge <source-branch>
        ↓
   Conflict?
    /     \
  No       Yes
  |         |
Verify   Edit conflicted files
           ↓
        git add
           ↓
      Complete merge
           ↓
         Verify
```

### Learning rule
**A merge combines history; it does not simply copy a folder from one branch to another.**

<div align="center">
### Inspect → Merge → Resolve → Verify 🚀
</div>