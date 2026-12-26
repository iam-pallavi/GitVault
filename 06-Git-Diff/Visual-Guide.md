# Git Diff — Visual Guide

## Three places

    HEAD -- git diff --staged --> INDEX -- git diff --> WORKING TREE

- HEAD: latest committed snapshot.
- Index: content selected for the next commit.
- Working tree: files being edited.

## Which command?

| Goal | Command |
|---|---|
| Unstaged tracked edits | git diff |
| Staged edits | git diff --staged |
| All tracked edits since HEAD | git diff HEAD |
| One file | git diff -- README.md |
| Two snapshots | git diff A B |
| Feature since common base | git diff main...feature |
| Short summary | git diff --stat |

## Read the signs

    -Old sentence
    +New sentence

Minus means removed from the old side; plus means added on the new side.

## Review routine

    Edit file
      |
    git diff
      |
    git add file
      |
    git diff --staged
      |
    git commit

Diff displays changes. It does not save, stage, or commit them.
