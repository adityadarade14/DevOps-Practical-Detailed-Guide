# DevOps Practical - Set S (Q2)

## Aim
Use Git to add files to the staging area, commit them, view the commit history and revert a commit.

## Software required
Git, **Git Bash**.

## Download link
**https://git-scm.com/downloads**

## Practical information
- `git add` moves a changed file from the **working directory** to the **staging area**.
- `git commit` saves the staged files as a **snapshot** in the local repository. Every commit gets a unique ID (hash).
- `git log` shows the list of commits (history).
- `git revert` creates a **new commit** that cancels the changes of an older commit. History is kept safe, nothing is deleted.
- Git must already be installed and configured (Set A).

> [!IMPORTANT]
> Use **Git Bash**, not PowerShell.

## Step by step

### Step 1: Create a new repository
```bash
mkdir revert-demo
cd revert-demo
git init
```

### Step 2: Create a file and add it to staging
```bash
echo "line 1" > file.txt
git status
git add file.txt
git status
```
Before `git add` the file is red (untracked). After `git add` it is green under **Changes to be committed**.

### Step 3: Commit
```bash
git commit -m "Add file.txt"
```
Expected output (example):
```
[master (root-commit) 04dd7f1] Add file.txt
 1 file changed, 1 insertion(+)
 create mode 100644 file.txt
```

### Step 4: Change the file and make a second commit
```bash
echo "line 2" >> file.txt
git add .
git commit -m "Add line 2"
```
`>>` appends a line. `git add .` adds all changed files.

### Step 5: View history
```bash
git log
git log --oneline
```
Expected output of `--oneline` (IDs will differ):
```
2446a65 Add line 2
04dd7f1 Add file.txt
```

### Step 6: Revert the last commit
```bash
git revert HEAD --no-edit
git log --oneline
cat file.txt
```
Expected output:
```
be6ee7f Revert "Add line 2"
2446a65 Add line 2
04dd7f1 Add file.txt
```
`file.txt` now contains only `line 1`. A new revert commit was created and the old commits are still in history.

> [!NOTE]
> If a text editor opens during revert, just save and close it. `--no-edit` avoids this.

## All commands in sequence
```bash
mkdir revert-demo
cd revert-demo
git init
echo "line 1" > file.txt
git add file.txt
git commit -m "Add file.txt"
echo "line 2" >> file.txt
git add .
git commit -m "Add line 2"
git log --oneline
git revert HEAD --no-edit
git log --oneline
cat file.txt
```

## Command explanation
| Command | Purpose |
|---------|---------|
| `git add file` | Add file to staging area |
| `git add .` | Add all changed files |
| `git commit -m "msg"` | Save staged changes with a message |
| `git log` | Show full commit history |
| `git log --oneline` | Show history in one line per commit |
| `git revert HEAD` | Undo the last commit by creating a new commit |
| `cat file` | Show file contents |

## Important viva questions
**Q1. What is the staging area?**
A middle area where files wait before being committed.

**Q2. What is a commit?**
A saved snapshot of the project with a message and a unique ID.

**Q3. What is HEAD?**
A pointer to the latest commit of the current branch.

**Q4. Difference between `git revert` and `git reset`?**
`revert` makes a new commit that undoes a change and keeps history. `reset` moves the branch back and can delete history.

**Q5. Why is `git add` needed before `git commit`?**
Git commits only what is in the staging area, so you choose exactly which changes to save.

**Q6. What does `-m` mean?**
It lets you write the commit message in the same command.

## Common errors and fixes
| Error | Fix |
|-------|-----|
| `Please tell me who you are` | Run `git config --global user.name` and `user.email` (Set A) |
| `nothing to commit` | You forgot to change or add a file |
| Editor opens (vim) during revert | Press `Esc`, type `:wq`, press Enter. Or use `--no-edit` |

## Conclusion
Thus, files were added, committed, the commit history was viewed, and a commit was reverted using Git commands.

## Practical difficulty / time / requirement
- **Difficulty:** Easy
- **Execution time:** About 5 minutes
- **Requirement:** Only Git. No GitHub, Docker or Jenkins

## Output
(paste your screenshot here)
