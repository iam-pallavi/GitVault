<div align="center">

<img src="../assets/git-rebase-animated.svg" width="100%" alt="Git rebase workflow"/>

# Git Rebase

**Rebase replays commits from your branch on top of a new base, creating new commit IDs.**

</div>

---

## 📌 What This Section Covers
- Rebase meaning and commit graph
- Basic rebase workflow
- Merge vs rebase
- Conflict resolution and recovery
- Interactive rebase commands
- Safe practices, exercises, and interview questions

## 1. 🧠 What is Git Rebase?

The git rebase command takes commits from your current branch and replays them on top of another base branch or commit. It is commonly used to bring the latest changes from main into a feature branch while keeping the resulting history linear.

**Important:** Rebase creates new commits with new IDs because their parent history has changed.

## 2. 🔄 Understand Rebase

Before rebase:

    C1---C2  feature
   /
A---B---D---E  main

The feature branch started from B. Meanwhile, main advanced to E.

Run these commands while feature is checked out:

    git switch feature
    git rebase main

After rebase:

    A---B---D---E---C1'---C2'  feature
                 main

Git replays the feature commits on top of the latest main.

## 3. ⚙️ Basic Workflow

    git status
    git switch main
    git pull --ff-only origin main
    git switch feature
    git rebase main
    git log --oneline --graph --decorate --all

Use the correct branch names. For local practice, you do not need a remote repository.

## 4. 🔀 Git Merge vs Git Rebase

| Git Merge | Git Rebase |
|---|---|
| Combines branch histories | Replays commits onto a new base |
| May create a merge commit | Creates new commit IDs for replayed commits |
| Preserves existing branch topology | Often creates a linear history |
| Does not rewrite existing commits | Rewrites the commits being rebased |

Neither is universally better. Follow your team's workflow.

## 5. ⚠️ Rebase Conflicts

A conflict happens when a commit cannot be replayed cleanly.

1. Run git status to identify conflicted files.
2. Open each file and resolve the conflict markers.
3. Remove the markers and keep the correct final content.
4. Stage the resolved file and continue:

    git add path/to/file
    git rebase --continue

Useful recovery commands:

| Command | Purpose |
|---|---|
| git rebase --continue | Continue after resolving conflicts |
| git rebase --abort | Cancel and return to the original branch state |
| git rebase --skip | Skip the current commit; only if you intentionally want to omit it |
| git rebase --show-current-patch | Inspect the patch currently being replayed |
| git status | Check what Git expects next |

## 6. 🧹 Interactive Rebase

Interactive rebase helps clean up a sequence of commits: combine small commits, edit messages, reorder commits, or remove a commit.

    git rebase -i HEAD~3

Git opens an editor with a list similar to:

    pick   a1b2c3d Add login page
    pick   d4e5f6a Fix login spacing
    pick   123abcd Update login validation

| Command | Meaning |
|---|---|
| pick | Keep the commit |
| reword | Edit the commit message |
| edit | Pause to amend or split the commit |
| squash | Combine with previous commit and edit the combined message |
| fixup | Combine with previous commit and discard this commit's message |
| drop | Remove the commit from the resulting history |
| exec | Run a shell command during rebase |

Example: combine the second commit into the first:

    pick   a1b2c3d Add login page
    squash d4e5f6a Fix login spacing
    pick   123abcd Update login validation

Save and close the editor, then follow Git's prompts. Dropping or changing commits can remove work from the resulting history.

## 7. 🛑 Golden Rule: Do Not Rebase Shared Public History

Avoid rebasing commits already pushed and used by collaborators. Rebase replaces commits with new IDs and can disrupt other people's work.

- Rebase your own local feature commits when appropriate.
- Coordinate with your team before rewriting a shared branch.
- Do not use git push --force as a routine fix.
- If a force update is explicitly approved for a branch you own, prefer git push --force-with-lease and understand the consequences.

## 8. 🧪 Hands-on Practice

Use a temporary repository so your real project stays safe.

    mkdir rebase-practice
    cd rebase-practice
    git init

    # Create the first commit
    echo "Project start" > notes.txt
    git add notes.txt
    git commit -m "Initial commit"

    # Create a feature commit
    git switch -c feature
    echo "Feature work" >> notes.txt
    git add notes.txt
    git commit -m "Add feature work"

    # Add a new commit to main
    git switch main
    echo "Main update" >> notes.txt
    git add notes.txt
    git commit -m "Update main notes"

    # Rebase feature on updated main
    git switch feature
    git rebase main
    git log --oneline --graph --decorate --all

**Observe:** The feature commit is replayed on top of the latest main commit. If both branches changed the same line, resolve the conflict and continue.

### Practice challenges
1. Create two commits on a feature branch and rebase onto an updated main.
2. Use git rebase -i HEAD~2 to squash two practice commits.
3. Change a commit message using reword.
4. Create and resolve a conflict, then run git rebase --continue.
5. Start a rebase and cancel it using git rebase --abort.

## 9. 🎯 Interview Questions
1. What is Git rebase?
2. How is rebase different from merge?
3. Does rebase change commit hashes? Why?
4. What is a linear commit history?
5. What is interactive rebase?
6. What is the difference between squash and fixup?
7. How do you resolve a conflict during rebase?
8. What do --continue, --skip, and --abort do?
9. Why should you avoid rebasing shared public commits?
10. What does git rebase -i HEAD~3 do?

## 10. ✅ Completion Checklist
- [ ] I can explain rebase in my own words.
- [ ] I can rebase a feature branch onto main.
- [ ] I understand that rebased commits receive new IDs.
- [ ] I can resolve a rebase conflict.
- [ ] I can continue and abort a rebase.
- [ ] I can use interactive rebase to squash and reword commits.
- [ ] I understand why shared public history should not be rebased casually.

## 🧠 Remember

**Merge** joins branch histories. **Rebase** replays your commits on a new base. Rebase can make history cleaner, but it rewrites commit history—use it thoughtfully.

## 📚 References
- [Git official documentation — git-rebase](https://git-scm.com/docs/git-rebase)
- [GitHub Docs — About Git rebase](https://docs.github.com/en/get-started/using-git/about-git-rebase)
- [Atlassian Git Tutorial — Rebase](https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase)
