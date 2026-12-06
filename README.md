# DevOps Practical - Detailed Guide

**Aditya Shekhar Darade | TY24ITC044 | IT Div C | DYPCOE Akurdi**

Each folder is one practical set. Open its `README.md`. Every file has: aim, software, download links, practical information, step by step commands with expected output, all commands in sequence, command explanation, viva questions, common errors, conclusion, difficulty and time.

| Set | Practical | Folder | Difficulty | Time | Perform in |
|-----|-----------|--------|-----------|------|-----------|
| A | Git install, config, init, status | [A-git-basics](A-git-basics) | Very easy | 2-3 min | Git Bash |
| B | Docker container create / start / stop / remove | [B-docker-container-lifecycle](B-docker-container-lifecycle) | Easy | 5 min | PowerShell |
| C | Basic Dockerfile | [C-dockerfile](C-dockerfile) | Easy | 5-7 min | PowerShell |
| D | Jenkins install + Freestyle job | [D-jenkins-freestyle](D-jenkins-freestyle) | Medium | 10-15 min | PowerShell + browser |
| E | Jenkins automatic build trigger | [E-jenkins-auto-build-trigger](E-jenkins-auto-build-trigger) | Medium | 10 min | Browser + Git Bash |
| P | Maven install + lifecycle | [P-maven-lifecycle](P-maven-lifecycle) | Easy-medium | 10 min | PowerShell |
| Q | Pod logs, describe, troubleshoot | [Q-k8s-pod-troubleshoot](Q-k8s-pod-troubleshoot) | Medium | 10-15 min | PowerShell |
| R | Container logs, ports, volumes | [R-docker-logs-ports-volumes](R-docker-logs-ports-volumes) | Easy | 5-8 min | PowerShell |
| S | Git add, commit, log, revert | [S-git-add-commit-log-revert](S-git-add-commit-log-revert) | Easy | 5 min | Git Bash |
| T | Git branch, merge, resolve conflict | [T-git-branch-merge-conflict](T-git-branch-merge-conflict) | Easy-medium | 5-7 min | Git Bash |
| V | Docker container commands | [V-docker-container-commands](V-docker-container-commands) | Very easy | 5 min | PowerShell |

## Writeup
| Folder | Contents |
|--------|----------|
| [Writeup](Writeup) | **DevOps-Lab-Writeups.pdf** (lab write-ups of each set) and **DevOps-Viva-Preparation.pdf** (viva questions and answers) |

## Download links (all tools)
| Tool | Link |
|------|------|
| Git | **https://git-scm.com/downloads** |
| Docker Desktop | **https://www.docker.com/products/docker-desktop/** |
| Jenkins | **https://www.jenkins.io/download/** |
| JDK | **https://adoptium.net/** |
| Maven | **https://maven.apache.org/download.cgi** |
| minikube | **https://minikube.sigs.k8s.io/docs/start/** |
| kubectl | **https://kubernetes.io/docs/tasks/tools/** |
| GitHub | **https://github.com/** |

## Easiest order to perform
A -> S -> T (only Git) -> B -> V -> R -> C (Docker) -> P (Maven) -> D -> E (Jenkins) -> Q (Kubernetes, needs the most setup).

> [!IMPORTANT]
> Git sets (A, S, T) in **Git Bash**. Docker, Jenkins, Maven and Kubernetes sets in **PowerShell**. Docker Desktop must show **Running** before any Docker, Jenkins or minikube practical.

> [!TIP]
> After each practical, take a screenshot of the terminal and paste it under **Output** in that set's README.
