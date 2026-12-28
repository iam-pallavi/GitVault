<div align="center">
<img src="../assets/git-stash-animated.svg" width="100%" alt="Temporarily save and restore unfinished Git changes"/>
# Git Stash
**Put unfinished changes aside temporarily and return to them later.**
</div>

---

## 1. What problem does stash solve?

Imagine you are editing a feature, but a teammate asks you to check an urgent bug on another branch. Your current work is not ready for a commit.

Git stash can temporarily save selected working-tree and index changes so you can switch tasks with a cleaner working directory.

Think of it as placing unfinished work in a temporary drawer. It is not a replacement for a proper commit or backup.

## 2. Check your work before stashing

```bash
git status
git diff
git diff --staged
```

These commands help you understand what is modified and what is already staged. Stash behavior depends on which changes you ask it to include.

## 3. Save changes with stash

Save tracked, modified changes:

```bash
git stash
```

Add a useful description:

```bash
git stash push -m "WIP: update profile page"
```

Git saves the changes and returns the working tree to a clean state for the tracked files included by the command.

## 4. Include untracked files

By default, a normal stash does not include untracked files. To include them:

```bash
git stash push -u -m "WIP including new files"
```

- `-u` means include untracked files.
- Ignored files are not included by this option.

To include ignored files too, Git has `-a` / `--all`. Use it carefully because generated files and local data may be large or sensitive.

## 5. See saved stashes

```bash
git stash list
```

Example output may look like:

```text
stash@{0}: On main: WIP: update profile page
stash@{1}: On feature: adjust heading
```

The newest stash is usually shown as `stash@{0}`. The number can change when you add or remove entries, so inspect the list before selecting one.

## 6. Apply or pop a stash

Apply a stash and keep it in the stash list:

```bash
git stash apply stash@{0}
```

Apply the latest stash and remove it from the list if application succeeds:

```bash
git stash pop
```

Use `apply` when you want to keep a recoverable copy in the stash list until you verify the restored work. Use `pop` when you are ready for Git to remove that stash entry after applying it.

PowerShell note: quote the stash selector to avoid shell interpretation:

```powershell
git stash apply "stash@{0}"
```

## 7. Apply a stash on another branch

You can create a new branch from a stash:

```bash
git stash branch feature-from-stash stash@{0}
```

Git creates and switches to the new branch, applies the stash, and removes that stash entry if the operation succeeds. This can help when the saved changes fit better on a separate branch.

In PowerShell, quote the selector:

```powershell
git stash branch feature-from-stash "stash@{0}"
```

## 8. Remove stash entries

Delete one stash after confirming you no longer need it:

```bash
git stash drop stash@{0}
```

Clear all stash entries:

```bash
git stash clear
```

Be careful: dropping or clearing stash entries removes those saved references. Do not clear the list just to make it look tidy.

## 9. Stash only selected changes

To interactively choose parts of tracked changes:

```bash
git stash push -p
```

Git shows change sections and asks which pieces should be stashed. This is useful when only part of a file's work should be put aside.

You can also stash a selected path:

```bash
git stash push -m "Save one file" -- README.md
```

Review Git's output and your status afterward to confirm what was saved.

## 10. Stash and staged changes

A normal stash saves tracked working-tree changes, including staged and unstaged changes, and usually restores the index/worktree to a clean state.

If you want to keep staged changes staged when applying:

```bash
git stash apply --index
```

This attempts to restore the original staging state as well. It may fail if the changes no longer apply cleanly.

## 11. Conflicts when applying a stash

A stash may conflict if the target branch has changed the same lines.

1. Read the conflict message.
2. Run `git status` to identify conflicted files.
3. Open each file and decide the correct combined content.
4. Remove conflict markers.
5. Stage resolved files with `git add <file>`.
6. Test or inspect the result.
7. Keep the stash until you are sure the restored work is safe, if you used `apply`.

Do not assume a stash always applies cleanly.

## 12. Hands-on practice

Use a temporary repository.

### Practice A — save and restore work

```bash
mkdir stash-practice
cd stash-practice
git init
echo "First line" > notes.txt
git add notes.txt
git commit -m "Add notes"
echo "Unfinished idea" >> notes.txt
git status
git stash push -m "Save unfinished idea"
git status
git stash list
git stash apply
git status
```

Confirm that the unfinished line returns.

### Practice B — include a new file

```bash
echo "Another unfinished line" >> notes.txt
echo "Draft" > draft.txt
git stash push -u -m "Save tracked and untracked work"
git status
git stash list
git stash pop
git status
```

Notice why `-u` matters: it includes the untracked `draft.txt`.

### Practice C — keep a stash until verified

```bash
git stash push -m "Keep this until checked"
git stash apply
git diff
git stash list
```

After confirming the restored changes are safe, remove the entry you no longer need:

```bash
git stash drop "stash@{0}"
```

### Practice D — inspect stash content

```bash
git stash list
git stash show
git stash show -p "stash@{0}"
```

The patch view helps you see the actual changes saved in the selected stash.

## 13. Common mistakes

- **Expecting untracked files to be saved by plain stash:** use `-u` when needed.
- **Thinking stash is a permanent backup:** commit important work and keep proper backups.
- **Using pop before checking the stash:** use apply first if you want to retain the stash entry while verifying.
- **Applying the wrong entry:** inspect `git stash list` before using a numbered selector.
- **Clearing all stashes casually:** `git stash clear` removes every stash entry.
- **Assuming conflicts cannot happen:** applying a stash can conflict with newer changes.
- **Forgetting to inspect the result:** run `git status` and review the restored files.
- **Stashing secrets or private files:** avoid placing credentials or sensitive data in Git's stash.

## 14. Interview questions

1. **What is Git stash?** A way to temporarily save changes and clean the working tree.
2. **When would you use stash?** When you need to switch tasks before unfinished work is ready to commit.
3. **How do you save changes with a message?** `git stash push -m "message"`.
4. **Does normal stash include untracked files?** No; use `-u` to include them.
5. **What is the difference between apply and pop?** Apply keeps the stash entry; pop removes it after successful application.
6. **How do you list stashes?** `git stash list`.
7. **How do you inspect a stash patch?** `git stash show -p`.
8. **How do you create a branch from a stash?** `git stash branch <branch-name> <stash>`.
9. **How do you delete one stash?** `git stash drop <stash>`.
10. **What does stash clear do?** Removes all stash entries.
11. **Can applying a stash cause conflicts?** Yes, if changes overlap with the target branch's changes.
12. **Is stash a replacement for commit?** No. Commit is better for saving meaningful project history.

## Memory trick

- **stash push** = put work aside.
- **stash list** = see saved work.
- **apply** = restore and keep the stash.
- **pop** = restore and remove the stash after success.
- **drop** = remove one saved entry.
- **clear** = remove all saved entries.

## Completion checklist

- [ ] Save changes with a message.
- [ ] Include untracked files with `-u`.
- [ ] List and inspect saved stashes.
- [ ] Explain apply vs pop.
- [ ] Restore a stash on another branch.
- [ ] Remove one stash safely.
- [ ] Explain why stash is not a permanent backup.

<div align="center">

### Pause one task. Pick it up when you are ready. 📦
**GitVault — Learn Git by understanding and practicing.**

</div>
