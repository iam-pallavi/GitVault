<div align="center">
<img src="../assets/git-log-animated.svg" width="100%" alt="Git commit history timeline"/>
# Git Log
**Explore your project's commit history and understand how work changed over time.**
</div>

---

## 1. What does git log show?

Every commit is a saved point in a project's history. `git log` reads those saved points, newest first. Think of it as a project diary: each entry has an ID, author, date, and message.

You already met the short form in Git Basics. This topic focuses on filtering and understanding history when a repository has many commits.

```bash
git log
git log --oneline
```

The first command gives details. The second shows a compact line for each commit.

## 2. Read the commit graph

A plain list can hide how branches connect. Use:

```bash
git log --oneline --graph --decorate --all
```

- `--graph` draws branch and merge lines.
- `--decorate` shows names such as branches and tags beside commits.
- `--all` includes commits reachable from all local refs.

Example:

```text
* a91bc20 (HEAD -> main) Update home page
| * 3e8f110 (feature/search) Add search
|/
* 7c2d001 Add project setup
* 1a0b9f2 Initial commit
```

The lines show that the feature branch and main share an earlier commit.

## 3. Limit the number of commits

```bash
git log -5 --oneline
git log main --oneline
```

The first command shows the latest five commits. The second inspects the history reachable from main.

## 4. Search by author or message

```bash
git log --author="Pallavi" --oneline
git log --grep="login" --oneline
git log --grep="login" -i --oneline
```

- `--author` filters by author information.
- `--grep` searches commit messages.
- `-i` makes message matching case-insensitive.

These filters help when you remember who worked on something or a word used in the commit message.

## 5. Search history for a file

```bash
git log --oneline -- README.md
git log --follow --oneline -- path/to/file
```

The `--` separates revision options from the path. `--follow` can trace one file through renames.

## 6. See the actual changes in commits

```bash
git show <commit-id>
git log -p -3
git log --stat -3
```

- `git show` displays a commit and its patch.
- `-p` shows patches for history entries.
- `--stat` summarizes changed files and line counts.

A patch is useful when a commit message does not explain what changed.

## 7. Filter by time

```bash
git log --since="1 week ago" --oneline
git log --since="2026-12-01" --until="2026-12-29" --oneline
```

Use a clear date format when you need a precise range.

## 8. Compare two points in history

```bash
git log main..feature/search --oneline
```

This lists commits reachable from feature/search that are not reachable from main. It filters commits; it does not display changed lines. Use `git diff main...feature/search` when you want a file-content comparison.

## 9. Useful output formats

```bash
git log --pretty=format:"%h %s"
git log --pretty=format:"%h | %an | %ad | %s" --date=short
```

| Placeholder | Meaning |
|---|---|
| `%h` | Short commit ID |
| `%H` | Full commit ID |
| `%s` | Commit subject |
| `%an` | Author name |
| `%ad` | Author date |

## 10. Hands-on practice

Use a disposable repository.

### Step 1 — create a few commits

```bash
mkdir log-practice
cd log-practice
git init
echo "First note" > notes.txt
git add notes.txt
git commit -m "Add first note"
echo "Second line" >> notes.txt
git add notes.txt
git commit -m "Expand notes"
mkdir docs
echo "A small guide" > docs/guide.md
git add docs/guide.md
git commit -m "Add guide"
```

### Step 2 — inspect the history

```bash
git log
git log --oneline
git log --oneline --graph --decorate --all
```

### Step 3 — ask history questions

```bash
git log -2 --oneline
git log --oneline -- notes.txt
git log --grep="guide" --oneline
git log --stat -2
```

Write down which commit added the guide and which commits changed notes.txt.

### Step 4 — inspect one commit

Copy a real ID from your log:

```bash
git show <commit-id>
```

Replace the placeholder with an ID from your own repository.

## 11. Common mistakes

- **Expecting log to show uncommitted edits:** it shows recorded commits. Use `git status` and `git diff` for current edits.
- **Forgetting `--all`:** commits reachable only from other local branches may not appear in the current branch's log.
- **Confusing `main..feature` with a file diff:** this filters commits; it does not display changed lines.
- **Using a guessed commit ID:** copy the real ID from your log.
- **Thinking a short hash is the full ID:** `%h` is abbreviated; `%H` is the full ID.
- **Searching the wrong file path:** use a path relative to the repository root and include `--`.

## 12. Interview questions

1. **What is `git log`?** It displays commit history reachable from the selected revision.
2. **How do you show one-line history?** `git log --oneline`.
3. **How do you show a branch graph?** `git log --oneline --graph --decorate --all`.
4. **How do you limit output to five commits?** `git log -5`.
5. **How do you find commits by author?** `git log --author="name"`.
6. **How do you search commit messages?** `git log --grep="word"`.
7. **How do you see commits that changed one file?** `git log -- path/to/file`.
8. **What does `--follow` do?** It follows one file's history across renames.
9. **How do you see a commit patch?** `git show <commit-id>`.
10. **What does `main..feature` mean in log?** Commits reachable from feature but not main.
11. **Does `git log` show uncommitted changes?** No.
12. **How do you include all local branches in the graph?** Add `--all`.

## Memory trick

- **log** = read the project diary.
- **--oneline** = compact entries.
- **--graph --all** = see branch paths.
- **--grep** = search commit messages.
- **-- path** = follow one file.
- **show** = inspect one commit.

## Completion checklist

- [ ] Read detailed and one-line history.
- [ ] Display a graph with all local branches.
- [ ] Filter history by author and message.
- [ ] Find commits that changed one file.
- [ ] Inspect a commit patch.
- [ ] Explain why log does not show uncommitted work.

<div align="center">

### Read the history. Understand the journey. 📜
**GitVault — Learn Git by understanding and practicing.**

</div>
