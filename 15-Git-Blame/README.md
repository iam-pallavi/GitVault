<div align="center">
<img src="../assets/git-blame-animated.svg" width="100%" alt="Git blame connecting file lines to commits"/>
# Git Blame
**Find the commit and author information associated with each line of a file.**
</div>

---

## 1. What does git blame do?

When you wonder, “When was this line last changed, and which commit changed it?”, git blame can help. It annotates lines with commit information such as the commit ID, author, date, and line content.

Think of a team project where a calculation changed. Blame helps locate the commit so you can read its context. It is a history investigation tool, not a way to decide who is at fault.

## 2. Basic command

    git blame path/to/file

Use a real path relative to the repository root. Git prints an annotation for each line.

Limit the output to a section:

    git blame -L 10,25 path/to/file

This shows lines 10 through 25.

## 3. Read the output

Illustrative example:

    a1b2c3d (Pallavi 2026-12-20 10:15:00 +0530 10) total = price * quantity
    e4f5a6b (Asha    2026-12-21 11:30:00 +0530 11) print(total)

Each row commonly includes a commit identifier, author, timestamp, line number, and line content. Formatting can vary by Git version and options.

The annotation normally identifies the commit that last changed the line in the selected file history. It does not necessarily identify who designed the feature or explain the reason for the change.

## 4. Focus on a line range or function

    git blame -L 40,65 src/calculator.py
    git blame -L :calculate_total src/calculator.py

The function form works when Git can identify the function boundary using the language's diff patterns.

## 5. Follow a file through renames

    git blame --follow path/to/file

This asks Git to follow a file across a rename. Rename detection has limits, especially if a file was heavily rewritten or split.

## 6. Inspect an older version

    git blame <commit-id> -- path/to/file
    git blame -L 10,25 <commit-id> -- path/to/file

Provide a revision before the path to annotate the file as it existed at that point.

## 7. Find the full story behind a line

Blame points to a commit. It does not replace reading that commit:

    git show <commit-id>
    git show --stat <commit-id>
    git log --oneline -- path/to/file

Use blame to find a commit, show to inspect its patch, and log to understand the file's surrounding history.

## 8. Ignore formatting-only commits

A formatting or whitespace-only change can make many lines appear to have a recent author. You can ignore a selected revision:

    git blame --ignore-rev <commit-id> path/to/file

For repeated use, create a text file with one ignored commit ID per line:

    git blame --ignore-revs-file .git-blame-ignore-revs path/to/file

This file is a project convention, not a magic file automatically applied in every situation. Team members need to pass the option or configure Git to use it. Ignore only genuinely mechanical commits.

## 9. Blame vs log vs show

| Command | Main question |
|---|---|
| git blame file | Which commit last changed each line? |
| git log -- file | Which commits changed this file? |
| git show hash | What did one commit change? |
| git diff | How do two file states differ? |

Blame is line-oriented. Log is commit-oriented. Show inspects a selected object or commit.

## 10. Hands-on practice

Use a disposable repository.

### Step 1 — create and commit a file

    mkdir blame-practice
    cd blame-practice
    git init
    git config user.name "Practice User"
    git config user.email "practice@example.com"
    printf "price = 100\nquantity = 2\ntotal = price * quantity\nprint(total)\n" > calculator.txt
    git add calculator.txt
    git commit -m "Add simple calculation"

### Step 2 — change one line

Edit calculator.txt and change quantity = 2 to quantity = 3, then:

    git add calculator.txt
    git commit -m "Update quantity"

### Step 3 — run blame

    git blame calculator.txt
    git blame -L 1,4 calculator.txt

Identify which commit is shown beside the changed line.

### Step 4 — inspect that commit

    git show <commit-id>
    git log --oneline -- calculator.txt

Write down what changed and why the commit message matters.

## 11. Common mistakes

- Treating blame as a fault-finding tool. It shows history metadata, not intent.
- Assuming the listed author wrote the whole feature. It identifies the commit that last changed a line in the traced history.
- Using an invalid file path. Run inside the repository and use a real relative path.
- Reading every line when only a few matter. Use -L to narrow output.
- Forgetting rename history. Try --follow, while remembering rename detection has limits.
- Stopping after finding a commit. Use git show and git log for context.
- Ignoring meaningful commits. Ignore only mechanical changes such as formatting.

## 12. Interview questions

1. What is git blame? It annotates file lines with commit and author information associated with their last change.
2. How do you run it? git blame path/to/file.
3. How do you inspect lines 5–15? git blame -L 5,15 file.
4. How do you follow a renamed file? Use --follow.
5. Does blame explain why a line changed? No; inspect the commit with git show.
6. Blame vs log? Blame is line-focused; log lists commits affecting a history or file.
7. Can blame inspect an older revision? Yes, provide a commit before the path.
8. What is ignore-rev useful for? Hiding selected mechanical commits from line attribution.
9. Does blame prove who designed a feature? No.
10. How do you investigate a suspicious line? Use blame, then show, then log for context.

## Memory trick

- blame = who last changed this line?
- log = which commits changed this file?
- show = what did that commit do?

## Completion checklist

- [ ] Run blame on a file.
- [ ] Read the author, date, commit, and line columns.
- [ ] Limit output with -L.
- [ ] Inspect the identified commit with git show.
- [ ] Explain why blame is not a fault-finding tool.

<div align="center">

### Follow the line. Find the change. Understand the context. 🔎
**GitVault — Learn Git by understanding and practicing.**

</div>
