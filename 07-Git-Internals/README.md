<div align="center">
<img src="../assets/git-internals-animated.svg" width="100%" alt="Git objects and references"/>
# Git Internals
**Understand what Git stores behind the commands you use every day.**
</div>

## 1. What is the .git folder?
When you run git init, Git creates a hidden .git folder. It contains repository history and management data. Your project files are what you edit; .git is where Git keeps the information needed to track versions.

    ls -la

PowerShell:

    Get-ChildItem -Force

## 2. Important entries

| Entry | Meaning |
|---|---|
| HEAD | Identifies the current checkout |
| objects/ | Stores blobs, trees, commits, annotated tag objects |
| refs/ | Named references such as branches and tags |
| index | Staging-area information |
| config | Repository-specific settings |
| logs/ | Reflogs recording reference movements, when enabled |
| hooks/ | Optional scripts triggered by Git events |

The exact layout varies. Let Git manage these files; do not edit them directly.

## 3. Four main Git object types

**Blob — file content.** A blob stores file content, not its name or folder location. Two files with identical content can share a blob.

**Tree — folder snapshot.** A tree records names, file modes, and references to blobs or other trees.

**Commit — saved snapshot.** A commit points to a root tree and records author, committer, message, and parent commit(s). A first commit has no parent; a merge commit can have multiple parents.

**Annotated tag — release marker.** An annotated tag is a Git object that can point to another object, commonly a commit. It can include a tagger, date, message, and optional signature. A lightweight tag is only a reference, not a separate tag object.

## 4. How objects connect

    Commit
       |
       v
    Root Tree
      /    \
    Blob   src Tree
              |
              v
             Blob

Blobs hold file data. Trees connect names and folders to objects. A commit points to the root tree and parent history.

## 5. What is an object ID?
Git identifies objects using a hash of their type, size, and content. Many repositories use SHA-1; Git also supports SHA-256.

    git rev-parse --show-object-format
    echo "Hello Git" | git hash-object --stdin

The second command calculates an ID without storing it. Add -w to write the object:

    echo "Hello Git" | git hash-object -w --stdin

## 6. Create a practice repository

    mkdir internals-practice
    cd internals-practice
    git init
    echo "Learning Git objects" > note.txt
    git add note.txt
    git commit -m "Add a note"

See the blob ID recorded in the index:

    git ls-files -s

Copy the object ID and inspect it:

    git cat-file -t <object-id>
    git cat-file -p <object-id>

The type should be blob; the second command prints the content.

## 7. Inspect a tree and commit

    git rev-parse HEAD^{tree}
    git cat-file -t <tree-id>
    git cat-file -p <tree-id>
    git cat-file -p HEAD

A commit's output includes its tree, author, committer, optional parent line(s), and message.

## 8. Understand HEAD and branches
A branch is a movable reference to a commit, not a separate project copy. In a normal checkout, HEAD usually refers to the current branch. In detached-HEAD state it can point directly to a commit.

    cat .git/HEAD
    git show-ref

PowerShell:

    Get-Content .git/HEAD

## 9. What happens when you commit?
1. You edit files in the working directory.
2. git add updates the index with content selected for the next snapshot.
3. git commit creates tree objects for the snapshot as needed.
4. Git creates a commit object pointing to the root tree and parent commit(s).
5. The current branch reference moves to the new commit.

## 10. What is the index?
The index is the staging area. It records content selected for the next commit.

    git ls-files --stage

A normal resolved file usually has stage 0. During a merge conflict, higher-stage entries can represent the different versions involved.

- Working tree = files being edited.
- Index = selected content for the next commit.
- HEAD = current committed snapshot.

## 11. Inspect storage

    git count-objects -v
    git rev-list --objects --all
    git cat-file -p <object-id>

Git may store objects as loose objects and later group/compress them into pack files under .git/objects/pack/. Git manages this storage. Do not manually delete or edit object files. You may encounter git gc for repository maintenance; practice only in a disposable repository.

## 12. Hands-on practice
**Practice A — calculate a blob ID**

    echo "One small Git experiment" | git hash-object --stdin

Run it twice with exactly the same content. The ID should match within the same object format.

**Practice B — write and inspect a blob**

    echo "One small Git experiment" | git hash-object -w --stdin
    git cat-file -t <object-id>
    git cat-file -p <object-id>

**Practice C — inspect your commit**

    git cat-file -p HEAD
    git rev-parse HEAD^{tree}

Find the tree line and parent line, if one exists.

**Practice D — follow HEAD**

    cat .git/HEAD
    git show-ref
    git log --oneline --decorate

On PowerShell, use Get-Content .git/HEAD.

## 13. Common mistakes
- **Blob stores a file name:** no, blob stores content. Tree stores names and connections.
- **Branch is a project copy:** no, it is a movable reference to a commit.
- **Every commit is a full independent copy:** Git can reuse identical objects.
- **HEAD always contains a branch name:** detached HEAD can point directly to a commit.
- **All object IDs are SHA-1:** check with git rev-parse --show-object-format.
- **Index means committed:** no, index is only the staging area.
- **Editing .git manually is harmless:** it can corrupt repository data. Use Git commands.

## 14. Interview questions
1. **What is .git?** Repository data: objects, references, index, settings, and logs.
2. **Name four object types.** Blob, tree, commit, annotated tag.
3. **What does a blob store?** File content, not its path or name.
4. **What does a tree store?** Folder entries, names, modes, and object references.
5. **What does a commit contain?** Root tree reference, author/committer, message, and parent(s).
6. **Lightweight vs annotated tag?** A lightweight tag is a reference; annotated tag is a separate object with metadata.
7. **What is HEAD?** It identifies the current checkout, usually by referring to a branch.
8. **Is a branch a copy?** No, it is a movable reference to a commit.
9. **What is the index?** Staging area for the next commit.
10. **How do you inspect an object?** git cat-file -t and git cat-file -p.
11. **What does git hash-object do?** Calculates an ID; -w stores the object.
12. **What are pack files?** Compressed groups of Git objects.

## Memory trick
- Blob = content.
- Tree = folder entries.
- Commit = snapshot and history link.
- Annotated tag = named object with metadata.
- Branch = movable commit pointer.
- HEAD = current checkout.
- Index = next commit selection.

## Completion checklist
- [ ] Find the .git folder.
- [ ] Name the four Git object types.
- [ ] Explain how tree and commit connect.
- [ ] Inspect an object using git cat-file.
- [ ] Explain HEAD, branch, and index.
- [ ] Avoid editing internal storage manually.
