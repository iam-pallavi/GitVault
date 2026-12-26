# Git Internals — Visual Guide

## Four object types

    COMMIT (snapshot + parent link)
        |
        v
      TREE (folder entries)
       /    \
      v      v
    BLOB   SUBTREE
   (data)     |
              v
             BLOB

An annotated tag is another object that can point to a commit or another Git object.

## Inside .git

    .git/
    ├── HEAD       -> current checkout
    ├── objects/   -> blobs, trees, commits, tag objects
    ├── refs/      -> branch and tag references
    ├── index      -> staging area
    ├── config     -> repository settings
    ├── logs/      -> reflogs, when enabled
    └── hooks/     -> optional event scripts

## A branch is a pointer

    HEAD
      |
      v
    refs/heads/main
      |
      v
    Commit C
      |
      v
    Commit B
      |
      v
    Commit A

A new commit moves the current branch reference forward.

## From edit to commit

    Working files
         |
       git add
         v
    Index / staging area
         |
      git commit
         v
    Tree snapshot + Commit object
         |
         v
    Current branch reference moves

## Inspection commands

| Goal | Command |
|---|---|
| Current HEAD reference | cat .git/HEAD |
| Object type | git cat-file -t <id> |
| Object content | git cat-file -p <id> |
| Index entries | git ls-files --stage |
| Branch/tag refs | git show-ref |
| Object format | git rev-parse --show-object-format |
| Storage summary | git count-objects -v |

Remember: Blob = content, Tree = folder entries, Commit = snapshot and history, Annotated tag = named object with metadata.
