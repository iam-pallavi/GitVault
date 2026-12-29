# Git Log — Visual Guide

A commit history is a timeline of saved project snapshots. Git log lets you explore that timeline in different ways.

## 1. A simple commit timeline

```text
Oldest                                           Newest
  ●────────────●────────────●────────────●
  A            B            C            D
                              ↑
                         HEAD / main
```

`git log` reads from the newest commit backwards through its parents.

## 2. One-line vs detailed history

```text
git log
└── Full details: commit ID, author, date, message

git log --oneline
└── Compact list: short ID + subject
```

## 3. Branch graph

```text
* D  (main)
| * F  (feature)
|/
* C
* B
* A
```

Command:

```bash
git log --oneline --graph --decorate --all
```

- graph draws branch paths
- decorate labels refs such as branch names
- all includes commits reachable from local refs

## 4. Narrow the history

| Need | Command |
|---|---|
| Latest 5 commits | `git log -5 --oneline` |
| Search message | `git log --grep="fix"` |
| Search author | `git log --author="Pallavi"` |
| One file | `git log -- path/to/file` |
| Follow rename | `git log --follow -- path/to/file` |
| Show patch | `git show <commit-id>` |
| File summary | `git log --stat -3` |

## 5. Remember the difference

```text
git log     → What was committed?
git status  → What is happening now?
git diff    → What lines have changed?
git show    → What did this commit contain?
```

## Practice flow

```text
Create 3 commits
      ↓
git log --oneline
      ↓
git log --graph --all
      ↓
Filter by file / author / message
      ↓
git show <commit-id>
      ↓
Explain the history in your own words
```

**Safety note:** log commands inspect history. They do not edit commits or files.
