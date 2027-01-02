# Git Clean — Visual Guide

## 1. What does Git clean target?

~~~text
Working directory
       |
       +--> tracked files --------> keep
       |
       +--> untracked files ------> clean can remove
       |
       +--> ignored files --------> only with -x / -X
~~~

## 2. Always preview first

~~~bash
git status --short --ignored
git clean -n -d
~~~

~~~text
Preview list
    |
    +--> Unexpected file? ---> STOP
    |
    +--> Exactly expected? --> Continue carefully
~~~

## 3. Choose the right mode

| Goal | Preview | Delete |
|---|---|---|
| Untracked files | git clean -n | git clean -f |
| Include directories | git clean -n -d | git clean -f -d |
| Ignored only | git clean -n -X | git clean -f -X |
| Ignored + unignored | git clean -n -x -d | git clean -f -x -d |
| Choose manually | git clean -i | Follow prompts |

## 4. Understand -x and -X

~~~text
Untracked content
      |
      +--> not ignored ------+
      |                      |
      +--> ignored ----------+
                 |
       -x selects both groups
       -X selects ignored only
~~~

## 5. Restrict cleanup to a path

~~~bash
git clean -n -- temp/
git clean -f -d -- temp/
~~~

The pathspec limits the cleanup target. Inspect dry-run output before deleting.

## 6. Practice workflow

~~~text
Create scratch files
       |
       v
git status --short --ignored
       |
       v
git clean -n -d
       |
       v
Review every listed path
       |
       v
git clean -f -d
       |
       v
Check status again
~~~

## 7. Safety reminders

- git clean removes untracked content; it does not undo tracked edits.
- Start with -n (dry run).
- -x includes ignored files; -X selects ignored files only.
- Ignored files may contain local settings or downloads.
- Avoid broad force cleanup in important repositories.
- Files never committed to Git usually cannot be restored by Git.

**Remember:** preview first, then clean only what you intended.
