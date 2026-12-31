# Git Worktree — Visual Guide

## 1. One repository, more than one working folder

~~~text
                 Shared Git repository
                 (objects and refs)
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      Main folder    Linked folder   Linked folder
      main           bug-fix         docs
      own HEAD       own HEAD        own HEAD
      own index      own index       own index
      own files      own files       own files
~~~

Worktrees share repository data, but each checked-out folder has its own working files, index, and HEAD.

## 2. Create a worktree

~~~bash
git worktree add -b bug-fix ../project-bug-fix
~~~

~~~text
Before:
project/                 -> main

After:
project/                 -> main
project-bug-fix/         -> bug-fix
       |
       +-- both belong to the same Git repository
~~~

## 3. Use an existing branch

~~~bash
git worktree add ../project-docs docs
~~~

Git checks out the existing docs branch in the new folder, provided it is not already checked out elsewhere.

## 4. Typical workflow

~~~text
Need to work on a second task
             |
             v
     git worktree list
             |
             v
  git worktree add -b hotfix ../hotfix
             |
             v
        cd ../hotfix
             |
             v
       Edit, test, commit
             |
             v
 Return to main working folder
             |
             v
     git worktree list
             |
             v
  git worktree remove ../hotfix
~~~

## 5. Useful commands

| Goal | Command |
|---|---|
| List worktrees | git worktree list |
| Add new branch + folder | git worktree add -b name path |
| Add existing branch | git worktree add path branch |
| Detached commit checkout | git worktree add --detach path commit |
| Remove linked folder | git worktree remove path |
| Lock unavailable folder | git worktree lock path |
| Unlock folder | git worktree unlock path |
| Preview stale cleanup | git worktree prune --dry-run |

## 6. Safety reminders

- Check git status before removing a worktree.
- Do not check out the same local branch in multiple worktrees.
- Prefer Git's remove command instead of deleting the folder manually.
- Give detached commits a branch if you want to keep them.
- Preview prune before cleaning stale records.

**Remember:** worktree gives another working folder without making a separate clone.
