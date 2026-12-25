<div align="center">

<img src="../assets/git-undo-animated.svg" width="100%" alt="Git Undo — choose the right command"/>

# Git Undo

**Made a mistake in Git? First check where the change is. Then choose the command that matches it.**

</div>

---

## 📌 What You Will Learn

- Undo an edit that is not staged
- Unstage a file without deleting your edits
- Undo a commit and understand the options
- Know when to use restore, reset, or revert
- Recover carefully and avoid losing work

## 1. 🧠 First, find where your change is

Before undoing anything, run:

    git status

Git shows whether a file is modified, staged, or already committed.

Think of writing an assignment:

- **Working directory:** the page you are currently writing.
- **Staging area:** the pages you have selected to submit.
- **Commit:** a version you have saved in your project history.

The right undo command depends on which step you want to go back from.

## 2. ✏️ Undo an edit that is not staged

Imagine you changed a sentence in notes.txt, but now you want the last saved version back.

Check first:

    git status
    git diff

If you are sure you do not need the new edit, run:

    git restore notes.txt

This brings the file back to the version in the staging area. If the file was not staged before, that is usually the version from your latest commit.

**Important:** this discards the unstaged edits in that file. Make a copy first if you may need them.

To restore all unstaged tracked-file changes in the current folder:

    git restore .

Use this carefully. It can discard edits in more than one file.

## 3. 📥 Unstage a file, but keep your edits

Suppose you ran git add notes.txt by mistake. You wanted to stage only another file.

Use:

    git restore --staged notes.txt

What happens?

- The file is removed from the staging area.
- Your edits remain in the file.
- You can edit it more or stage it later.

Check the result:

    git status

**Remember:** --staged changes the staging area. It does not throw away the edits in your working file.

## 4. 🔁 Undo a commit that is already saved

There are two common situations. Choose based on whether you want to keep the changes.

### Option A: Remove the latest commit, but keep all its changes staged

    git reset --soft HEAD~1

The latest commit is removed from the current branch history, but its changes stay staged. You can make a new commit with a better message or add more changes.

### Option B: Remove the latest commit and keep its changes as unstaged edits

    git reset HEAD~1

This uses Git's default **mixed** reset. The commit is removed from the current branch history. Its changes remain in your files, but they are no longer staged.

### Option C: Move back and discard the changes too

    git reset --hard HEAD~1

<blockquote>

**⚠️ Be careful with --hard.** It moves the branch back, resets the staging area, and makes tracked files match that commit. Work that exists only in the discarded changes can be lost. Do not use it just to experiment.

</blockquote>

### Quick comparison

| Command | Commit removed from current branch? | Changes after reset |
|---|---|---|
| --soft | Yes | Staged |
| --mixed (default) | Yes | Unstaged in files |
| --hard | Yes | Discarded from tracked files |

HEAD~1 means the commit just before the current commit. Reset changes the current branch history; it does not create a new commit.

## 5. 🛡️ Undo a commit safely with revert

Imagine you pushed a commit to GitHub and your teammates may already have pulled it. Rewriting shared history can create problems for them.

In this situation, use revert:

    git log --oneline
    git revert <commit-id>

Git creates a **new commit** that reverses the changes from the selected commit. The earlier commit remains in history.

To undo the latest commit:

    git revert HEAD

If Git opens an editor, save and close it to confirm the revert message.

If a conflict happens:

    git status
    # Fix the conflicted file
    git add <file>
    git revert --continue

To cancel a revert that is in progress:

    git revert --abort

## 6. 🧭 Restore one file from an older commit

Maybe you changed only one file and want its earlier version, without moving the whole branch back.

First find the commit:

    git log --oneline

Then restore that file from the commit you choose:

    git restore --source=<commit-id> -- notes.txt

This changes the file in your working directory. It does not create a commit automatically. Review it, then stage and commit if it is the version you want:

    git diff
    git add notes.txt
    git commit -m "Restore notes from earlier version"

## 7. 🧹 Remove untracked files carefully

Sometimes you create a temporary file that Git is not tracking. To see what Git would remove, run:

    git clean -n

The -n option is a preview. It does not delete anything.

Only if the preview is correct, you can remove untracked files with:

    git clean -f

To include untracked directories too:

    git clean -fd

