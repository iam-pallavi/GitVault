<div align="center">
<img src="../assets/git-cherry-pick-animated.svg" width="100%" alt="A selected commit being applied to another Git branch"/>
# Git Cherry-Pick
**Bring one chosen commit onto your current branch without merging the whole source branch.**
</div>

---

## 1. What is cherry-pick?

Imagine two branches. One contains several unfinished changes, but one small bug fix is ready and needed on another branch. Merging the whole branch may bring changes you do not want yet.

`git cherry-pick` applies the change introduced by a selected commit to your current branch and records it as a new commit.

It does not move the original commit from its branch. The new commit normally has a different ID because it has a different parent.

## 2. Understand the picture

```text
main:       A ── B ── C
                   \
feature:            D ── E ── F

Need only E on main:
main:       A ── B ── C ── E'
                   (new commit)
```

The apostrophe means a new commit containing the selected change. The original E remains on the feature branch.

## 3. Pick one commit

First inspect the history and copy the commit ID:

```bash
git log --oneline --all --graph
```

Switch to the branch that should receive the change:

```bash
git switch main
```

Apply the chosen commit:

```bash
git cherry-pick <commit-id>
```

Replace the placeholder with a real commit ID. Git applies that commit's change to the current branch and, if successful, creates a new commit.

## 4. Pick more than one commit

To apply a list of specific commits, provide their IDs:

```bash
git cherry-pick <commit-A> <commit-B>
```

Git applies them in the order supplied. Choose the order carefully because later commits may depend on earlier changes.

To apply a continuous range, use:

```bash
git cherry-pick <oldest>^..<newest>
```

The caret includes the oldest commit in the range. Check the range before running it.

## 5. Apply changes without committing immediately

Sometimes you want the changes in your working tree to review or combine them before creating a commit.

```bash
git cherry-pick --no-commit <commit-id>
```

This applies the change and stages it without creating the usual cherry-pick commit. Review with `git status` and `git diff --staged`. You can then make your own commit.

## 6. What if there is a conflict?

A conflict can happen when the target branch has changed the same lines or when the selected change depends on earlier work.

1. Read Git's message.
2. Check which files conflict:

```bash
git status
```

3. Open the conflicted files. Decide the correct combined content and remove conflict markers.
4. Stage each resolved file:

```bash
git add <resolved-file>
```

5. Continue:

```bash
git cherry-pick --continue
```

If you decide not to apply the commit, cancel the operation:

```bash
git cherry-pick --abort
```

Do not use `--continue` until all conflicts are resolved and staged.

## 7. Skip a commit

When cherry-picking a sequence, a selected commit may become empty because its change is already present. Git may ask what to do.

If Git reports an empty cherry-pick and you intentionally want to move past it:

```bash
git cherry-pick --skip
```

Read the status carefully first. Do not skip a commit just to hide an unresolved conflict.

## 8. Check the result

```bash
git status
git log --oneline --decorate -5
git show HEAD
```

Compare the new commit with the original:

```bash
git show <original-commit-id>
git show <new-commit-id>
```

The IDs and parent information differ, even when the patch is equivalent.

## 9. Cherry-pick vs merge vs rebase

| Command | Main idea | Typical result |
|---|---|---|
| `git cherry-pick` | Apply selected commit(s) | New commit(s) on current branch |
| `git merge` | Integrate another branch's history | Merge commit or fast-forward |
| `git rebase` | Replay commits on a new base | Rewritten commits with new IDs |

Use cherry-pick for a specific change, not as a replacement for a clear branch integration strategy.

## 10. Hands-on practice

Use a disposable repository. Do not experiment on an important project.

### Step 1 — create main history

```bash
mkdir cherry-pick-practice
cd cherry-pick-practice
git init
echo "Project start" > notes.txt
git add notes.txt
git commit -m "Start project"
```

### Step 2 — create a feature branch with two changes

```bash
git switch -c feature-notes
echo "Feature introduction" >> notes.txt
git add notes.txt
git commit -m "Add feature introduction"
echo "Small bug fix" >> notes.txt
git add notes.txt
git commit -m "Add small bug fix"
git log --oneline
```

Copy the ID for `Add small bug fix`.

### Step 3 — return to main and pick the fix

```bash
git switch main
git cherry-pick <bug-fix-commit-id>
```

Replace the placeholder with the ID you copied.

### Step 4 — verify both histories

```bash
git log --oneline --graph --all
git show HEAD
git status
```

You should see a new commit on main, while the original feature branch still contains its original commits.

### Step 5 — optional conflict practice

In a second disposable repository, make different edits to the same line on two branches. Cherry-pick one branch's commit onto the other and observe the conflict. Resolve it, stage the file, then continue.

## 11. Common mistakes

- **Running cherry-pick on the wrong branch:** check `git branch --show-current` before starting.
- **Copying the wrong commit ID:** use `git log --oneline --all` and inspect with `git show`.
- **Expecting the original commit to move:** cherry-pick creates a new commit; the source commit stays where it was.
- **Cherry-picking dependent commits separately:** a change may need earlier commits. Check its context first.
- **Ignoring conflicts:** resolve files, stage them, then continue.
- **Using cherry-pick for every integration:** repeated cherry-picks can create confusing history. Merge or rebase may be better for a whole branch.
- **Forgetting the target branch:** cherry-pick applies to the current branch.
- **Cherry-picking shared commits without coordination:** communicate to avoid duplicate changes or confusing history.

## 12. Interview questions

1. **What is cherry-pick?** It applies the change from selected commit(s) onto the current branch.
2. **Does it move the original commit?** No, it creates a new commit on the target branch.
3. **How do you cherry-pick one commit?** `git cherry-pick <commit-id>`.
4. **How do you pick multiple commits?** Supply their IDs in the desired order.
5. **How do you apply a range?** `git cherry-pick <oldest>^..<newest>`.
6. **How do you apply changes without creating a commit?** Use `--no-commit`.
7. **How do you continue after resolving conflicts?** Stage resolved files and run `git cherry-pick --continue`.
8. **How do you cancel a cherry-pick?** `git cherry-pick --abort`.
9. **How do you skip a commit in a sequence?** `git cherry-pick --skip`, when appropriate.
10. **Why does the new commit have a different ID?** It is a newly created commit with a different parent/history context.
11. **Cherry-pick vs merge?** Cherry-pick selects changes; merge integrates branch history.
12. **When is cherry-pick useful?** When a specific fix is needed elsewhere without bringing every source-branch commit.

## Memory trick

- **Find** the commit.
- **Switch** to the destination branch.
- **Pick** the commit.
- **Resolve** conflicts if needed.
- **Continue** or **abort**.
- **Verify** the new history.

## Completion checklist

- [ ] Find a commit using the graph.
- [ ] Cherry-pick one commit onto another branch.
- [ ] Explain why the new commit ID differs.
- [ ] Apply changes with `--no-commit`.
- [ ] Resolve a conflict and continue.
- [ ] Explain cherry-pick vs merge vs rebase.

<div align="center">

### Pick the change you need — not the whole branch. 🍒
**GitVault — Learn Git by understanding and practicing.**

</div>
