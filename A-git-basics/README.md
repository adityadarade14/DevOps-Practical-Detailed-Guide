# DevOps Practical - Set A (Q1)

## Aim
Install Git, configure Git, initialize a Git repository and check its status using basic Git commands.

## Software required
Git, **Git Bash** (comes with Git for Windows).

## Download link
**https://git-scm.com/downloads**

## Practical information
- **Git** is a distributed version control system. It records every change of your project so you can go back to any old version.
- Git has 3 areas: **Working directory** (your files) -> **Staging area** (files marked with `git add`) -> **Local repository** (saved history, `.git` folder).
- This practical only covers the first part: setup, `git init` and `git status`. No commit is made yet.
- No GitHub account, Jenkins or Docker is needed.

> [!IMPORTANT]
> Perform all Git practicals (Set A, S, T) in **Git Bash**, not PowerShell. PowerShell saves `echo` files in a different encoding and this breaks merge conflicts in Set T.

## Step by step

### Step 1: Install Git
1. Open **https://git-scm.com/downloads**
2. Download **Git for Windows**.
3. Install using the default settings (keep clicking Next).
4. Right-click on Desktop -> **Open Git Bash here** (or search "Git Bash" in Start menu).

### Step 2: Verify Git installation
```bash
git --version
```
Expected output (example):
```
git version 2.51.0.windows.1
```
This command displays the installed Git version.

### Step 3: Configure Git
Set your username:
```bash
git config --global user.name "Aditya Darade"
```
Set your email address (use your real email):
```bash
git config --global user.email "your-email@gmail.com"
```
Verify the configuration:
```bash
git config --list
```
You should see `user.name=Aditya Darade` and `user.email=...` in the list.

### Step 4: Create a project directory
```bash
mkdir DevOpsPractical
cd DevOpsPractical
```

### Step 5: Initialize a Git repository
```bash
git init
```
Expected output:
```
Initialized empty Git repository in .../DevOpsPractical/.git/
```
This creates a hidden `.git` folder. That folder is the repository.

### Step 6: Check repository status
```bash
git status
```
Expected output:
```
On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```
The branch name may be `main` or `master`, depending on your Git configuration.

### Step 7: Create a file (additional demonstration)
```bash
echo "Hello DevOps" > demo.txt
git status
```
Now `demo.txt` is shown in red under **Untracked files**.

## All commands in sequence
Exam ke time directly ye commands perform karo.
```bash
git --version
git config --global user.name "Aditya Darade"
git config --global user.email "your-email@gmail.com"
git config --list
mkdir DevOpsPractical
cd DevOpsPractical
git init
git status
echo "Hello DevOps" > demo.txt
git status
```

## Command explanation
| Command | Purpose |
|---------|---------|
| `git --version` | Check Git version |
| `git config` | Configure Git (name, email, etc.) |
| `mkdir` | Create a directory |
| `cd` | Change directory |
| `git init` | Initialize a new repository |
| `git status` | Check status of files |
| `echo "text" > file` | Create a file with text |

## Important viva questions
**Q1. What is Git?**
Git is a distributed version control system used to track changes in source code.

**Q2. What is a repository?**
A storage location for project files and their version history.

**Q3. What is GitHub?**
An online platform used to host and manage Git repositories.

**Q4. What is the use of `git init`?**
It initializes a new local Git repository.

**Q5. What is the use of `git status`?**
It shows the current status of files in the working directory and staging area.

**Q6. What is an untracked file?**
A file that exists in the working directory but is not yet tracked by Git.

**Q7. What is the use of `--global`?**
It applies the Git configuration to all repositories of the current user, unless overridden locally.

**Q8. Difference between Git and GitHub?**
Git is the tool installed on your computer. GitHub is a website that stores Git repositories online.

## Common errors and fixes
| Error | Fix |
|-------|-----|
| `git: command not found` | Git not installed, or close and reopen Git Bash |
| `fatal: not a git repository` | You are in the wrong folder. `cd` into the folder where you ran `git init` |

## Conclusion
Thus, Git was successfully installed, configured and initialized, and the repository status was verified using basic Git commands.

## Practical difficulty / time / requirement
- **Difficulty:** Very easy
- **Execution time:** Approximately 2-3 minutes if Git is already installed
- **Requirement:** No GitHub account, Jenkins or Docker required

## Output
(paste your screenshot here)
