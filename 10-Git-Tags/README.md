<div align="center">
<img src="../assets/git-tags-animated.svg" width="100%" alt="Git tags marking important project versions"/>
# Git Tags
**Mark important commits so you can find releases and milestones easily.**
</div>

---

## 1. What is a Git tag?

A tag is a name that points to a specific Git object, usually a commit. Think of it like putting a bookmark on a finished version of your project.

Branches normally move forward when you create commits. A tag is usually kept at the same point, which makes it useful for marking versions such as `v1.0.0` or `v2.1.0`.

Example: after finishing the first stable version of a small website, you can tag that commit as `v1.0.0`.

## 2. Lightweight and annotated tags

| Type | What it stores | Good for |
|---|---|---|
| Lightweight | A simple reference to an object | A quick personal bookmark |
| Annotated | A tag object with tagger, date, message, and optional signature | Public releases and milestones |

For a release, an annotated tag is usually the better choice.

## 3. Create a lightweight tag

Tag the current commit:

```bash
git tag v1.0.0
```

Tag a particular commit:

```bash
git log --oneline
git tag v0.9.0 <commit-id>
```

The commit ID must identify a commit you want to mark.

## 4. Create an annotated tag

```bash
git tag -a v1.0.0 -m "First stable release"
```

- `-a` creates an annotated tag.
- The name `v1.0.0` is the label.
- `-m` supplies the tag message.

To annotate an older commit, add its ID after the tag name.

## 5. List and inspect tags

```bash
git tag
git show v1.0.0
git tag -n
```

- `git tag` lists tag names.
- `git show` displays the tagged object and related commit details.
- `git tag -n` displays tag names with their messages.

List tags matching a pattern:

```bash
git tag -l "v1.*"
```

## 6. Move or delete a tag carefully

Git does not normally move an existing tag when you create it again. If a local tag name is wrong, delete and recreate it only after checking which commit should be marked.

```bash
git tag -d v1.0.0
git tag -a v1.0.0 <correct-commit-id> -m "First stable release"
```

This deletes the local tag reference. It does not delete the commit.

Avoid changing a published release tag casually. Other people may already rely on it.

## 7. Share tags with a remote

Push one tag:

```bash
git push origin v1.0.0
```

Push all local tags:

```bash
git push origin --tags
```

Fetch tags from a remote:

```bash
git fetch origin --tags
```

A normal push of a branch does not necessarily publish every local tag. Publish the release tag intentionally.

## 8. Delete a remote tag

If a published tag must be removed and the team agrees:

```bash
git push origin --delete v1.0.0
```

This removes the tag reference from that remote. It does not erase the commit itself. Coordinate before deleting tags used by other people or release systems.

## 9. Understand version numbers

A common version style is `MAJOR.MINOR.PATCH`:

- **MAJOR** — a change that is not backward-compatible.
- **MINOR** — a new feature that remains backward-compatible.
- **PATCH** — a backward-compatible bug fix.

For example, `v2.3.1` can mean major version 2, minor version 3, patch version 1. A project may follow a different policy, so read its release instructions.

## 10. Hands-on practice

Use a temporary repository so experiments do not affect important work.

### Practice A — create two commits

```bash
mkdir tag-practice
cd tag-practice
git init
echo "Version one" > notes.txt
git add notes.txt
git commit -m "Add first version"
echo "Small improvement" >> notes.txt
git add notes.txt
git commit -m "Improve notes"
git log --oneline
```

### Practice B — mark a release

```bash
git tag -a v1.0.0 -m "First practice release"
git tag
git show v1.0.0
```

Confirm that the tag points to the intended commit.

### Practice C — tag an earlier commit

```bash
git log --oneline
git tag v0.1.0 <first-commit-id>
git show v0.1.0
```

Replace the placeholder with the actual first commit ID shown by your log.

### Practice D — share tags

In a repository where you have permission and a configured remote:

```bash
git push origin v1.0.0
git fetch origin --tags
```

Check the tags page on the hosting platform if available.

## 11. Common mistakes

- **Thinking a tag moves like a branch:** tags are intended to mark a fixed point.
- **Confusing lightweight and annotated tags:** annotated tags contain extra release metadata.
- **Assuming a branch push sends every tag:** push the required tag explicitly.
- **Tagging the wrong commit:** inspect `git log` and `git show` before publishing.
- **Replacing a published tag without telling the team:** other users may have fetched the old tag.
- **Thinking deleting a tag deletes its commit:** it removes the reference, not the commit object.
- **Using a release number without a project rule:** agree on version naming first.

## 12. Interview questions

1. **What is a Git tag?** A named reference to a Git object, usually a commit.
2. **Why are tags useful?** They mark important versions, releases, and milestones.
3. **What is a lightweight tag?** A simple reference to an object.
4. **What is an annotated tag?** A tag object containing metadata such as tagger, date, and message.
5. **Which tag type is commonly used for releases?** Annotated tags.
6. **How do you create an annotated tag?** `git tag -a v1.0.0 -m "Release message"`.
7. **How do you list tags?** `git tag`.
8. **How do you inspect a tag?** `git show <tag-name>`.
9. **How do you push one tag?** `git push origin <tag-name>`.
10. **How do you push all tags?** `git push origin --tags`.
11. **Does deleting a tag delete its commit?** No.
12. **What does MAJOR.MINOR.PATCH represent?** Breaking changes, compatible features, and compatible fixes.

## Memory trick

- **Tag** = bookmark a version.
- **Lightweight** = simple pointer.
- **Annotated** = pointer plus release details.
- **Push tag** = publish the bookmark.
- **Delete tag** = remove the label, not the commit.

## Completion checklist

- [ ] Explain why tags are used.
- [ ] Create lightweight and annotated tags.
- [ ] Tag an older commit.
- [ ] List and inspect tags.
- [ ] Push and fetch tags.
- [ ] Explain why published tags should not be changed casually.

<div align="center">

### Mark the milestone. Keep the history clear. 🏷️
**GitVault — Learn Git by understanding and practicing.**

</div>
