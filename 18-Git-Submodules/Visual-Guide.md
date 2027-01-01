# Git Submodules — Visual Guide

## 1. Parent and child repository

~~~text
                 SUPERPROJECT
              (main application)
                       |
             +---------+----------+
             |                    |
         app files             vendor/ui
                                  |
                           CHILD REPOSITORY
                           own commits/branches
                                  |
                           parent stores a
                           commit pointer
~~~

A submodule is not copied into the parent's history as ordinary files. The parent records the child commit it expects.

## 2. What gets recorded?

~~~text
Superproject commit
       |
       +-- .gitmodules
       |      path = vendor/ui
       |      url  = child repository URL
       |
       +-- gitlink
              expected child commit: abc123...
~~~

The child repository keeps its own commit history.

## 3. Add a submodule

~~~bash
git submodule add <repository-url> vendor/ui
git status
git commit -m "Add UI submodule"
~~~

The command clones the child folder and stages the submodule metadata and pointer.

## 4. Clone a project with submodules

~~~text
Clone superproject
        |
        v
Initialize submodule config
        |
        v
Fetch child repository
        |
        v
Checkout recorded child commit
        |
        v
Ready to work
~~~

~~~bash
git clone --recurse-submodules <url>
~~~

Or, after an ordinary clone:

~~~bash
git submodule update --init --recursive
~~~

## 5. Parent pointer update workflow

~~~text
Make change in child repository
             |
             v
       Commit in child
             |
             v
 Publish child commit for others
             |
             v
 Update child checkout in parent
             |
             v
 Review changed gitlink
             |
             v
 Commit pointer in superproject
~~~

## 6. Commands at a glance

| Goal | Command |
|---|---|
| Show submodules | `git submodule status` |
| Add child repo | `git submodule add URL PATH` |
| Initialize + update | `git submodule update --init --recursive` |
| Follow configured remote branch | `git submodule update --remote PATH` |
| Synchronize changed URLs | `git submodule sync --recursive` |
| Show summary | `git submodule summary` |
| Run command in each child | `git submodule foreach 'git status'` |
| Deinitialize local checkout | `git submodule deinit PATH` |
| Remove from parent | `git rm PATH` |

## 7. Safety reminders

- Commit the child repository's new commit where collaborators can access it before publishing the parent pointer.
- Review the pointer change in the superproject.
- Detached HEAD is normal when checking out a pinned commit.
- Do not use force to hide uncommitted child work.
- Deinit is not the same as removing the submodule from the project.

**Remember:** the parent stores a pointer; the child owns its history.
