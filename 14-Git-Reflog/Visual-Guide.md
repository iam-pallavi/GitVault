# Git Reflog — Visual Guide

## 1. Log and reflog answer different questions

    git log
      └── Which commits can I reach from this branch now?

    git reflog
      └── Where did HEAD or a local branch point recently?

## 2. Example reference movement

    Before reset:

    main ── A ── B
                 ↑
                HEAD

    After: git reset --hard HEAD~1

    main ── A
           ↑
          HEAD

    Reflog may still record:
    HEAD@{0}  reset: moving to HEAD~1  → A
    HEAD@{1}  commit: Add second note  → B

The example is illustrative. Your hashes and labels will differ.

## 3. Safe recovery flow

    Unexpected branch movement
              |
              v
       git reflog --oneline
              |
              v
      Find the earlier commit hash
              |
              v
          git show <hash>
              |
              v
     git branch recovery <hash>
              |
              v
       Inspect the recovery branch

## 4. Remember

- Reflog is local, not a remote backup.
- Entries expire.
- Prefer a named recovery branch over relying on a moving HEAD@{n}.
- Avoid cleanup commands while recovering work.

## 5. Practice commands

    git reflog --oneline
    git show HEAD@{1}
    git branch recovery <commit-id>
    git switch recovery
    git log --oneline --decorate

**Inspect first, preserve the commit, then verify the recovered state.**
