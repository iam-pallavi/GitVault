# Git Bundle — Visual Guide

## 1. What travels inside a bundle?

~~~text
Selected branch / tag refs
          |
          v
Reachable Git objects
(commits, trees, blobs)
          |
          v
     .bundle file
          |
          v
Another Git repository
~~~

A bundle can carry committed history. It does not carry uncommitted working-tree edits or the staging area.

## 2. Bundle or archive?

~~~text
Need source files only? ------> git archive
Need Git history and refs? ---> git bundle
~~~

| Archive | Bundle |
|---|---|
| Source snapshot | Git objects + selected refs |
| No full commit history | Can preserve reachable history |
| Extract with archive tools | Read with Git |

## 3. Full bundle workflow

~~~bash
git bundle create project.bundle --branches --tags
git bundle verify project.bundle
git bundle list-heads project.bundle
git clone project.bundle project-copy
~~~

~~~text
Sender repo -> Create bundle -> Transfer file
                                  |
                                  v
Receiver repo -> Verify -> Clone / fetch -> Inspect history
~~~

## 4. Incremental bundle

~~~text
Receiver already has v1.0
          |
Sender has newer commits
          |
          v
git bundle create update.bundle v1.0..main
          |
          v
Receiver verifies prerequisite
          |
          v
Fetch newer history
~~~

If the receiver does not have the prerequisite commit, the incremental bundle cannot be applied there yet.

## 5. Commands at a glance

| Goal | Command |
|---|---|
| Create | git bundle create file.bundle main |
| Branches + tags | git bundle create file.bundle --branches --tags |
| Verify | git bundle verify file.bundle |
| List refs | git bundle list-heads file.bundle |
| Clone | git clone file.bundle folder |
| Fetch | git fetch file.bundle main:local-main |

## 6. Safety reminders

- Verify before importing.
- Check which refs were included.
- Incremental bundles require prerequisite commits.
- Uncommitted work is not packaged.
- A bundle is not a writable push remote.
- Protect bundle files like source code.

**Remember:** bundle = portable Git history, not just a folder of files.
