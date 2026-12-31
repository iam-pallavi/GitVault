<div align="center">
<img src="../assets/git-bisect-animated.svg" width="100%" alt="Git bisect narrowing a commit range to find a bug"/>
# Git Bisect
**Find the commit that introduced a bug by testing commits and repeatedly narrowing the search range.**
</div>

---

## 1. What is git bisect?

Imagine your application worked last week, but today a test fails. There may be dozens of commits between the last known good version and the current broken version.

Checking every commit takes time. Git bisect uses a binary-search approach: it selects a commit in the middle, you test it, and Git keeps only the half that can contain the problem.

You label tested commits as:

- **good:** the problem does not exist at this commit.
- **bad:** the problem exists at this commit.

Git repeats the process until it identifies the first bad commit in the tested history, assuming the good/bad boundary and test results are reliable.

## 2. Basic bisect workflow

Start bisect mode:

~~~bash
git bisect start
~~~

Mark the current broken version and a known working commit:

~~~bash
git bisect bad
git bisect good <known-good-commit>
~~~

Git checks out a candidate commit. Run the same test, then report its result:

~~~bash
git bisect good
~~~

or:

~~~bash
git bisect bad
~~~

Repeat until Git reports the first bad commit.

## 3. Understand the binary-search idea

Suppose there are 16 possible commits between a known-good point and the current bad point.

~~~text
16 possible commits
       |
       v
    test middle
       |
       +---- good -> search newer half
       |
       +---- bad  -> search older half
       |
       v
     8 remain
       |
       v
     4 remain
       |
       v
     2 remain
       |
       v
  identify boundary
~~~

Each useful test removes roughly half the candidates. That is why bisect can be much faster than testing every commit in order.

## 4. Complete manual example

Assume the current commit has a failing test, and you know an older commit worked.

1. Start:

~~~bash
git bisect start
~~~

2. Mark the current version as broken:

~~~bash
git bisect bad
~~~

3. Mark the known working commit:

~~~bash
git bisect good a1b2c3d
~~~

Replace the example hash with a real commit ID.

4. Git checks out a candidate. Run the test that reproduces the problem.

5. If the test passes, report:

~~~bash
git bisect good
~~~

If it fails, report:

~~~bash
git bisect bad
~~~

6. Continue until Git prints the first bad commit.

7. Inspect it:

~~~bash
git show <first-bad-commit>
~~~

Read the patch and commit message to understand what changed.

## 5. Finish and return to your branch

When the investigation is complete:

~~~bash
git bisect reset
~~~

This exits bisect mode and returns to the branch or commit that was checked out before the session began.

Confirm your state:

~~~bash
git status
git branch --show-current
~~~

Do not forget to reset when the investigation ends.

## 6. Skip a commit that cannot be tested

Sometimes a candidate cannot be classified. For example, the project may not build because a dependency is unavailable.

Tell Git to skip it:

~~~bash
git bisect skip
~~~

You can also skip a specific revision:

~~~bash
git bisect skip <commit-id>
~~~

A skipped commit is not good or bad; it is unknown. If too many commits are skipped, Git may report a range of possible first-bad commits instead of one exact answer.

## 7. Run a test automatically

If you have a reliable command that returns exit code 0 when the commit is good and a non-zero code when it is bad, Git can run it at each candidate.

~~~bash
git bisect start
git bisect bad
git bisect good <known-good-commit>
git bisect run ./test-bug.sh
~~~

The script's exit status tells Git the result:

- **0** means good.
- **1 through 127, except 125** means bad.
- **125** means the commit cannot be tested and should be skipped.

A simple shell test script might look like this:

~~~sh
#!/bin/sh
./run-focused-test.sh
~~~

Make it executable where required:

~~~bash
chmod +x test-bug.sh
~~~

The test must be repeatable. A flaky test, missing dependency, or test for unrelated behavior can lead to a wrong result.

