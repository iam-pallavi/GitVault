# Git Blame — Visual Guide

## 1. What blame annotates

    File: calculator.txt

    Line 1  price = 100
            └─ commit A · author · date

    Line 2  quantity = 3
            └─ commit B · author · date

    Line 3  total = price * quantity
            └─ commit A · author · date

Blame normally points to the commit that last changed each line in the selected file history.

## 2. Investigation workflow

    Find a line you want to understand
                  |
                  v
       git blame -L start,end file
                  |
                  v
           Copy the commit ID
                  |
                  v
            git show <commit>
                  |
                  v
        Read context with git log

## 3. Useful commands

| Need | Command |
|---|---|
| Annotate a file | git blame file |
| Limit line range | git blame -L 10,20 file |
| Follow a rename | git blame --follow file |
| Inspect a past revision | git blame <commit> -- file |
| Read the commit patch | git show <commit> |
| List file history | git log --oneline -- file |

## 4. Keep the meaning clear

- Blame is a history tool, not a judgment about a person.
- It identifies the commit that last changed a line in the traced history.
- Read the commit message and patch before drawing conclusions.
- Formatting-only commits can be hidden with an ignore-revision option when appropriate.

**Remember:** blame finds the line's last change; show and log provide the surrounding story.
