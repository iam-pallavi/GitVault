<div align="center">

# Git Rebase — Easy Visual Guide

**Rebase means putting your branch's work after the latest work from another branch.**

</div>

## 1. Before rebase

<img src="../assets/git-rebase-animated.svg" width="100%" alt="Git rebase visual"/>

```text
      C1---C2  feature
     /
A---B---D---E  main
```

Your feature branch has two commits. Meanwhile, main has moved forward.

## 2. After rebase

```text
A---B---D---E---C1'---C2'  feature
             main
```

Git applies your feature commits again after the latest main commit. The new commits get new IDs.

## 3. Commands in order

```bash
git switch main
git pull --ff-only origin main
git switch feature
git rebase main
git log --oneline --graph --all
```

## 4. If there is a conflict

```bash
git status
# Open the conflicted file and fix the content
git add path/to/file
git rebase --continue
```

To cancel the whole rebase:

```bash
git rebase --abort
```

## 5. Interactive rebase words

- `pick` — keep the commit.
- `reword` — change its message.
- `squash` — join it with the commit above.
- `drop` — remove it from the new history.

Start with:

```bash
git rebase -i HEAD~3
```

## 6. Remember this

- Merge joins branch histories.
- Rebase replays your commits on a new base.
- Rebase changes the IDs of the commits it replays.
- Be careful with commits already shared with teammates.
