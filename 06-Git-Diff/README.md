<div align="center">
<img src="../assets/git-diff-animated.svg" width="100%" alt="Git diff comparisons"/>
# Git Diff
**See exactly what changed before saving or sharing your work.**
</div>

## 1. What does Git diff do?
Imagine editing a paragraph and wanting to see what changed before replacing the old version. Git diff compares two versions and displays only their differences.

## 2. The three places
- **HEAD:** latest committed snapshot.
- **Index / staging area:** content selected for the next commit.
- **Working directory:** files you are editing.

    HEAD <-- git diff --staged --> INDEX <-- git diff --> WORKING TREE

Plain git diff compares the working directory with the index. It shows unstaged changes to tracked files.

## 3. See unstaged changes

    git status
    git diff

A line starting with minus was removed from the old side. A line starting with plus was added on the new side.

    -My project is a website.
    +My project is a cloud learning website.

## 4. See staged changes

    git add README.md
    git diff --staged

This compares the index with HEAD. The older option --cached means the same thing. Review this output before committing.

## 5. See all tracked changes since the last commit

    git diff HEAD

This compares the working tree with the latest commit, including staged and unstaged tracked changes.

## 6. Compare one file

    git diff -- README.md
    git diff --staged -- README.md

The first shows unstaged changes; the second shows staged changes. The double dash separates options from the path.

## 7. Compare two commits

    git log --oneline
    git diff <older-commit> <newer-commit>

This displays content differences between the two commit snapshots.

## 8. Compare branches

    git diff main..feature

Two dots compare the snapshots at the two tips.

    git diff main...feature

Three dots compare the merge base of main and feature with the feature tip. This is useful for reviewing what feature changed since it split from main. These commands compare content; they do not merge branches.

## 9. Compare with remote information

    git fetch origin
    git diff HEAD origin/main
    git diff origin/main...HEAD

Fetch updates remote-tracking references but does not merge changes into your branch. The last command shows your branch's changes since its common starting point with origin/main.

## 10. Helpful options

| Command | Purpose |
|---|---|
| git diff --stat | Summary of changed files and line counts |
| git diff --name-only | Only changed file names |
| git diff --name-status | File names with status letters |
| git diff --word-diff | Show changes at word level |
| git diff --check | Check whitespace errors such as trailing spaces |
| git diff -U5 | Show five context lines around changes |

## 11. Read a diff header
- diff --git identifies old and new paths.
- --- marks the old side.
- +++ marks the new side.
- @@ gives the line range.
- + and - show added and removed lines.

## 12. Review before committing

    git status
    git diff
    git add README.md
    git diff --staged
    git diff --check
    git commit -m "Update project notes"

Review all staged files, not only the file you edited most recently.

## 13. Hands-on practice
Use a temporary repository:

    mkdir diff-practice
    cd diff-practice
    git init
    echo "My first project" > notes.txt
    git add notes.txt
    git commit -m "Add first note"

Now edit and inspect:

    echo "I am learning Git diff" >> notes.txt
    git diff
    git add notes.txt
    git diff
    git diff --staged

Notice plain git diff becomes empty after staging. The staged version appears in git diff --staged.

Make another commit and compare:

    echo "I can compare versions" >> notes.txt
    git add notes.txt
    git commit -m "Add comparison note"
    git log --oneline
    git diff HEAD~1 HEAD

## 14. Common mistakes
- **No output from git diff:** changes may already be staged. Try git diff --staged.
- **Thinking diff saves changes:** it only displays a comparison; add and commit save versions.
- **Confusing two-dot and three-dot:** they use different starting points.
- **Ignoring untracked files:** check git status; plain diff does not normally show their contents.
- **Comparing wrong branches:** confirm names with git branch --all.

## 15. Interview questions
1. **What is Git diff?** It displays differences between Git versions.
2. **What does plain git diff compare?** Working directory against index.
3. **How do you view staged changes?** git diff --staged or --cached.
4. **How do you view all tracked changes since HEAD?** git diff HEAD.
5. **How do you compare commits?** git diff <older> <newer>.
6. **Difference between A..B and A...B?** Two dots compare tips; three dots compare the merge base with B.
7. **How do you show changed names only?** git diff --name-only.
8. **How do you get a short summary?** git diff --stat.
9. **Does diff stage or commit?** No.
10. **Why can diff be empty after git add?** The change is staged; use --staged.

## Memory trick
- git diff = what did I edit but not stage?
- git diff --staged = what am I about to commit?
- git diff HEAD = what changed since my last commit?
- git diff A B = how are snapshots different?

## Completion checklist
- [ ] Explain HEAD, index, and working directory.
- [ ] View unstaged and staged changes.
- [ ] Compare files, commits, and branches.
- [ ] Understand two-dot and three-dot comparisons.
- [ ] Review staged changes before committing.
