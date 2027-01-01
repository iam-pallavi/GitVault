<div align="center">
<img src="../assets/git-submodules-animated.svg" width="100%" alt="A superproject connecting to a separately versioned submodule"/>
# Git Submodules
**Keep another Git repository inside your project while preserving its independent history.**
</div>

---

## 1. What is a submodule?

Imagine your application uses a shared UI library that is maintained in another repository. You want that library available inside your project, but you do not want to copy all its files and history into your repository.

A **Git submodule** is a repository embedded inside another Git repository. The outer repository is called the **superproject**. The submodule keeps its own commits and branches.

The superproject records a specific commit of the submodule. It does not automatically follow the newest commit whenever someone changes the submodule repository.

## 2. How Git records a submodule

When a submodule is added, Git normally creates or updates:

- **.gitmodules** — stores the submodule path and its repository URL.
- **gitlink entry** — records the exact submodule commit expected by the superproject.
- **Submodule working folder** — contains the checked-out files of the child repository.

A simplified view:

~~~text
Superproject: shop-app
|
+-- app/
+-- docs/
+-- shared-ui/  ----------------> separate Git repository
|                                its own commits and branches
+-- .gitmodules                  URL + path information
|
+-- recorded gitlink             exact child commit expected
~~~

The submodule commit is pinned. Updating the submodule repository alone does not update the commit recorded by the superproject.

## 3. Add a submodule

Use a repository URL that you can access. This example uses a placeholder URL:

~~~bash
git submodule add https://github.com/example/shared-ui.git vendor/shared-ui
~~~

What happens:

1. Git clones the child repository into `vendor/shared-ui`.
2. Git writes its path and URL to `.gitmodules`.
3. Git stages the submodule reference and `.gitmodules` change.

Inspect the result:

~~~bash
git status
git diff --cached
cat .gitmodules
git submodule status
~~~

Commit the addition in the superproject:

~~~bash
git commit -m "Add shared UI submodule"
~~~

The superproject commit records which child commit it expects.

## 4. Clone a project that contains submodules

A normal clone may create the superproject folder without checking out the submodule contents. To clone and initialize submodules in one step:

~~~bash
git clone --recurse-submodules <superproject-url>
~~~

If you already cloned it, initialize and download the recorded child commits:

~~~bash
git submodule update --init --recursive
~~~

- `--init` sets up submodule configuration for the current clone.
- `update` checks out the commit recorded by the superproject.
- `--recursive` also handles submodules inside submodules.

The checked-out submodule may show a **detached HEAD**. This is expected: the superproject pins a commit, not necessarily a child branch.

## 5. Update a submodule deliberately

First, see what the superproject expects:

~~~bash
git submodule status
~~~

To update the submodule working folder to the commit recorded by the current superproject:

~~~bash
git submodule update --init --recursive
~~~

To intentionally move a submodule to a newer commit from its configured remote branch:

~~~bash
git submodule update --remote vendor/shared-ui
~~~

Review the result in the superproject:

~~~bash
git status
git diff --submodule
~~~

If the submodule moved, the superproject now has a changed gitlink. Stage and commit that pointer update:

~~~bash
git add vendor/shared-ui
git commit -m "Update shared UI submodule"
~~~

Do not confuse updating the child folder with recording that update in the parent. The parent needs its own commit.

## 6. Work on the submodule itself

If you need to modify the child project, enter its folder and create or switch to a branch:

~~~bash
cd vendor/shared-ui
git switch -c fix/button-spacing
~~~

Make changes, test, and commit inside the submodule:

~~~bash
git add .
git commit -m "Fix button spacing"
~~~

Publish the child commit to a remote that collaborators can access, following that repository's normal contribution process. Then return to the superproject:

~~~bash
cd ../..
git status
git diff --submodule
~~~

The superproject sees that the child commit changed. Stage and commit the new pointer only after the child commit is available to collaborators.

## 7. Useful inspection and maintenance commands

~~~bash
git submodule
git submodule status --recursive
git submodule summary
git config --file .gitmodules --list
git submodule foreach --recursive 'git status --short'
~~~

- `git submodule` / `status` shows recorded and checked-out child commits.
- `summary` helps review submodule changes.
- `foreach` runs a command inside each initialized submodule.
- `--recursive` includes nested submodules.