**Warning:** clean removes untracked files from your working folder. It is not the same as undoing a tracked-file edit. Always preview first.

## 8. 🔍 Check your work before and after undoing

    git status
    git diff
    git diff --staged
    git log --oneline --decorate -5

A useful habit: run git status before an undo command and again after it.

## 9. 🧪 Hands-on practice

Do this in a practice repository, not in an important project.

### Practice A — discard an unstaged edit

    mkdir git-undo-practice
    cd git-undo-practice
    git init
    echo "First line" > notes.txt
    git add notes.txt
    git commit -m "Add notes file"
    echo "A temporary second line" >> notes.txt
    git status
    git restore notes.txt
    cat notes.txt

You should see only First line again.

### Practice B — unstage but keep the edit

    echo "Keep this new line" >> notes.txt
    git add notes.txt
    git status
    git restore --staged notes.txt
    git status
    cat notes.txt

The new line should still be in the file, but the file should no longer be staged.

### Practice C — compare soft and mixed reset

Make two small commits, then try each reset in a disposable practice repository:

    git add notes.txt
    git commit -m "Add another note"
    git reset --soft HEAD~1
    git status

Now make the commit again, and try:

    git commit -m "Add another note again"
    git reset HEAD~1
    git status

Notice the difference: soft keeps the changes staged; mixed leaves them unstaged.

### Practice D — revert a commit

Create a small change and commit it. Then run:

    git log --oneline
    git revert HEAD
    git log --oneline

You should see a new revert commit. The earlier commit is still visible.

## 10. 🚫 Common mistakes

- **Running git restore file without checking:** it can discard edits you wanted to keep.
- **Using git reset --hard casually:** it can remove tracked-file changes from your working tree.
- **Using reset on shared history:** teammates may already depend on those commits. Prefer revert for shared changes.
- **Thinking unstage means delete:** git restore --staged keeps your file edits.
- **Running git clean -f without preview:** untracked files can be deleted. Use git clean -n first.

## 11. 🎤 Interview Questions

<details>
<summary>1. What is the difference between git restore and git reset?</summary>

restore changes file content in the working directory or staging area. reset moves the current branch to another commit and, depending on the option, may also change the staging area and working tree.

</details>

<details>
<summary>2. How do you unstage a file without losing your changes?</summary>

    git restore --staged <file>

</details>

<details>
<summary>3. What does git reset --soft HEAD~1 do?</summary>

It removes the latest commit from the current branch position but keeps its changes staged.

</details>

<details>
<summary>4. What is the default mode of git reset?</summary>

The default is --mixed. It moves the branch and resets the staging area, while keeping the file changes in the working directory.

</details>

<details>
<summary>5. Why is git reset --hard dangerous?</summary>

It can discard tracked-file changes in the working directory and staging area. Work that is not saved elsewhere may be lost.

</details>

<details>
<summary>6. When should you use git revert?</summary>

Use it when you want to reverse a commit by adding a new commit, especially when the original commit has already been shared.

</details>

<details>
<summary>7. Does git revert delete the old commit?</summary>

No. It keeps the old commit in history and adds a new commit that reverses its changes.

</details>

<details>
<summary>8. How do you restore one file from an older commit?</summary>

    git restore --source=<commit-id> -- <file>

</details>

<details>
<summary>9. How can you preview untracked files that git clean would remove?</summary>

    git clean -n

</details>

<details>
<summary>10. What should you check before running an undo command?</summary>

Run git status and review git diff or git diff --staged. Make sure you know whether the changes are unstaged, staged, or committed.

</details>

## ✅ Topic Checklist

- [ ] I can discard an unstaged edit with git restore.
- [ ] I can unstage a file without deleting its edits.
- [ ] I understand soft, mixed, and hard reset.
- [ ] I know why revert is safer for shared commits.
- [ ] I can restore one file from an older commit.
- [ ] I preview untracked-file cleanup before deleting anything.

---

## 🧠 Easy way to remember

- **restore** → bring file content back.
- **reset** → move the current branch back; choose what happens to the changes.
- **revert** → make a new commit that reverses an old commit.
- **clean** → remove untracked files (preview first).

**Golden rule:** Check git status first. If a commit is already shared, think revert before reset.
