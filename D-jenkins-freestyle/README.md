# DevOps Practical - Set D (Q2)

## Aim
Install Jenkins and create a Freestyle job that runs simple commands.

## Software required
Docker Desktop (to run Jenkins easily), PowerShell, a web browser.

## Download links
- Jenkins: **https://www.jenkins.io/download/**
- Docker Desktop: **https://www.docker.com/products/docker-desktop/**

## Practical information
- **Jenkins** is an open-source automation server used for **CI/CD** (Continuous Integration / Continuous Delivery).
- A **Freestyle job** is the simplest Jenkins job: you add build steps (commands) and Jenkins runs them.
- Jenkins takes time to start (1-2 minutes). The steps are fixed, so just follow them in order.
- We run Jenkins in Docker, so the job runs inside a **Linux** container. That is why we use **Execute shell**.

> [!IMPORTANT]
> Open **Docker Desktop** and wait until it shows **Running** before starting.

> [!NOTE]
> Other way: download the Windows installer (.msi) from the Jenkins link above. In that case use **Execute Windows batch command** instead of Execute shell.

## Step by step

### Step 1: Run Jenkins in Docker
```powershell
docker run -d --name jenkins -p 8081:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
```
Wait 1-2 minutes for it to start.

### Step 2: Get the admin password
```powershell
docker logs jenkins
```
Copy the long password printed between the lines of stars (`*****`).

### Step 3: Open Jenkins and set it up
1. Open **http://localhost:8081**
2. Paste the password -> **Continue**
3. Click **Install suggested plugins** and wait
4. Create the first admin user (name, password, email) -> **Save and Continue** -> **Save and Finish** -> **Start using Jenkins**

### Step 4: Create a Freestyle job
1. Click **New Item**
2. Name: `hello-job`
3. Select **Freestyle project** -> **OK**
4. Scroll down to **Build Steps** -> **Add build step** -> **Execute shell**
5. Type:
```bash
echo "Hello from Jenkins"
date
```
6. Click **Save**

### Step 5: Run the job
1. Click **Build Now**
2. Under **Build History** click the build number (`#1`)
3. Click **Console Output**

Expected output (example):
```
Started by user admin
Running as SYSTEM
Building in workspace /var/jenkins_home/workspace/hello-job
[hello-job] $ /bin/sh -xe /tmp/jenkins....sh
+ echo Hello from Jenkins
Hello from Jenkins
+ date
Sun Dec  6 10:00:00 UTC 2026
Finished: SUCCESS
```
A blue/green circle means the build passed.

## All commands in sequence
```powershell
docker run -d --name jenkins -p 8081:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
docker logs jenkins
```
Then in the browser (**http://localhost:8081**): install plugins -> New Item -> `hello-job` -> Freestyle project -> Execute shell -> Save -> Build Now -> Console Output.

## Command explanation
| Command / option | Purpose |
|------------------|---------|
| `docker run -d` | Run Jenkins in background |
| `-p 8081:8080` | Open Jenkins on your port 8081 |
| `-p 50000:50000` | Port used by Jenkins agents |
| `-v jenkins_home:/var/jenkins_home` | Volume that keeps Jenkins data safe |
| `jenkins/jenkins:lts` | Official Jenkins long-term-support image |
| `docker logs jenkins` | Show logs (contains the admin password) |

## Important viva questions
**Q1. What is Jenkins?**
An open-source automation server used to build, test and deploy software automatically.

**Q2. What is CI/CD?**
Continuous Integration: code is built and tested automatically on every change. Continuous Delivery/Deployment: it is released automatically.

**Q3. What is a Freestyle job?**
A basic Jenkins job where you configure build steps through the web page.

**Q4. What are plugins?**
Add-ons that give Jenkins extra features (Git, Docker, Maven, etc.).

**Q5. What is a workspace?**
The folder where Jenkins runs the job and keeps its files.

**Q6. What is the default Jenkins port?**
8080 (we mapped it to 8081 on our computer).

**Q7. What is the Console Output?**
The log of everything the build did.

## Common errors and fixes
| Error | Fix |
|-------|-----|
| Page not opening | Wait 1-2 minutes, then refresh. Check `docker ps` |
| Cannot find the password | Run `docker logs jenkins` again, scroll up |
| `port is already allocated` | Change `-p 8081:8080` to `-p 8085:8080` and use that port in the browser |
| Build fails with `'date' ... not recognized` | You used Windows batch step in a Linux container. Use **Execute shell** |

## Conclusion
Thus, Jenkins was installed and a Freestyle job was created and executed successfully.

## Practical difficulty / time / requirement
- **Difficulty:** Medium (setup takes time, but the steps are fixed)
- **Execution time:** About 10-15 minutes
- **Requirement:** Docker Desktop running, internet to download the Jenkins image and plugins

## Output
(paste your screenshot of the Console Output here)