If a submodule URL changes in `.gitmodules`, sync the local configuration:

~~~bash
git submodule sync --recursive
git submodule update --init --recursive
~~~

## 8. Deinitialize versus remove

These actions are not the same.

**Deinitialize** removes the local submodule working folder and unregisters its local configuration, but leaves the superproject's tracked submodule entry and `.gitmodules` record:

~~~bash
git submodule deinit vendor/shared-ui
~~~

To remove a submodule from the project itself, use Git's removal workflow and commit the result:

~~~bash
git rm vendor/shared-ui
git commit -m "Remove shared UI submodule"
~~~

Review changes before committing. Avoid force options unless you understand what local modifications could be discarded.

## 9. Hands-on practice

Use two disposable repositories or repositories you own. Do not experiment inside an important project.

### Step 1 — make a tiny child repository

~~~bash
mkdir child-library
cd child-library
git init
git config user.name "Practice User"
git config user.email "practice@example.com"
echo "Shared helper v1" > helper.txt
git add helper.txt
git commit -m "Add helper"
~~~

Publish this child repository to a remote you control if you want to practice the clone workflow with another folder or machine.

### Step 2 — add it to a separate superproject

From a different folder, initialize a parent repository and add the child repository URL:

~~~bash
mkdir parent-app
cd parent-app
git init
git submodule add <child-repository-url> vendor/child-library
git status
cat .gitmodules
git commit -m "Add child library"
~~~

### Step 3 — test a fresh clone

~~~bash
cd ..
git clone --recurse-submodules <parent-repository-url> parent-copy
cd parent-copy
git submodule status
~~~

Confirm that the child folder contains the expected files.

### Step 4 — change the child pointer

Create and publish a new commit in the child repository. In the parent clone, update the child to the new commit using the agreed workflow, then inspect and commit the changed submodule pointer.

### Step 5 — practice deinitializing

~~~bash
git submodule deinit vendor/child-library
git submodule status
git submodule update --init vendor/child-library
~~~

Confirm that the child working folder can be initialized again.

## 10. Common mistakes

| Mistake | Better approach |
|---|---|
| Cloning the parent and assuming child files are present | Use `git clone --recurse-submodules` or `git submodule update --init --recursive`. |
| Thinking a submodule follows the latest branch automatically | The parent records a specific child commit. |
| Forgetting to commit the changed gitlink | Stage the submodule path in the superproject and commit the pointer update. |
| Editing a child while on detached HEAD | Create or switch to a branch before making child commits. |
| Changing a URL only in local config | Update `.gitmodules`, then run `git submodule sync`. |
| Removing a folder manually | Use `git submodule deinit` or the proper `git rm` removal workflow. |
| Using a private child URL collaborators cannot access | Confirm every collaborator has permission and a usable URL. |

## 11. Interview questions

1. **What is a Git submodule?**  
   A separate Git repository embedded inside another repository, with its own history.

2. **What is a superproject?**  
   The outer repository that records the submodule path and expected commit.

3. **What is stored in `.gitmodules`?**  
   Configuration such as each submodule's name, path, and URL.

4. **Does a superproject store all submodule commits?**  
   No. It records a gitlink pointing to the expected commit in the child repository.

5. **Why can a submodule show detached HEAD?**  
   The parent checks out a specific commit, which may not be the tip of a local branch.

6. **What is the difference between `update` and `update --remote`?**  
   Normal update checks out the commit recorded by the parent; `--remote` checks for a newer commit from the configured remote-tracking branch.

7. **How do you initialize nested submodules?**  
   `git submodule update --init --recursive`.

8. **What is the difference between deinit and removing a submodule?**  
   Deinit removes the local checkout/configuration; removal changes the superproject's tracked contents and should be committed.

## 12. Completion checklist

- [ ] I can explain submodule versus ordinary folder.
- [ ] I understand the superproject, `.gitmodules`, and gitlink.
- [ ] I can add a submodule and inspect its status.
- [ ] I can clone and initialize nested submodules.
- [ ] I understand why the child may be on detached HEAD.
- [ ] I can update a child commit and record the pointer in the parent.
- [ ] I can distinguish deinit from removal.
- [ ] I can explain the risks of private or inaccessible submodule URLs.

---

**Remember:** a submodule is a separately versioned repository, and the parent project records exactly which commit it expects.
