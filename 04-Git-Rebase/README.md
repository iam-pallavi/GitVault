<div align="center">

<img src="../assets/git-rebase-animated.svg" width="100%" alt="Git rebase visual"/>

# Git Rebase

**Simple meaning: Rebase moves your branch's work on top of the latest work from another branch.**

</div>

---

## 1. First, understand the situation

Imagine you started working on a new feature. You created a branch called `feature`.

While you were working, someone added new changes to `main`.

Now your feature branch is behind `main`. You want to bring those new changes into your feature branch.

One way to do this is **Git Rebase**.

Think of it like this: you wrote two pages in your notebook, but your teacher gave you an updated first page. Rebase is like placing your two pages after the updated page so the story reads in order.

## 2. What does rebase do?

Before rebase:

```text
      C1---C2  feature
     /
A---B---D---E  main
```

- `A` and `B` are older commits.
- You created `C1` and `C2` on your feature branch.
- Meanwhile, `main` got two new commits: `D` and `E`.

Now run:

```bash
git switch feature
git rebase main
```

After rebase:

```text
A---B---D---E---C1'---C2'  feature
             main
```

Git takes your feature changes and applies them again, one by one, after the latest `main` commit.

**Remember:** `C1'` and `C2'` are new commits. Their IDs are different from the old commits.

## 3. Do a rebase step by step

First, check that your work is safe:

```bash
git status
```

If you have unfinished changes, commit them or save them before starting.

Now update your local `main` branch:

```bash
git switch main
git pull --ff-only origin main
```

Move back to your feature branch:

```bash
git switch feature
```

Put your feature work after the latest `main` work:

```bash
git rebase main
```

Finally, look at the history:

```bash
git log --oneline --graph --all
```

That is the basic rebase process.

## 4. Merge and Rebase: what is the difference?

Both commands help bring work from one branch together with another. They do it differently.

| Merge | Rebase |
|---|---|
| Joins the branch histories | Replays your commits on a new starting point |
| Can add a merge commit | Makes new commit IDs for replayed commits |
| Shows where branches came together | Often gives a straight, easy-to-read history |
| Does not rewrite the existing commits | Rewrites the commits being replayed |

**Easy way to remember:**
- Merge = join two roads.
- Rebase = move your road so it starts after the latest road.

Your team may prefer one method. Follow the team's rule.

## 5. What if Git shows a conflict?

A conflict means Git cannot decide which change should stay. You need to choose the correct final content.

Check which file has a problem:

```bash
git status
```

Open that file. You may see something like this:

```text
<<<<<<< HEAD
Text from the latest main branch
=======
Text from the feature commit
>>>>>>> commit-message
```

Edit the file yourself. Keep the correct content and delete the lines with `<<<<<<<`, `=======`, and `>>>>>>>`.

Tell Git that you fixed the file:

```bash
git add path/to/file
git rebase --continue
```

Git will continue applying the remaining commits. If another conflict appears, resolve it in the same way.

### Three commands to remember

| Command | Simple meaning |
|---|---|
| `git rebase --continue` | I fixed the problem. Continue. |
| `git rebase --abort` | Stop the rebase and go back to how things were before it started. |
| `git rebase --skip` | Leave out the commit Git is trying to apply. Use only if you really want to leave out its changes. |

## 6. What is Interactive Rebase?

Normal rebase moves your commits. **Interactive rebase** also lets you clean up your commits.

For example, maybe you made three commits:
- Add profile page
- Fix profile page spelling
- Fix profile page spacing

You may want these to appear as one clean commit instead of three small commits.

Run:

```bash
git rebase -i HEAD~3
```

Git opens a list of your last three commits. You can choose what to do with each one.

| Word | What it means |
|---|---|
| `pick` | Keep this commit |
| `reword` | Keep the changes, but change the message |
| `edit` | Pause so you can change the commit |
| `squash` | Join this commit with the one above it |
| `fixup` | Join it with the one above it and ignore its message |
| `drop` | Remove this commit from the new history |

Example: join the second commit into the first:

```text
pick   a1b2c3d Add profile page
squash d4e5f6a Fix profile spelling
pick   123abcd Fix profile spacing
```

Save and close the editor, then follow Git's instructions.

**Practice this only in a test repository first.** Changing or dropping commits can remove work from the history.

## 7. Important safety rule

Avoid rebasing commits that you have already shared with other people.

Why? Rebase creates new commit IDs. Your teammates may still have the old commits, which can make everyone's history confusing.

A simple rule:
- Your own local feature branch: rebase can be useful.
- A branch that your team is already using: talk to the team before rewriting its history.
- Never use `git push --force` just to make an error disappear. If your team has approved rewriting your own remote branch, understand the situation and use `--force-with-lease` carefully.

## 8. Try it yourself

Make a small practice repository. These commands create a simple example:

```bash
mkdir rebase-practice
cd rebase-practice
git init
git branch -M main

# Make the first commit
echo "Project started" > notes.txt
git add notes.txt
git commit -m "Start project"

# Create a feature branch and add work
git switch -c feature
echo "Feature work" >> notes.txt
git add notes.txt
git commit -m "Add feature work"

# Add another commit to main
git switch main
echo "Main branch update" >> notes.txt
git add notes.txt
git commit -m "Update main notes"

# Rebase feature on main
git switch feature
git rebase main

# See the commit history
git log --oneline --graph --all
```

Look at the final history. Your feature commit should now come after the latest `main` commit.

### Small tasks to practise
1. Create two commits on `feature`, then rebase it on `main`.
2. Use `git rebase -i HEAD~2` and try `squash`.
3. Change one commit message using `reword`.
4. Try resolving a conflict in this practice repository.
5. Start a rebase and cancel it with `git rebase --abort`.

## 9. Interview questions

Try answering these in your own words:

1. What is Git Rebase?
2. Why do developers use rebase?
3. What is the main difference between merge and rebase?
4. Does rebase change commit IDs?
5. What is a rebase conflict?
6. How do you continue after fixing a conflict?
7. What does `git rebase --abort` do?
8. What is interactive rebase?
9. What does `squash` mean?
10. Why should we be careful when rebasing a shared branch?

## 10. Check what you learned

- [ ] I can explain rebase without reading the notes.
- [ ] I can move my feature branch on top of main.
- [ ] I know why commit IDs change.
- [ ] I can fix a conflict and continue.
- [ ] I know how to cancel a rebase.
- [ ] I can explain `pick`, `squash`, and `reword`.
- [ ] I know why shared branches need extra care.

## Quick recap

**Rebase means replaying your branch's commits after the latest commit of another branch.** It can make the history easier to read, but it changes commit IDs. Practise on your own test branch before using it in shared work.

---

## Helpful references
- [Git official documentation — rebase](https://git-scm.com/docs/git-rebase)
- [GitHub Docs — About Git rebase](https://docs.github.com/en/get-started/using-git/about-git-rebase)
