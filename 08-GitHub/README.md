<div align="center">
<img src="../assets/git-github-animated.svg" width="100%" alt="GitHub collaboration workflow"/>
# GitHub
**Understand how GitHub helps people share projects, discuss work, and review changes together.**
</div>

---

## 1. Git and GitHub are different

Git is a version-control tool. It records project changes as commits and lets you work with branches on your computer. GitHub is an online platform that hosts Git repositories and adds collaboration features.

| Git | GitHub |
|---|---|
| Version-control tool | Online hosting and collaboration platform |
| Records commits and branches | Adds Issues, Pull Requests, reviews, and project pages |
| Can work locally without internet | Online features need a network connection |

**Remember:** Git records the history; GitHub helps people share and collaborate around that history.

## 2. What is a repository?

A repository is a project space containing files and their revision history. It can be public or private.

- Public repositories can be viewed by anyone, subject to platform rules.
- Private repositories are visible only to people with access.
- The owner controls repository settings and permissions.
- Collaborators are people who have been granted access to work in it.

A repository may contain code, documentation, images, examples, and other project files.

## 3. Your GitHub profile

Your profile is your developer page. It can help another developer or recruiter understand what you actually build and learn.

A useful profile can include:
- A short and honest bio.
- A few pinned repositories showing real work.
- A profile README, created in a public repository whose name exactly matches your username.
- Links you intentionally choose to share.

Keep it truthful. A small finished project with clear notes is better than claiming work you have not completed.

## 4. The repository README

A README is the front page of a repository. GitHub commonly displays the root README.md on the repository home page.

A helpful README answers:
1. What is this project?
2. Why does it exist?
3. What does it contain?
4. How can someone use or practice it?
5. Where can the reader find more details?

Markdown basics:

| Markdown | Result |
|---|---|
| # Project name | Main heading |
| ## Section | Section heading |
| **important** | Bold text |
| - item | Bullet list |
| [Notes](folder/README.md) | Link to another file |

Keep headings clear, links working, and instructions tested.

## 5. Issues: keep track of work

An Issue is a discussion item for reporting a bug, suggesting an improvement, asking a question, or tracking a task.

Example:
- **Title:** Add a beginner exercise for branches
- **Description:** Explain what is missing and the expected result.
- **Labels:** Use labels such as documentation or enhancement if the project uses them.
- **Assignee:** A person responsible for following up, when appropriate.

An Issue is not a commit. It helps people discuss and organize work.

## 6. Pull Requests: propose a change

A Pull Request (PR) is a proposal to merge changes from one branch into another. It gives others a place to inspect the work, ask questions, and review it before it becomes part of the target branch.

A common flow:
1. Create a branch for one focused change.
2. Edit files and make meaningful commits.
3. Push the branch to a repository where you have permission.
4. Open a PR and explain why the change is useful.
5. Review the Files changed tab and respond to comments.
6. Update the branch if reviewers request changes.
7. Merge when project rules and checks are satisfied.

A PR is a conversation around a proposed change, not just a button that combines code.

## 7. Forks: contribute without write access

A fork is your own GitHub copy of another repository. It lets you experiment without directly changing the original project.

Typical open-source contribution:
1. Open the original repository.
2. Select Fork to create a copy under your account.
3. Create a branch in your fork and work there.
4. Commit and push your changes to your fork.
5. Open a PR from your branch to the original repository.
6. Discuss feedback with maintainers.

A fork is a GitHub-side copy, not the same as a local branch. The original project is often called the upstream repository.

## 8. Review a pull request carefully

When reviewing someone else's PR:
- Read the description first: what problem is being solved?
- Check the changed files, not only the summary.
- Look for unrelated edits, missing documentation, or accidental secrets.
- Leave comments that explain the concern and suggest an improvement.
- Ask questions when the intent is unclear.
- Approve only when you are comfortable with the change and project rules allow it.

Be respectful and specific. Review the work, not the person.

