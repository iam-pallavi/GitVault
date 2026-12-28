<div align="center">
# Git Stash — Visual Guide
### Temporarily put unfinished changes aside.
</div>

## 1. The basic idea

```text
Working directory has unfinished edits
                 |
                 | git stash push
                 v
          Stash entry saved
                 |
                 v
       Working tree becomes clean
                 |
                 | switch task / branch
                 v
        Return when ready
                 |
          apply or pop
                 |
                 v
        Continue your edits
```

Stash is a temporary shelf, not a permanent project-history commit.

## 2. Apply versus pop

| Command | Restores changes | Keeps stash entry |
|---|---|---|
| `git stash apply` | Yes | Yes |
| `git stash pop` | Yes | No, after successful application |

Choose apply when you want to verify the restored work before removing the saved entry.

## 3. What gets included?

| Command | Included |
|---|---|
| `git stash` | Tracked changes |
| `git stash push -u` | Tracked + untracked changes |
| `git stash push -a` | Tracked + untracked + ignored files |

Use `-a` with care; ignored files may contain generated data or local configuration.

## 4. Useful commands

| Goal | Command |
|---|---|
| Save with message | `git stash push -m "WIP"` |
| List entries | `git stash list` |
| Inspect patch | `git stash show -p` |
| Restore and keep | `git stash apply` |
| Restore and remove | `git stash pop` |
| New branch from stash | `git stash branch <name>` |
| Remove one entry | `git stash drop` |
| Remove all entries | `git stash clear` |

## 5. A safe mini-workflow

```text
Check git status
      |
Save with a clear stash message
      |
Confirm working tree is clean
      |
Switch task and finish it
      |
Return to the right branch
      |
Apply the intended stash
      |
Review files and resolve conflicts
      |
Commit when the work is ready
```

## Remember

**Stash pauses unfinished work. A commit records a meaningful point in project history.**
