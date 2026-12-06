# DevOps Practical - Set T (Q1)

## Aim
Create a Git branch, merge it, create a merge conflict on purpose and resolve it.

## Software required
Git, **Git Bash**, Notepad (to edit the conflict file).

## Download link
**https://git-scm.com/downloads**

## Practical information
- A **branch** is a separate line of work. The default branch is `main` or `master`.
- **Merge** combines the work of one branch into another.
- A **merge conflict** happens when two branches change the **same line** of the same file. Git cannot decide which one to keep, so you must choose manually.
- Conflict markers in the file:
  - `<<<<<<< HEAD` start, your current branch version
  - `=======` separator
  - `>>>>>>> feature` end, the other branch version

> [!IMPORTANT]
> Use **Git Bash**. In PowerShell, files get a different encoding and Git may say "Cannot merge binary files" instead of showing a normal conflict.

## Step by step

### Step 1: Create a repo with one commit
```bash
mkdir conflict-demo
cd conflict-demo
git init -b main
echo "Hello from main" > app.txt
git add .
git commit -m "Initial commit"
```

### Step 2: Create a branch and change the same line
```bash
git branch feature
git checkout feature
echo "Hello from feature" > app.txt
git commit -am "Change in feature"
```
`git branch feature` creates the branch. `git checkout feature` switches to it.

### Step 3: Go back to main and change the same line
```bash
git checkout main
echo "Hello from main (edited)" > app.txt
git commit -am "Change in main"
```

### Step 4: Merge (the conflict appears)
```bash
git merge feature
```
Expected output:
```
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
Automatic merge failed; fix conflicts and then commit the result.
```
Check:
```bash
git status
cat app.txt
```
`git status` shows `both modified: app.txt`. The file shows:
```
<<<<<<< HEAD
Hello from main (edited)
=======
Hello from feature
>>>>>>> feature
```

### Step 5: Resolve the conflict
1. Open the file: `notepad app.txt`
2. Delete the three marker lines and keep what you want, for example both lines:
```
Hello from main (edited)
Hello from feature
```
3. Save and close Notepad. Then:
```bash
git add app.txt
git commit -m "Resolve merge conflict"
```

### Step 6: Check the result
```bash
git log --oneline --graph
```
Expected output (IDs differ):
```
*   e17b8e4 Resolve merge conflict
|\
| * 8e937c6 Change in feature
* | f8e9a92 Change in main
|/
* 57c2a8e Initial commit
```

## All commands in sequence
```bash
mkdir conflict-demo
cd conflict-demo
git init -b main
echo "Hello from main" > app.txt
git add .
git commit -m "Initial commit"
git branch feature
git checkout feature
echo "Hello from feature" > app.txt
git commit -am "Change in feature"
git checkout main
echo "Hello from main (edited)" > app.txt
git commit -am "Change in main"
git merge feature
git status
cat app.txt
notepad app.txt
git add app.txt
git commit -m "Resolve merge conflict"
git log --oneline --graph
```

## Command explanation
| Command | Purpose |
|---------|---------|
| `git branch name` | Create a new branch |
| `git checkout name` | Switch to a branch |
| `git commit -am "msg"` | Add changed tracked files and commit in one step |
| `git merge name` | Merge that branch into the current branch |
| `git status` | Show conflicted files |
| `git log --oneline --graph` | Show history as a graph |

## Important viva questions
**Q1. What is a branch?**
An independent line of development in a repository.

**Q2. What is a merge?**
Combining changes from one branch into another.

**Q3. What is a merge conflict?**
It occurs when two branches change the same part of a file and Git cannot merge them automatically.

**Q4. How do you resolve a conflict?**
Edit the file, remove the markers, keep the correct content, then `git add` and `git commit`.

**Q5. What is a fast-forward merge?**
A merge where the main branch has no new commits, so Git just moves the pointer forward. No conflict is possible.

**Q6. Why use branches?**
To work on features or fixes safely without touching the main code.

## Common errors and fixes
| Error | Fix |
|-------|-----|
| No conflict appears | The same line was not changed in both branches. Repeat Step 2 and 3 exactly |
| `Cannot merge binary files` | You used PowerShell. Redo in Git Bash |
| `error: pathspec 'feature' did not match` | The branch was not created. Run `git branch feature` |

## Conclusion
Thus, a branch was created and merged, a merge conflict was generated and then resolved successfully using Git.

## Practical difficulty / time / requirement
- **Difficulty:** Easy to medium
- **Execution time:** About 5-7 minutes
- **Requirement:** Only Git. No GitHub, Docker or Jenkins

## Output
(paste your screenshot here)
