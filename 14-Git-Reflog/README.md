<div align="center">
<img src="../assets/git-reflog-animated.svg" width="100%" alt="Git reflog reference movement"/>
# Git Reflog
**Find where HEAD and local branches pointed earlier, and recover commits when a reference moves.**
</div>

---

## 1. What is reflog?

A commit log shows commits reachable from a branch. A reflog records recent movements of local references such as HEAD and branch names. Think of it as a local activity diary: it can record a checkout, reset, rebase, or commit.

Reflogs are local. They are not normally sent to GitHub when you push, and they are not a backup of every uncommitted edit.

## 2. View the reflog

    git reflog
    git reflog --oneline
    git reflog show HEAD

The first command shows recent HEAD movements. The compact form is easier to scan. The exact entries depend on your actions and settings.

## 3. Understand the output

Illustrative example:

    a1b2c3d HEAD@{0}: reset: moving to HEAD~1
    e4f5a6b HEAD@{1}: commit: Add search page
    9c8d7e6 HEAD@{2}: checkout: moving from main to feature

- HEAD@{0} is the newest recorded HEAD position.
- HEAD@{1} is the previous recorded position.
- The hash identifies a commit.
- The text describes the action.

The HEAD@{n} numbers are moving positions, not permanent names. New actions change their numbering.

## 4. Inspect an earlier state

    git show HEAD@{1}
    git show HEAD@{1}:path/to/file

The first command inspects the commit. The second displays one file as it existed at that position. Replace the sample path with a real path.

## 5. Recover after an accidental reset

Imagine you moved your local branch back one commit:

    git reset --hard HEAD~1

This can discard tracked working-tree changes. Only practise in a disposable repository or when you understand the consequences.

Inspect the reflog:

    git reflog --oneline

Copy the hash of the commit you want, inspect it, and preserve it with a branch:

    git show <commit-id>
    git branch recovery <commit-id>
    git switch recovery
    git log --oneline -5

Creating a branch gives the commit a durable reference in this repository. Verify the content before making further changes.

## 6. Recover a deleted branch

If a local branch was deleted but its tip commit remains available, find the commit in the reflog and recreate a branch:

    git branch recovered-feature <commit-id>
    git switch recovered-feature

This only works while the commit object still exists. Reflog entries expire, and unreachable objects can later be pruned.

## 7. Expiry and cleanup

Reflog entries are kept for a limited time. Common default periods are around 90 days for reachable entries and 30 days for unreachable entries, but configuration and maintenance can change them.

Inspect related settings:

    git config --show-origin --get-regexp 'gc\..*reflogExpire'

Avoid reflog-expire or aggressive garbage-collection commands while you are trying to recover work.

## 8. Reflog vs log

| Command | Question answered |
|---|---|
| git log | Which commits are reachable from this history? |
| git reflog | Where did local references recently point? |
| git show | What is in this commit? |
| git branch name hash | How can I keep this commit reachable? |

A commit missing from the current branch log may still be discoverable in a reflog for a while.

## 9. Hands-on practice

Use a new practice folder, not an important project.

### Step 1 — create commits

    mkdir reflog-practice
    cd reflog-practice
    git init
    git config user.name "Practice User"
    git config user.email "practice@example.com"
    echo "Version one" > notes.txt
    git add notes.txt
    git commit -m "Add first note"
    echo "Version two" >> notes.txt
    git add notes.txt
    git commit -m "Add second note"

### Step 2 — inspect history

    git log --oneline
    git reflog --oneline

### Step 3 — move the branch back

    git reset --hard HEAD~1

Compare the two histories:

    git log --oneline
    git reflog --oneline

The second commit is no longer the branch tip, but may still be recorded in the reflog.

### Step 4 — recover it

Copy the correct hash from your own reflog:

    git branch recovery <commit-id>
    git switch recovery
    git log --oneline

Confirm that the second commit is reachable again.

## 10. Common mistakes

- Thinking reflog is shared history. It is local to this repository.
- Assuming entries last forever. They expire and unreachable objects can be pruned.
- Reusing HEAD@{1} later without checking. Its meaning changes as new actions happen.
- Running reset --hard without understanding that it can discard tracked edits.
- Treating reflog as a backup of unsaved or uncommitted files.
- Deleting a recovery branch before verifying the recovered commit.

## 11. Interview questions

1. What is Git reflog? A local record of recent reference movements.
2. How do you view it? git reflog.
3. What does HEAD@{0} mean? The newest recorded HEAD position.
4. Is reflog shared with a remote? No.
5. Can it help after reset? Yes, while the earlier commit remains available.
6. How do you preserve a found commit? Create a branch pointing to its hash.
7. Log vs reflog? Log shows reachable history; reflog records local reference movements.
8. Does reflog keep entries forever? No, entries expire.
9. Can reflog restore unsaved edits? No, it is not a working-file backup.
10. Why inspect the hash before recovery? To ensure it is the intended commit.

## Memory trick

- log = commits reachable now.
- reflog = where local references recently moved.
- show = inspect the candidate.
- branch = keep the commit reachable.

## Completion checklist

- [ ] Read the HEAD reflog.
- [ ] Explain HEAD@{0} and HEAD@{1}.
- [ ] Find a commit after a practice reset.
- [ ] Create and inspect a recovery branch.
- [ ] Explain why reflog is local and temporary.

<div align="center">

### When a pointer moves, reflog remembers the path. 🧭
**GitVault — Learn Git by understanding and practicing.**

</div>
