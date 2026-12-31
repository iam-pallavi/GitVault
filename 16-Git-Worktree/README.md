<div align="center">
<img src="../assets/git-worktree-animated.svg" width="100%" alt="Git worktree folders sharing one repository"/>
# Git Worktree
**Use separate working folders for different branches without creating another clone.**
</div>

---

## 1. What is a worktree?

Normally, one repository folder has one branch checked out at a time. Switching branches changes the files in that folder. A Git worktree lets you attach another working folder to the same repository, so you can work on two branches side by side.

Imagine you are building a search feature when an urgent login fix arrives. You can keep the search work in your current folder and create another folder for the login fix. You do not need to stash or repeatedly switch branches.

A linked worktree is not a separate clone. It shares the repository's object database and common refs, while each worktree has its own checked-out files, HEAD, and index.

## 2. Main and linked worktrees

- **Main worktree:** the original folder created by init or clone.
- **Linked worktree:** an additional folder connected to that repository.
- Each worktree can have a different branch checked out.
- A local branch is normally checked out in only one worktree at a time.

~~~text
One Git repository
       |
       +---- Main folder       -> main branch
       |
       +---- Linked folder     -> bug-fix branch
       |
       +---- Linked folder     -> docs branch
~~~

## 3. List worktrees

Run inside the repository:

~~~bash
git worktree list
git worktree list --porcelain
~~~

The first command gives a readable list of paths, commit IDs, and checked-out branches. The porcelain format is structured and useful for scripts.

## 4. Create a worktree with a new branch

From your main repository folder:

~~~bash
git worktree add -b bug-fix ../project-bug-fix
~~~

- add creates another working folder.
- -b creates a new branch named bug-fix.
- The final argument is the path for the new folder.

Move into it and confirm:

~~~bash
cd ../project-bug-fix
git status
git branch --show-current
~~~

Your original folder remains on its previous branch.

## 5. Use an existing branch

If a branch already exists and is not checked out elsewhere:

~~~bash
git worktree add ../project-docs docs
~~~

Git creates the folder and checks out docs there. If the branch is already active in another worktree, Git normally refuses to check it out again.

## 6. Create a detached worktree

To inspect or test a particular commit without creating a branch:

~~~bash
git worktree add --detach ../test-old-release <commit-id>
~~~

This worktree has detached HEAD. If you make commits and want to keep them, create a branch pointing to the commit before leaving.

## 7. Remove a linked worktree safely

Return to the main folder, inspect the worktree list, then remove the linked folder:

~~~bash
git worktree list
git worktree remove ../project-bug-fix
~~~

Git normally refuses to remove a worktree with uncommitted changes. Review and save important work first. Avoid force unless you fully understand what will be discarded.

Removing a worktree does not automatically delete its branch.

## 8. Lock, unlock, and prune

Lock a worktree when its folder is temporarily unavailable, such as on a disconnected external drive:

~~~bash
git worktree lock --reason "External drive disconnected" ../project-archive
git worktree unlock ../project-archive
~~~

If a worktree folder was deleted manually, stale administrative information may remain. Preview cleanup:

~~~bash
git worktree prune --dry-run
~~~

If the preview is correct, clean stale records:

~~~bash
git worktree prune
~~~

Prune removes stale worktree metadata. It is not a general project-folder deletion command.

## 9. Practical two-task workflow

Suppose your main folder is working on feature/search and you need an urgent fix.

1. Check the current state:

~~~bash
git status
git worktree list
~~~

2. Create a separate folder and branch:

~~~bash
git worktree add -b hotfix/login ../project-hotfix
~~~

3. Work in the new folder:

~~~bash
cd ../project-hotfix
~~~

4. Edit, test, and commit the fix:

~~~bash
git add .
git commit -m "Fix login validation"
~~~

5. Return to the original folder and inspect:

~~~bash
cd ../project
git worktree list
~~~

Your feature work and hotfix work have separate working files but share one repository.

## 10. Hands-on practice

Use a disposable repository, not an important project.

### Step 1 — create a small repository

~~~bash
mkdir worktree-practice
cd worktree-practice
git init
git config user.name "Practice User"
git config user.email "practice@example.com"
echo "Main version" > notes.txt
git add notes.txt
git commit -m "Add first note"
~~~

### Step 2 — create another worktree

~~~bash
git worktree add -b practice-fix ../worktree-practice-fix
~~~

### Step 3 — make a change in the linked folder

~~~bash
cd ../worktree-practice-fix
echo "Fix version" >> notes.txt
git add notes.txt
git commit -m "Add fix note"
~~~

### Step 4 — compare both folders

~~~bash
git worktree list
git log --oneline --all --decorate
~~~

Return to the main folder:

~~~bash
cd ../worktree-practice
git status
git branch --show-current
~~~

### Step 5 — remove the linked worktree

~~~bash
git worktree remove ../worktree-practice-fix
git worktree list
~~~

The practice-fix branch remains unless you separately delete it.

## 11. Common mistakes

- Thinking worktree means another clone. Linked worktrees share one repository.
- Trying to check out one local branch twice. Git normally prevents this.
- Deleting the linked folder manually. Prefer the Git remove command.
- Using force too quickly. Check for uncommitted changes first.
- Forgetting which folder is active. Check pwd, git status, and git worktree list.
- Leaving detached commits without a branch. Give important commits a named reference.
- Running prune without checking. Preview with --dry-run first.

## 12. Interview questions

1. **What is Git worktree?** An additional working directory connected to the same Git repository.
2. **How is it different from clone?** A clone creates another repository copy; linked worktrees share one repository's object database.
3. **How do you list worktrees?** git worktree list.
4. **How do you create a new branch in a worktree?** git worktree add -b branch-name path.
5. **Can one local branch be checked out in two worktrees?** Normally no.
6. **What is a detached worktree?** A worktree checked out at a commit rather than a local branch.
7. **How do you remove a linked worktree?** git worktree remove path.
8. **What does lock do?** Protects worktree administration when its path is unavailable.
9. **What does prune do?** Removes stale administrative records.
10. **Does removing a worktree delete its branch?** Not automatically.

## Memory trick

- add = create another working folder.
- list = see connected folders.
- remove = detach a linked folder safely.
- lock = protect unavailable worktree metadata.
- prune = clean stale records.

## Completion checklist

- [ ] Explain main vs linked worktree.
- [ ] List the repository's worktrees.
- [ ] Create a worktree with a new branch.
- [ ] Make a commit in the linked folder.
- [ ] Remove the linked worktree safely.
- [ ] Explain why worktree is not the same as clone.

<div align="center">

### One repository. Separate work folders. Less branch switching. 🌳
**GitVault — Learn Git by understanding and practicing.**

</div>
