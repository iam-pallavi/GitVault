# Git Archive — Visual Guide

## 1. Snapshot to package

~~~text
Git repository
     |
     v
Choose a tree / commit / tag
     |
     v
git archive
     |
     +------------------+
     |                  |
     v                  v
   ZIP file          TAR.GZ file
     |                  |
     +--------+---------+
              |
              v
      Share source snapshot
~~~

The archive contains selected tracked content, not the repository's full commit history.

## 2. Basic commands

~~~bash
git archive --format=zip --output=source.zip HEAD
git archive --format=tar.gz --output=source.tar.gz v1.0.0
git archive --list
~~~

## 3. Add a clean top-level folder

~~~bash
git archive --format=zip \
  --prefix=project-v1.0/ \
  --output=project-v1.0.zip \
  v1.0.0
~~~

~~~text
project-v1.0.zip
|
+-- project-v1.0/
    +-- README.md
    +-- src/
    +-- docs/
~~~

## 4. Export only one path

~~~bash
git archive --format=zip --output=docs.zip HEAD docs/
~~~

Only the tracked content under `docs/` from the selected commit is included.

## 5. Decide what is exported

~~~text
Selected Git tree
      |
      +-- tracked source files ------> included
      |
      +-- untracked local draft -----> not included
      |
      +-- export-ignore path --------> excluded
      |
      +-- Git commit history --------> not included
      |
      +-- submodule contents --------> not expanded as a full child archive
~~~

## 6. Useful export attributes

~~~gitattributes
internal-notes/ export-ignore
VERSION.txt export-subst
~~~

- `export-ignore` leaves matching files out.
- `export-subst` expands supported placeholders during export.

## 7. Safe release workflow

~~~text
Review release contents
          |
          v
Choose exact release tag
          |
          v
Create archive
          |
          v
Inspect ZIP / TAR contents
          |
          v
Share with release notes
~~~

## 8. Safety reminders

- Use a tag or commit ID for a repeatable release.
- Check what the archive contains before sharing.
- Remember that untracked files are not included by default.
- Do not expect Git history inside the archive.
- Check export attributes and submodule requirements.

**Remember:** archive = source snapshot; clone = repository with Git history.
