<div align="center">

# Git Undo — Visual Guide

**First find where the change is. Then choose the matching undo command.**

<img src="../assets/git-undo-animated.svg" width="100%" alt="Git Undo command overview"/>

</div>

## 1. Where is the change?

    You edit a file
         |
         v
    Working directory
         |
       git add
         v
    Staging area
         |
      git commit
         v
    Commit history

## 2. Choose the command

| Your situation | Command | What it does |
|---|---|---|
| Unstaged edit should be discarded | git restore file | Restores from the index |
| File was staged by mistake | git restore --staged file | Unstages it; edits remain |
| Latest commit should be removed, changes kept staged | git reset --soft HEAD~1 | Moves branch back; keeps index |
| Latest commit should be removed, changes kept unstaged | git reset HEAD~1 | Mixed reset is the default |
| Shared commit needs reversing | git revert <id> | Adds a new reversing commit |
| Preview untracked cleanup | git clean -n | Shows what would be removed |

## 3. Reset: what stays after each option?

                     --soft       --mixed       --hard
    Commit history   moves back    moves back    moves back
    Staging area     keeps changes clears        clears
    Working files    keep changes  keep changes  reset to target

--hard can discard tracked-file work. Use it only when you are certain.

## 4. Revert keeps the story in history

    Before:
    A --- B --- C  main

    Run: git revert C

    After:
    A --- B --- C --- R  main
                      ^
                      New commit reversing C

The original commit C remains. R is a new commit that reverses its changes.

## 5. Safe mini-workflow

    git status
    git diff
    git diff --staged
    # Choose the correct undo command
    git status
    git log --oneline --decorate -5

**Remember:** restore = file content, reset = move branch, revert = reverse with a new commit, clean = untracked files.
