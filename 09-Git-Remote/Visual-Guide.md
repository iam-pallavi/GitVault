<div align="center">
# Git Remote — Visual Guide
### Understand how local and remote repositories exchange commits.
</div>

## 1. Two repositories

~~~text
Your computer                         GitHub
+----------------------+              +----------------------+
| Local repository     |              | Remote repository    |
| main                 |              | main                 |
| feature-notes        |              | feature-notes        |
| commits + files      |              | shared commits       |
+----------------------+              +----------------------+
             \                            /
              \---- remote: origin ------/
~~~

Origin is a saved name for the remote URL. It is not the repository itself.

## 2. The four main actions

| Command | Direction | What it does |
|---|---|---|
| git clone | Remote → new local folder | Copies repository and history |
| git fetch | Remote → local metadata | Downloads updates; does not merge |
| git pull | Remote → current local branch | Fetches, then integrates |
| git push | Local commits → remote | Publishes committed work |

## 3. Fetch versus pull

~~~text
                 git fetch origin
Remote commits ----------------------> origin/main
                                             |
                                      Inspect the changes
                                             |
                                      git merge / rebase
                                             |
                                             v
                                          local main

git pull = fetch + integration
~~~

Fetch lets you inspect first. Pull performs the integration step too.

## 4. Tracking branch

~~~text
Local branch:       main
                         |
                         | tracks
                         v
Remote-tracking:    origin/main
                         |
                         v
Remote repository:  origin (URL)
~~~

After setting an upstream with git push -u origin branch-name, Git can often infer the default branch for later pull and push commands.

## 5. Fork workflow with two remotes

~~~text
Original project on GitHub
          |
          | remote name: upstream
          v
       Local clone
          ^
          | remote name: origin
          |
Your fork on GitHub
~~~

Fetch original updates from upstream; push your own branch to origin. Names are conventions and can be changed.

## 6. Safe sync checklist

~~~text
git status
    |
git fetch origin
    |
Inspect branches and commits
    |
Choose merge / rebase / fast-forward
    |
Make and commit your changes
    |
git push
~~~

## Remember

**Fetch downloads. Pull integrates. Push publishes commits.**