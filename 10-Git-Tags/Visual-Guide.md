<div align="center">
# Git Tags — Visual Guide
### A tag is a bookmark for an important point in history.
</div>

## 1. Branch and tag behave differently

```text
Commit A ---- Commit B ---- Commit C ---- Commit D
                ^                         ^
                |                         |
             v1.0.0                     main
              tag                       branch
```

A branch normally advances when new commits are made. A tag is intended to keep marking the selected commit.

## 2. Two tag types

| Lightweight | Annotated |
|---|---|
| Simple reference | Separate tag object |
| No tag message metadata | Can include tagger, date, and message |
| Handy personal bookmark | Useful release marker |

## 3. A basic release path

```text
Finish a stable change
        |
        v
Review the commit
        |
        v
Create an annotated tag
        |
        v
Inspect the tag
        |
        v
Push the tag to the remote
        |
        v
Others can find the marked version
```

## 4. Commands at a glance

| Goal | Command |
|---|---|
| Create simple tag | `git tag v1.0.0` |
| Create annotated tag | `git tag -a v1.0.0 -m "Release"` |
| List tags | `git tag` |
| Inspect tag | `git show v1.0.0` |
| Push one tag | `git push origin v1.0.0` |
| Fetch tags | `git fetch origin --tags` |
| Delete local tag | `git tag -d v1.0.0` |

## Remember

**A branch is a moving pointer. A release tag is a bookmark you intend to keep fixed.**
