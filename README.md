# Git Practice Repository

Small demo project (`calculator.py`, `utils.py`) built to practice recovering
from common Git mistakes. Below are the situations I intentionally created,
how I created them, how I resolved them, and what each Git command does.

---

## Situation 1: Merge Conflict

### What I created
A merge conflict — two branches (`main` and `feature-multiply`) both edited
the same lines in `calculator.py`, so Git couldn't automatically combine them.

### How I created it
I created a branch `feature-multiply` off `main` and added a `multiply()`
function to `calculator.py`. Then I switched back to `main` (without merging
first) and added a `divide()` function in the exact same location in the
file — right after `subtract()`. Because both branches changed the same
lines independently, merging them forces a conflict.

git checkout -b feature-multiply

edited calculator.py -> added multiply()

git add calculator.py
git commit -m "feature-multiply: add multiply function"

git checkout main

edited calculator.py -> added divide() in the same spot

git add calculator.py
git commit -m "main: add divide function"

git merge feature-multiply

This produced:

Auto-merging calculator.py
CONFLICT (content): Merge conflict in calculator.py
Automatic merge failed; fix conflicts and then commit the result.


**Screenshot below shows this problem state (conflict + `git status` confirming it):**

![merge conflict](./screenshots/scenario1.png)

![git status](./screenshots/scenario-1_2.png)

### How I resolved it
I opened `calculator.py` and found Git's conflict markers:  
<<<<<<< HEAD  
def divide(a,b):  
    return a/b  
`======`  
def multiply(a, b):  
    return a *   
`>>>>>>>` feature-multiply  

I manually edited the file to keep **both** functions (since both were
genuinely wanted), removed the `<<<<<<<`, `=======`, `>>>>>>>` marker lines,
and then:

git add calculator.py  
git commit -m "Merge feature-multiply into main: resolve conflict, keep both divide and multiply"

This created a merge commit with two parents — one from `main`'s divide
change and one from `feature-multiply`'s multiply change, visible together
in `git log --oneline --graph --all`.

### What the Git commands actually do
- **`git checkout -b <name>`** — creates a new branch starting from the current commit, and switches to it immediately.
- **`git merge <branch>`** — tries to combine the history of `<branch>` into the branch you're currently on. If both branches changed the same lines, Git can't automatically decide which version is correct, so it stops and marks the file as conflicted instead of guessing.
- **`git status`** — shows which files are conflicted (`both modified`), staged, or still unstaged. This is how you confirm a conflict actually happened and see which files need manual attention.
- **`git add <file>`** — normally stages a change, but during a conflict it has a second meaning: it tells Git "I've manually resolved this file, treat it as fixed."
- **`git commit`** — after a conflict is resolved and added, this finalizes the merge. Unlike a normal commit, this one has two parent commits, recording that two separate lines of history were joined together.
- **`git log --oneline --graph --all`** — draws a visual graph of all branches and commits, so you can see exactly where a merge happened and which branches fed into it.


## Situation 2: Accidentally Committed a Wrong File

### What I created
A commit that accidentally included a junk/unwanted file (`debug_notes.txt`)
alongside a real, intended code change.

### How I created it
I made a real change — added a `cube()` function to `utils.py` — but a
throwaway scratch file, `debug_notes.txt`, also existed in the folder at the
same time. Using `git add .` staged everything in the directory at once,
including the file I didn't mean to commit, and I committed both together
without noticing.

echo "temp notes, delete later" > debug_notes.txt  
git add .  
git commit -m "utils: add cube function"  


Checking the commit afterward:

git show --stat   

revealed:

debug_notes.txt | Bin 0 -> 54 bytes  
utils.py | 5 ++++-  

confirming `debug_notes.txt` had been committed by mistake.

**Screenshot below shows this problem state — `debug_notes.txt` listed in the commit:**

![wrong file committed](./screenshots/scenario2.png)

### How I resolved it

git reset --soft HEAD~1

This undid the last commit but kept all the changed files staged exactly as
they were — nothing was lost, the commit itself just stopped existing.

![git reset](./screenshots/scenario2_2.png)

I deleted the junk file for real, added it to `.gitignore` so it can't be
accidentally staged again, unstaged everything with a plain `git reset` so I
could choose deliberately, and then recommitted only the files I actually
meant to include. The final commit only contains `utils.py` and
`.gitignore` — `debug_notes.txt` never appears anywhere in the project's
history.

### What the Git commands actually do
- **`git add .`** — stages every changed or new file in the current folder. This is exactly what makes it risky: it doesn't ask which files you actually meant to include, so unwanted files can slip in easily.
- **`git show --stat HEAD`** — shows a summary of which files changed in the most recent commit, without showing the full diff. Useful for double-checking exactly what got committed.
- **`git reset --soft HEAD~1`** — moves the branch pointer back one commit, but leaves the working directory and staging area untouched. In effect: "undo the commit, but keep all the work exactly as it was."
- **`git reset`** (no flags) — unstages everything without touching the actual files, so you can restage deliberately instead of all at once.
- **`.gitignore`** — a file listing patterns Git should never track. Once a filename is listed here, it won't show up in `git status` and can't be accidentally staged again.

---

## Situation 3: Accidentally Deleted a Tracked File

### What I created
The accidental deletion of a file that Git was already tracking, using a
plain filesystem delete instead of a Git command.

### How I created it

rm calculator.py  
git status

This showed:

Changes not staged for commit:  
deleted: calculator.py

and running `ls` confirmed the file was genuinely gone from the folder —
Git still remembers it from the last commit, but it's currently missing from
the working directory.

**Screenshot below shows this problem state — `git status` reporting the file as deleted, and `ls` confirming it's missing:**

![deleted file](./screenshots/Scenario3.png)

### How I resolved it

git restore calculator.py  

Afterward, `git status` showed the working tree clean again, and `ls`
confirmed `calculator.py` was back — identical to how it was in the last
commit. No new commit was needed here: the fix only brought the working
directory back in sync with what was already committed. Nothing about the
project's history changed, since the file was never actually removed from
any commit — only from the working directory.

![git restore](./screenshots/Scenario3_2.png)

### What the Git commands actually do
- **`rm <file>`** — a plain operating-system delete. Git notices the file is now missing compared to the last commit, but it doesn't automatically undo anything — it just reports the difference until you tell it what to do.
- **`git status`** — flags the file as "deleted" but not yet committed, which is exactly what makes it recoverable — the change hasn't been made permanent yet.
- **`git restore <file>`** — pulls the file back from the last commit (`HEAD`) into the working directory, discarding the uncommitted deletion and restoring the file exactly as it last existed in history.

---

## Final Clean History
![final clean history](./screenshots/final.png)