## 9. GitHub collaboration flow

~~~text
Issue / task
     |
     v
Create a branch or fork
     |
     v
Edit files and make commits
     |
     v
Open a Pull Request
     |
     v
Review + discussion + checks
     |
     v
Update if needed
     |
     v
Merge into the target branch
~~~

The command-line details for connecting local and online repositories are covered separately in 09-Git-Remote.

## 10. Hands-on practice

### Practice A — make a repository easy to understand
1. Open a practice repository you own.
2. Read its root README as if you were a visitor.
3. Add a short project description, contents list, and links to important folders.
4. Preview the Markdown on GitHub.
5. Click every link to check that it works.

### Practice B — create an Issue
1. Open the repository's Issues tab.
2. Create an Issue describing one small documentation improvement.
3. Write a clear title and explain the expected result.
4. Add a label if the repository uses labels.
5. Close the Issue after completing the task, if appropriate.

### Practice C — understand a pull request
1. Use a practice repository where you have permission.
2. Create a small branch and make a one-line documentation improvement.
3. Open a pull request.
4. Read the Conversation, Commits, and Files changed tabs.
5. Add a helpful description and review the diff before merging.

### Practice D — explore a fork
1. Find a public project that welcomes contributions.
2. Read its contribution instructions before making changes.
3. Fork it only if you intend to experiment or contribute.
4. Compare the fork with the original repository.
5. Do not open a PR containing unrelated or unrequested changes.

## 11. Common mistakes

- **Calling GitHub Git:** Git is the version-control tool; GitHub is a hosting and collaboration platform.
- **Writing an empty README:** visitors need to know what the project does and where to start.
- **Opening a PR without context:** explain the problem, the change, and how it was checked.
- **Using Issues for every tiny conversation:** keep each Issue focused on a task, bug, or proposal.
- **Forking when you already have team write access:** a branch in the shared repository may be simpler; follow the team's workflow.
- **Assuming a PR is automatically accepted:** maintainers may request changes or close it.
- **Reviewing only the PR title:** inspect the changed files and actual diff.
- **Uploading secrets:** never commit passwords, tokens, private keys, or personal data.

## 12. Interview questions

1. **What is GitHub?** An online platform for hosting Git repositories and collaborating on projects.
2. **How is Git different from GitHub?** Git tracks versions; GitHub hosts repositories and adds collaboration features.
3. **What is a repository?** A project space containing files and their revision history.
4. **What is a README?** A project introduction and guide, commonly written in Markdown.
5. **What is an Issue?** A place to report a bug, suggest an improvement, ask a question, or track work.
6. **What is a pull request?** A proposal to merge changes from one branch into another, with review and discussion.
7. **What is a fork?** A GitHub copy of another repository under a different account or organization.
8. **When would you fork a repository?** When you want to work independently or contribute without direct write access.
9. **What should a good PR description contain?** The purpose, summary of changes, related Issue, and checks performed.
10. **What is code review?** A careful review of proposed changes to improve correctness, clarity, and maintainability.
11. **Can an Issue itself change code?** No. It tracks discussion or work; code changes are made and committed separately.
12. **Why should a README be clear?** It helps visitors understand the project and find the right starting point.

## Memory trick

- **Git** = records project history.
- **GitHub** = hosts projects and supports collaboration.
- **README** = explains the project.
- **Issue** = tracks a task or problem.
- **Pull Request** = proposes a change for review.
- **Fork** = your GitHub copy of another repository.

## Completion checklist

- [ ] Explain Git vs GitHub.
- [ ] Identify public and private repositories.
- [ ] Write a useful README in Markdown.
- [ ] Explain Issues and pull requests.
- [ ] Explain when to use a fork.
- [ ] Review the changed files in a PR.
- [ ] Describe the collaboration flow.

<div align="center">
### Make your work understandable. Collaborate with care. 🚀
**GitVault — Learn Git by understanding and practicing.**
</div>