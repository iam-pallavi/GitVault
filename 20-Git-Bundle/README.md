<div align="center">
<img src="../assets/git-bundle-animated.svg" width="100%" alt="Git bundle carrying repository history between offline machines"/>
# Git Bundle
**Move Git commits and references between repositories when a normal network connection is unavailable.**
</div>

---

## 1. What is a Git bundle?

Imagine your laptop cannot connect to GitHub, but you need to hand a teammate the project history. A Git bundle is one portable file containing Git objects and selected references. Another repository can read it with Git commands such as clone or fetch.

Think of it as a delivery package for Git history, rather than just a package of source files.

## 2. Bundle versus ZIP archive

| Git bundle | ZIP from git archive |
|---|---|
| Carries Git objects and selected refs | Carries a source snapshot |
| Can be cloned or fetched by Git | Extracted like an ordinary archive |
| Can preserve reachable commit history | Does not include normal commit history |
| Can be full or incremental | Exports selected tree content |

Use a bundle when the receiver needs Git history. Use an archive when they only need source files.

## 3. Create a full bundle

From inside a repository:

~~~bash
git bundle create project-full.bundle main
~~~

The command creates a file named project-full.bundle containing objects reachable from main. Check that the branch exists first with git branch.

To include local branches and tags:

~~~bash
git bundle create project-all.bundle --branches --tags
~~~

Inspect the result:

~~~bash
git bundle list-heads project-full.bundle
git bundle verify project-full.bundle
~~~

list-heads displays references advertised by the bundle. verify checks its format and whether required prerequisite commits are available in the current repository.

## 4. Clone from a full bundle

A self-contained bundle can be used as the source for a new clone:

~~~bash
git clone project-full.bundle project-copy
cd project-copy
git log --oneline --all --decorate
~~~

The new folder is a Git repository with the history contained in the bundle. A bundle is not a live server and does not receive pushes.

## 5. Fetch from a bundle into an existing repository

From an existing repository, fetch a branch from a bundle:

~~~bash
git fetch ../project-full.bundle main:bundle-main
~~~

This reads the bundle's main ref and writes it to a local branch named bundle-main. The path is relative to the current directory.

Inspect it:

~~~bash
git log --oneline bundle-main
git branch --list
~~~

## 6. Create an incremental bundle

If the receiver already has an earlier commit, you can send only later history. For example, if both repositories have tag v1.0.0:

~~~bash
git bundle create update.bundle v1.0.0..main
~~~

The range means commits reachable from main but not reachable from v1.0.0.

An incremental bundle has prerequisites. The receiver must already have the prerequisite history. Verify before importing:

~~~bash
git bundle verify update.bundle
~~~

If Git reports missing prerequisite commits, the receiver needs the earlier history first. Do not assume an incremental bundle can be cloned into an empty repository.

## 7. Safe offline hand-off

~~~text
SENDER REPOSITORY
      |
      | choose branch / tag / commit range
      v
git bundle create
      |
      v
transfer .bundle file securely
      |
      v
RECEIVER REPOSITORY
      |
      | git bundle verify
      v
check refs with git bundle list-heads
      |
      | clone / fetch from bundle
      v
inspect imported history
~~~

Suggested sender workflow:

~~~bash
git status
git log --oneline --decorate -5
git bundle create handoff.bundle --branches --tags
git bundle verify handoff.bundle
git bundle list-heads handoff.bundle
~~~

Suggested receiver workflow:

~~~bash
git bundle verify ../handoff.bundle
git clone ../handoff.bundle received-project
cd received-project
git log --oneline --all --decorate
~~~

Transfer the bundle through a trusted channel. It may contain private source code and commit metadata.

## 8. Commands at a glance

| Goal | Command |
|---|---|
| Create a bundle | git bundle create file.bundle main |
| Include branches and tags | git bundle create file.bundle --branches --tags |
| Verify | git bundle verify file.bundle |
| List refs | git bundle list-heads file.bundle |
| Clone | git clone file.bundle folder |
| Fetch a branch | git fetch file.bundle main:local-main |
| Incremental bundle | git bundle create update.bundle old-tag..main |

## 9. Hands-on practice

Use a disposable repository, not an important project.

### Step 1 — create a sample repository

~~~bash
mkdir bundle-practice
cd bundle-practice
git init
git config user.name "Practice User"
git config user.email "practice@example.com"
echo "Version one" > notes.txt
git add notes.txt
git commit -m "Add first note"
git switch -c feature
echo "Feature work" >> notes.txt
git add notes.txt
git commit -m "Add feature note"
git switch main
~~~

If your initial branch is master, use master instead of main.

### Step 2 — create and inspect a bundle

~~~bash
git bundle create practice.bundle --branches
git bundle list-heads practice.bundle
git bundle verify practice.bundle
~~~

Confirm that the feature branch is included.

### Step 3 — clone from the bundle

~~~bash
git clone practice.bundle practice-copy
cd practice-copy
git branch -a
git log --oneline --all --decorate
~~~

Confirm that the copied repository contains the commits and branch history.

### Step 4 — create an incremental bundle

Return to the original repository. Create a marker tag, add another commit, and bundle only the new history:

~~~bash
git tag v1-practice
echo "Second update" >> notes.txt
git add notes.txt
git commit -m "Add second update"
git bundle create update.bundle v1-practice..main
~~~

In a receiving clone that already has the marker tag, verify and fetch:

~~~bash
git bundle verify ../bundle-practice/update.bundle
git fetch ../bundle-practice/update.bundle main:offline-update
git log --oneline offline-update
~~~

Adjust the relative path if your folders are arranged differently.

## 10. Common mistakes

| Mistake | Better approach |
|---|---|
| Treating a bundle like a ZIP | Use Git commands to verify, clone, or fetch it. |
| Selecting a branch that does not exist | Check git branch and git tag first. |
| Sending an incremental bundle to an empty repository | Send a self-contained bundle or provide prerequisite history. |
| Skipping verification | Run git bundle verify before importing. |
| Expecting uncommitted changes to be included | Commit first; bundles carry committed Git objects reachable from selected revisions. |
| Expecting to push into a bundle | Bundles are read/fetch sources, not writable push destinations. |
| Sharing a bundle without checking its contents | Treat it like source code; it may expose private history and metadata. |

## 11. Interview questions

1. **What is a Git bundle?** A portable file containing Git objects and refs that Git can read.
2. **When is it useful?** For offline transfer, hand-offs, and certain backup workflows.
3. **How is it different from an archive?** A bundle carries Git history and refs; an archive exports a source snapshot.
4. **How do you verify it?** Run git bundle verify file.bundle.
5. **What does list-heads show?** The refs advertised by the bundle.
6. **Can an incremental bundle work without prerequisite commits?** No; the receiver needs the prerequisite history.
7. **Can you push directly into a bundle?** No. Git can read or fetch from it, but it is not a writable remote.
8. **Does it include uncommitted changes?** No. It includes committed objects reachable from the selected revisions.

## 12. Completion checklist

- [ ] I can explain bundle versus archive.
- [ ] I can create a bundle from a branch.
- [ ] I can include branches and tags.
- [ ] I can verify a bundle and list its refs.
- [ ] I can clone or fetch from a bundle.
- [ ] I understand incremental bundle prerequisites.
- [ ] I know uncommitted changes are not included.
- [ ] I can describe a safe offline hand-off.

---

**Remember:** a Git bundle moves repository history in a portable file. Verify it and understand prerequisites before importing.
