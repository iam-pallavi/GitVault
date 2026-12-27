<div align="center">
# GitHub — Visual Guide
### From a task to a reviewed change
</div>

## 1. Git and GitHub

~~~text
Git
Local version history
(commits, branches, merges)
        |
        | can be hosted on
        v
GitHub
Online repository + collaboration
(issues, pull requests, reviews)
~~~

Git is the version-control tool. GitHub is a platform that hosts Git repositories and adds collaboration features.

## 2. Main collaboration pieces

~~~text
Repository
  |
  +-- README  -> explains the project
  |
  +-- Issues  -> records bugs, ideas, and tasks
  |
  +-- Branch / Fork -> safe place to prepare work
                         |
                         v
                    Pull Request
                         |
                  Review + discussion
                         |
                         v
                       Merge
~~~

## 3. Branch or fork?

| Situation | Common choice |
|---|---|
| You have write access to the shared repository | Create a branch |
| You do not have write access | Fork the repository |
| You are contributing to an open-source project | Often fork and open a PR |

Follow the repository's contribution instructions; teams can choose different workflows.

## 4. Pull request review path

~~~text
Create branch / fork
        |
Make a focused change
        |
Commit the work
        |
Open a Pull Request
        |
Read Files changed
        |
Review comments + checks
        |
Make requested updates
        |
Merge when approved and ready
~~~

## 5. What to check before merging

- Does the change solve the stated problem?
- Are the edits limited to the intended files?
- Is the README or documentation still correct?
- Are review comments resolved?
- Have required checks passed?
- Does the project allow the proposed merge?

## Remember

**Issue = work to discuss. Pull Request = change to review. Fork = independent GitHub copy.**