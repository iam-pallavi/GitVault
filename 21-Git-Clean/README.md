<div align="center">
<img src="../assets/git-clean-animated.svg" width="100%" alt="Git clean previewing and removing untracked files safely"/>
# Git Clean
**Safely remove untracked files and folders from your working directory.**
</div>

---

## 1. What does git clean do?

Imagine you tested a feature and created temporary files, generated folders, or scratch notes. You no longer need them, but Git does not track them. git clean removes untracked files from the working tree. It can also remove ignored files when you explicitly ask it to.

This command is powerful because removed untracked files are not normally recoverable through Git. Start with a preview every time.

## 2. Tracked, untracked, and ignored files

| File state | Example | Does normal git clean remove it? |
|---|---|---|
| Tracked and unchanged | src/app.py | No |
| Tracked and modified | Edited src/app.py | No |
| Untracked | New scratch.txt | Yes, after force is confirmed |
| Ignored | build/ matched by .gitignore | No, unless -x or -X is used |

Check status:

~~~bash
git status --short --ignored
~~~

Typical short-status markers:
- M file — tracked file modified in the working tree.
- ?? file — untracked file.
- Ignored files are normally hidden from ordinary status output.

## 3. Preview before deleting

The safest first command is:

~~~bash
git clean -n
~~~

-n means dry run. Git lists what it would remove without deleting anything.

To include untracked directories in the preview:

~~~bash
git clean -n -d
~~~

Read the output carefully. If the listed files are not exactly what you expect, stop.

## 4. Remove untracked files

After reviewing the dry-run output:

~~~bash
git clean -f
~~~

-f means force. Git normally requires it before deleting untracked content. This does not remove tracked modifications.

To include untracked directories:

~~~bash
git clean -f -d
~~~

A safe habit is to run the matching preview immediately before the force command:

~~~bash
git clean -n -d
git clean -f -d
~~~

## 5. Remove only ignored files

Uppercase -X selects ignored files only:

~~~bash
git clean -n -X
git clean -f -X
~~~

To include ignored directories:

~~~bash
git clean -n -d -X
git clean -f -d -X
~~~

Example: if build/ and *.log are in .gitignore, -X can remove those ignored outputs while keeping an unignored notes.txt.

## 6. Remove all untracked files, including ignored files

Lowercase -x tells Git not to use standard ignore rules:

~~~bash
git clean -n -d -x
~~~

Only after checking the full list, the destructive version is:

~~~bash
git clean -f -d -x
~~~

This can remove local build output, downloaded dependencies, environment files, or other ignored files. Do not run it casually in a project you care about.

## 7. Clean only a chosen path

You can restrict the operation to a path:

~~~bash
git clean -n -- temp/
git clean -f -d -- temp/
~~~

The first command previews matching untracked content under temp/. The second removes it. The -- separator makes it clear that the following value is a pathspec.

## 8. Use interactive mode

~~~bash
git clean -i
~~~

Interactive mode offers choices such as:
- clean the listed items;
- filter by pattern;
- select items by number;
- ask about each item;
- quit without cleaning.

This is useful when several untracked items exist and you want to choose carefully.

## 9. Exclude a pattern from cleaning

Add an exclusion pattern with -e:

~~~bash
git clean -n -d -e important-local.txt
~~~

You can use more than one exclusion:

~~~bash
git clean -n -d -e important-local.txt -e personal-notes/
~~~

Review the preview to confirm that files you want to keep are not listed.

## 10. Important flags

| Flag | Meaning |
|---|---|
| -n | Preview only; do not delete |
| -f | Confirm deletion is intended |
| -d | Include untracked directories |
| -i | Interactive cleanup |
| -x | Include ignored files too |
| -X | Remove only ignored files |
| -e pattern | Exclude a pattern |
| -q | Quiet output |

## 11. Hands-on practice

Use a disposable repository. The deletion commands below are scoped to this practice folder.

### Step 1 — create a practice repository

~~~bash
mkdir clean-practice
cd clean-practice
git init
git config user.name "Practice User"
git config user.email "practice@example.com"
echo "Keep this tracked file" > keep.txt
echo "build/" > .gitignore
git add keep.txt .gitignore
git commit -m "Create practice files"
~~~

### Step 2 — create untracked and ignored content

~~~bash
echo "temporary note" > scratch.txt
mkdir temp
echo "temporary output" > temp/output.txt
mkdir build
echo "generated file" > build/result.txt
git status --short --ignored
~~~

scratch.txt and temp/ are untracked. build/ is ignored because of .gitignore.

### Step 3 — preview ordinary untracked content

~~~bash
git clean -n -d
~~~

Confirm that the preview lists untracked items and does not list ignored build/.

### Step 4 — remove only untracked content

~~~bash
git clean -f -d
git status --short --ignored
~~~

Confirm scratch.txt and temp/ are gone, while build/ remains.

### Step 5 — preview ignored-only cleanup

~~~bash
git clean -n -d -X
~~~

If the preview lists only ignored build output, remove it:

~~~bash
git clean -f -d -X
~~~

### Step 6 — verify tracked files remain

~~~bash
git status
ls
~~~

Your committed keep.txt and .gitignore should still exist.

## 12. Common mistakes

| Mistake | Better approach |
|---|---|
| Running git clean -f without preview | Run git clean -n first and read every path. |
| Thinking it restores modified tracked files | It does not; use the appropriate restore workflow for tracked files. |
| Confusing -x and -X | -x includes ignored and unignored untracked files; -X targets ignored files only. |
| Forgetting -d for untracked folders | Use -n -d to preview directories. |
| Assuming ignored files are safe to delete | Ignored files may contain local settings or useful downloads. |
| Using -f -d -x in a real project without checking | Preview first; avoid broad destructive cleanup unless intended. |
| Expecting Git to recover cleaned untracked files | Git cannot restore files it never tracked or committed. |

## 13. Interview questions

1. **What does git clean remove?** Untracked files from the working tree, and optionally untracked directories or ignored files.
2. **Why use git clean -n first?** It previews deletion without removing anything.
3. **What does -f mean?** Force; Git normally requires it before deleting untracked content.
4. **Difference between -x and -X?** -x includes ignored files too; -X targets ignored files only.
5. **What does -d do?** Includes untracked directories when no pathspec is given.
6. **Does git clean remove modified tracked files?** No. It is for untracked content.
7. **How can you clean interactively?** Run git clean -i.
8. **Can Git restore an untracked file removed by clean?** Usually not, because Git had no tracked snapshot of it.

## 14. Completion checklist

- [ ] I can identify tracked, untracked, and ignored files.
- [ ] I preview cleanup with git clean -n.
- [ ] I understand when -d is needed.
- [ ] I can explain -x versus -X.
- [ ] I can clean a specific path.
- [ ] I know how interactive mode works.
- [ ] I understand untracked files may be unrecoverable after deletion.
- [ ] I use dry-run output before every destructive cleanup.

---

**Remember:** preview first, delete second. git clean is for untracked content, not for undoing edits to tracked files.
