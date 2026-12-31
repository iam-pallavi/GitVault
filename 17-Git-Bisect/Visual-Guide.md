# Git Bisect — Visual Guide

## 1. What problem does bisect solve?

~~~text
Earlier commit                         Current commit
Known GOOD                             Known BAD
     |                                     |
     A --- B --- C --- D --- E --- F --- G
                       ?
                 Bug was introduced
~~~

Instead of testing every commit, Git helps narrow the possible range.

## 2. Binary-search idea

~~~text
        16 candidate commits
                 |
           Test the middle
                 |
          +------+------+
          |             |
        GOOD           BAD
          |             |
    Search newer    Search older
       half            half
          |             |
          +------+------+
                 |
        Repeat the test
                 |
          Find boundary
~~~

## 3. Manual bisect flow

~~~bash
git bisect start
git bisect bad
git bisect good <known-good-commit>
~~~

Git checks out a candidate commit.

~~~text
        Run the same test
                |
          +-----+-----+
          |           |
        Pass         Fail
          |           |
  git bisect good  git bisect bad
          |           |
          +-----+-----+
                |
        Git picks next commit
                |
          Repeat until found
~~~

## 4. Automatic testing

~~~bash
git bisect run ./test-bug.sh
~~~

| Exit code | Meaning |
|---|---|
| 0 | Good |
| 1–127, except 125 | Bad |
| 125 | Cannot test; skip |

Use a reliable test that checks the same bug at every candidate.

## 5. Finish the investigation

~~~bash
git show <first-bad-commit>
git bisect reset
~~~

- git show helps inspect the change.
- git bisect reset exits bisect mode and returns to the starting checkout.

## 6. Useful commands

| Goal | Command |
|---|---|
| Start | git bisect start |
| Mark current bad | git bisect bad |
| Mark known good | git bisect good commit |
| Skip candidate | git bisect skip |
| Run test automatically | git bisect run command |
| End search | git bisect reset |

## 7. Safety reminders

- Choose a real known-good commit.
- Use the same repeatable test at every step.
- Do not call a commit good just because it builds; test the actual bug.
- Skipped commits can make the final answer a range instead of one exact commit.
- Inspect the reported commit before deciding what to fix.

**Remember:** good + bad boundaries, repeated tests, and a shrinking range reveal the likely first bad commit.