After the automated run, inspect the result and exit bisect mode:

~~~bash
git show <first-bad-commit>
git bisect reset
~~~

## 8. What if history contains merges?

Bisect follows commit ancestry, not just a numbered list. If history contains merges, Git chooses candidate commits based on reachable history.

For a clear result:

- Choose a genuinely known-good commit.
- Use the same repeatable test at every candidate.
- Understand whether the bug depends on a merge or a combination of changes.
- Record why a candidate was skipped.

A bug may be caused by an interaction between branches. The first bad commit identified is the first bad commit in the history being tested, not necessarily the only change involved in the defect.

## 9. Hands-on practice

Use a disposable repository so you can safely create a known bug.

### Step 1 — create a small project

~~~bash
mkdir bisect-practice
cd bisect-practice
git init
git config user.name "Practice User"
git config user.email "practice@example.com"
echo "result = 10" > result.txt
git add result.txt
git commit -m "Add working result"
~~~

### Step 2 — save the known-good commit

~~~bash
git rev-parse HEAD
~~~

Copy the hash. This is your known-good point.

### Step 3 — create later commits, then introduce a bug

~~~bash
echo "note = first update" >> result.txt
git add result.txt
git commit -m "Add a note"
echo "result = BROKEN" > result.txt
git add result.txt
git commit -m "Introduce test bug"
~~~

### Step 4 — start bisect

~~~bash
git bisect start
git bisect bad
git bisect good <known-good-hash>
~~~

Git checks out a candidate. Inspect the file:

~~~bash
cat result.txt
~~~

If it contains the valid result, run git bisect good. If it contains the broken value, run git bisect bad. Repeat until Git identifies the first bad commit.

### Step 5 — inspect and finish

~~~bash
git show <first-bad-commit>
git bisect reset
git status
~~~

Confirm that you have returned to your starting branch.

## 10. Common mistakes

- Starting without a known-good commit. Bisect needs working and broken boundaries.
- Marking a commit good without testing it.
- Using different tests for different commits. Keep the test consistent.
- Treating a skipped commit as good. Skip means it could not be classified.
- Forgetting to exit bisect. Use git bisect reset.
- Using a flaky automated test. Unstable results can send the search in the wrong direction.
- Assuming the result explains the bug. Inspect the commit with git show.
- Choosing an unsuitable boundary. The good commit must genuinely work, and the bad commit must reproduce the same problem.

## 11. Interview questions

1. **What is git bisect?** A tool that uses binary search to find the commit that introduced a bug.
2. **What does good mean?** The tested commit does not contain the problem.
3. **What does bad mean?** The tested commit contains the problem.
4. **How do you start?** git bisect start.
5. **How do you set boundaries?** Mark a broken commit bad and a working commit good with its hash.
6. **How do you end a session?** git bisect reset.
7. **What does skip do?** It tells Git that a candidate cannot be classified.
8. **Can bisect run tests automatically?** Yes, with git bisect run command.
9. **What exit code means skip in an automated test?** Exit code 125.
10. **Why use the same test each time?** To make good/bad decisions consistent.
11. **What should you do after finding the commit?** Inspect it with git show.
12. **Is bisect a replacement for testing?** No. Its result depends on accurate, repeatable tests.

## Memory trick

- start = begin the search.
- good = this version works.
- bad = this version is broken.
- skip = cannot test this candidate.
- run = let Git execute a test command.
- reset = leave bisect and return to the starting checkout.

## Completion checklist

- [ ] Explain why bisect uses binary search.
- [ ] Mark a known-good and known-bad commit.
- [ ] Test and classify candidate commits.
- [ ] Explain when to skip a commit.
- [ ] Run a simple automated test with bisect run.
- [ ] Inspect the first bad commit.
- [ ] Exit using git bisect reset.

<div align="center">

### Don't guess through history. Test the middle and narrow it down. 🔍
**GitVault — Learn Git by understanding and practicing.**

</div>
