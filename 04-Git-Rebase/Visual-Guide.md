<div align="center">

# Git Rebase — Animated Visual Guide

### Follow how Git replays commits onto a new base.

</div>

> Use this page alongside the [Git Rebase README](README.md). The README covers commands; this page focuses on the commit graph.

## 1. Before rebase

<img src="../assets/git-rebase-animated.svg" width="100%" alt="Feature commits before rebase"/>

    C1---C2  feature
   /
A---B---D---E  main

Feature work started at an older point. The main branch has moved forward.

## 2. After rebase

    A---B---D---E---C1'---C2'  feature
                 main

Git replays each feature commit on top of the new base. The replayed commits have new IDs.

## 3. Rebase workflow

    git switch feature
            |
            v
    git rebase main
            |
            v
    Git replays commits one by one
            |
            v
       Any conflict?
       /         \
     Yes          No
      |            |
    Resolve       Rebase
    file          complete
      |
    git add path/to/file
      |
    git rebase --continue

## 4. Interactive rebase

    pick    Commit A  → keep
    reword  Commit B  → edit message
    squash  Commit C  → combine with previous
    fixup   Commit D  → combine, discard its message
    drop    Commit E  → remove from resulting history

## 5. Recovery commands
- git rebase --continue — continue after resolving a conflict.
- git rebase --abort — cancel and return to the pre-rebase state.
- git rebase --skip — omit the current commit; use only intentionally.

## 6. Safety reminder

Do not casually rebase commits already shared with collaborators. Rewriting shared history can disrupt other people's work.
