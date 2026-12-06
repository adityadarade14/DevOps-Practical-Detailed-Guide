# DevOps Practical - Set E (Q1)

## Aim
Configure a Jenkins job so that it builds automatically when new code is pushed (automatic build trigger).

## Software required
Jenkins (from Set D), Git, a GitHub account with a **public** repository, a web browser.

## Download / useful links
- Jenkins: **https://www.jenkins.io/download/**
- GitHub: **https://github.com/**
- Git: **https://git-scm.com/downloads**

## Practical information
- A **build trigger** tells Jenkins when to start a build without you clicking Build Now.
- **Poll SCM**: Jenkins checks the Git repository on a schedule. If it finds a new commit, it builds. Easy, no extra setup.
- **GitHub webhook**: GitHub sends a message to Jenkins on every push. Faster, but Jenkins must be reachable from the internet (needs a tool like ngrok), so it is hard to demo.
- For the practical use **Poll SCM**.
- Cron format: `MINUTE HOUR DAY MONTH WEEKDAY`. `* * * * *` = every minute.

> [!IMPORTANT]
> Jenkins must be running (Set D). Check with `docker ps`. If stopped: `docker start jenkins`.

## Step by step

### Step 1: Prepare a public GitHub repo
Use any repo you own, for example your practicals repo. It must be **Public**, so Jenkins can read it without a password. Copy its link:
```
https://github.com/adityadarade14/<your-repo-name>.git
```

### Step 2: Open the job configuration
1. Open **http://localhost:8081** and log in
2. Click `hello-job` (from Set D) -> **Configure**

### Step 3: Add the repository
Under **Source Code Management** select **Git** and paste the repo link in **Repository URL**. If the branch shows `*/master` and your branch is `main`, change it to `*/main`.

### Step 4: Add the trigger
Under **Build Triggers** tick **Poll SCM** and enter in **Schedule**:
```
* * * * *
```
Jenkins may show a warning that it is better to use `H/1 * * * *`. You can ignore it.

### Step 5: Save
Click **Save**. Click **Build Now** once to check it works.

### Step 6: Push a new commit
Open Git Bash in your repo folder and run:
```bash
echo "trigger test" >> test.txt
git add .
git commit -m "Trigger Jenkins build"
git push
```

### Step 7: Watch the automatic build
Wait about 1 minute and refresh the job page. A new build appears in **Build History** without clicking anything. Click it -> **Console Output**. The text "Started by an SCM change" proves it was triggered automatically.

## All commands in sequence
```bash
docker start jenkins
echo "trigger test" >> test.txt
git add .
git commit -m "Trigger Jenkins build"
git push
```
Jenkins settings: Source Code Management -> Git -> repo URL. Build Triggers -> Poll SCM -> `* * * * *`.

## Command / setting explanation
| Item | Purpose |
|------|---------|
| Source Code Management | Tells Jenkins where the code is |
| Poll SCM | Jenkins checks the repo on a schedule |
| `* * * * *` | Check every minute |
| `git push` | Sends the new commit to GitHub, which Jenkins then detects |

## Important viva questions
**Q1. What is a build trigger?**
A rule that starts a Jenkins build automatically.

**Q2. What is Poll SCM?**
Jenkins periodically checks the source repository for changes and builds when it finds one.

**Q3. Poll SCM vs webhook?**
Polling = Jenkins keeps asking. Webhook = GitHub tells Jenkins immediately. Webhook is faster and uses fewer resources.

**Q4. What does `* * * * *` mean?**
Run every minute.

**Q5. What is SCM?**
Source Code Management, such as Git.

**Q6. Which other triggers exist?**
Build periodically, trigger after another job, remote trigger via URL.

## Common errors and fixes
| Error | Fix |
|-------|-----|
| `Failed to connect to repository` | Check the repo URL, and that the repo is public |
| No automatic build | Make sure there is a NEW commit after saving. Wait 1-2 minutes |
| Branch not found | Change `*/master` to `*/main` |
| Jenkins page not opening | `docker start jenkins`, wait 1-2 minutes |

## Conclusion
Thus, an automatic build trigger was configured in Jenkins using Poll SCM, and a new commit started the build automatically.

## Practical difficulty / time / requirement
- **Difficulty:** Medium
- **Execution time:** About 10 minutes (after Jenkins is already installed)
- **Requirement:** Jenkins running, a public GitHub repo, internet. Webhook needs a cloud account or ngrok, so use Poll SCM

## Output
(paste your screenshot of the auto-triggered build here)
