<div align="center">
<img src="../assets/git-archive-animated.svg" width="100%" alt="Git archive packaging a selected commit into a release archive"/>
# Git Archive
**Package a chosen Git version into a clean ZIP or TAR file without copying your whole working folder.**
</div>

---

## 1. What is git archive?

Suppose you want to send someone the source code for version 1.2 of your project. You may not want to send your entire repository, local settings, or uncommitted experiments.

`git archive` creates an archive from a selected Git tree, such as a commit or tag. It can produce formats such as ZIP and TAR. The archive contains the tracked content selected from that Git version, not your complete Git history.

Think of it like packing the contents of a chosen snapshot into a delivery box.

## 2. Create an archive from the current commit

Create a ZIP of the current commit:

~~~bash
git archive --format=zip --output=project.zip HEAD
~~~

- `git archive` builds the archive.
- `--format=zip` selects ZIP format.
- `--output=project.zip` writes the result to that file.
- `HEAD` means the commit currently checked out.

You can also let Git infer the format from the output filename:

~~~bash
git archive --output=project.zip HEAD
~~~

For a TAR.GZ archive:

~~~bash
git archive --format=tar.gz --output=project.tar.gz HEAD
~~~

## 3. Archive a particular tag or commit

If you have tagged a release, use the tag name:

~~~bash
git archive --format=zip --output=project-v1.0.zip v1.0.0
~~~

Or use a commit ID:

~~~bash
git archive --output=source-snapshot.zip <commit-id>
~~~

This is useful when you need to reproduce exactly the source snapshot represented by that tag or commit.

## 4. Add a top-level folder with --prefix

Without a prefix, files are placed directly at the archive root. A prefix creates a containing folder:

~~~bash
git archive --format=zip --prefix=project-v1.0/ --output=project-v1.0.zip v1.0.0
~~~

When extracted, files appear under `project-v1.0/` instead of being scattered directly into the destination.

The prefix is added to paths in the archive; it does not rename files in your repository.

## 5. Archive only one folder

You can limit the archive to a path inside the selected tree:

~~~bash
git archive --format=zip --output=docs.zip HEAD docs/
~~~

This packages only the tracked files under `docs/` from the selected commit.

You can combine a path with a prefix:

~~~bash
git archive --format=zip --prefix=project-docs/ --output=docs.zip HEAD docs/
~~~

The path must exist in the selected tree. Remember that untracked files are not automatically included.

## 6. List supported formats

Ask Git which archive formats are available in your installation:

~~~bash
git archive --list
~~~

Common formats include `tar`, `zip`, `tar.gz`, and `tgz`, depending on the Git build and configuration.

## 7. What is included and what is not?

By default, `git archive` uses files from the selected Git tree. This means:

- tracked files at that commit can be included;
- untracked local files are not included just because they exist in your folder;
- the archive does not contain the repository's full commit history or normal `.git` directory;
- files excluded by the `export-ignore` attribute are omitted;
- submodule contents are not automatically expanded into a complete nested source archive by the parent archive.

If you need special release files, review the tree and attributes before creating the archive.

## 8. Control exported files with .gitattributes

A repository can mark files or directories with `export-ignore` so they are left out of `git archive`.

Example `.gitattributes`:

~~~gitattributes
internal-notes/ export-ignore
*.local export-ignore
~~~

This is useful when the repository contains internal-only notes or local templates that should not be part of a source release.

The attribute is part of the selected tree. If you change it, commit the change before creating the archive from that commit. Git also supports `--worktree-attributes` to use the working-tree attributes file, but use that option intentionally because the archive may then reflect uncommitted attribute changes.

## 9. Substitute placeholders with export-subst

The `export-subst` attribute allows selected placeholders in a file to be expanded when Git creates an archive.

For example, a tracked `VERSION.txt` can contain:

~~~text
Release commit: $Format:%H$
~~~

Add this attribute:

~~~gitattributes
VERSION.txt export-subst
~~~

When archiving a commit, Git substitutes the placeholder with information from that commit. This can place a commit identifier in a release file without manually editing the file for every release.

## 10. Hands-on practice

Use a practice repository with a few tracked files.

### Step 1 — create a sample project

~~~bash
mkdir archive-practice
cd archive-practice
git init
mkdir docs src
echo "App source" > src/app.txt
echo "User guide" > docs/guide.txt
echo "Draft notes" > local-draft.txt
git add src docs
git commit -m "Add source and documentation"
~~~

Notice that `local-draft.txt` was not staged, so it is not part of the commit.

### Step 2 — create a ZIP

~~~bash
git archive --format=zip --output=practice.zip HEAD
~~~

Inspect the archive using your operating system's archive viewer. It should contain the committed source and docs, but not the untracked draft file.

### Step 3 — archive only documentation

~~~bash
git archive --format=zip --prefix=practice-docs/ --output=docs-only.zip HEAD docs/
~~~

Open the ZIP and confirm that the documentation is inside the prefixed folder.

### Step 4 — create a release tag and archive it

~~~bash
git tag -a v1.0.0 -m "Practice release 1.0.0"
git archive --format=tar.gz --prefix=archive-practice-v1.0.0/ --output=release.tar.gz v1.0.0
~~~

The archive is based on the tagged commit. The tag is not moved when later commits are made.

### Step 5 — compare with a later snapshot

Make and commit another file, then create a second archive from `HEAD`. Compare the contents to understand that each archive represents the selected snapshot.

## 11. Common mistakes

| Mistake | Better approach |
|---|---|
| Expecting untracked files to appear | Stage and commit the file, or use a different packaging tool if you need untracked content. |
| Expecting full Git history in ZIP | `git archive` packages a tree snapshot, not a clone. |
| Archiving the wrong version | Use an explicit tag or commit ID and verify it first. |
| Forgetting a prefix | Use `--prefix=folder-name/` for a tidy extraction layout. |
| Assuming submodule files are included | Handle submodule contents separately and document the expected child revision. |
| Accidentally exporting internal files | Review `export-ignore` attributes and inspect the generated archive. |
| Using a changing branch name for a repeatable release | Prefer a release tag or full commit ID. |

## 12. Interview questions

1. **What does `git archive` do?**  
   It creates a ZIP, TAR, or other supported archive from a selected Git tree.

2. **Does a Git archive include the full commit history?**  
   No. It contains a source snapshot, not the repository history.

3. **What is the purpose of `--prefix`?**  
   It adds a top-level path before archived file paths.

4. **Can you archive only one directory?**  
   Yes. Provide the directory path after the selected tree-ish.

5. **Are untracked files included by default?**  
   No. The archive is built from tracked content in the selected tree.

6. **What does `export-ignore` do?**  
   It excludes matching paths from the archive.

7. **What does `export-subst` do?**  
   It expands supported placeholders in marked files while creating the archive.

8. **Why archive a tag rather than the current branch name?**  
   A release tag identifies a specific version, while a branch can move as new commits are added.

## 13. Completion checklist

- [ ] I can explain the difference between an archive and a clone.
- [ ] I can create ZIP and TAR.GZ archives.
- [ ] I can archive a specific tag or commit.
- [ ] I can add a top-level folder with `--prefix`.
- [ ] I can export only one directory.
- [ ] I understand why untracked files and Git history are not included.
- [ ] I can use `export-ignore` and `export-subst`.
- [ ] I can inspect an archive before sharing it.

---

**Remember:** `git archive` packages a chosen snapshot of tracked project content; it is not a replacement for cloning a repository.
