# DevOps Practical - Set V (Q2)

## Aim
Perform basic Docker container commands: run, list, stop, start, restart, logs, exec and remove.

## Software required
Docker Desktop (Windows), PowerShell, a web browser.

## Download link
**https://www.docker.com/products/docker-desktop/**

## Practical information
- This practical is the same idea as Set B Q1, with a few extra commands (`restart`, `logs`, `exec`).
- No Jenkinsfile or extra setup is needed. Only commands.
- Container states: **Created -> Running -> Stopped (Exited) -> Removed**.

> [!IMPORTANT]
> Open **Docker Desktop** and wait until it shows **Running**. Use **PowerShell**.

## Step by step

### Step 1: Run a container
```powershell
docker run -d --name web3 -p 8083:80 nginx
docker ps
```
Open **http://localhost:8083** to see the nginx welcome page.

### Step 2: View logs
```powershell
docker logs web3
```

### Step 3: Run a command inside the container
```powershell
docker exec web3 nginx -v
```
Example output: `nginx version: nginx/1.x.x`

### Step 4: Stop the container
```powershell
docker stop web3
docker ps
docker ps -a
```
It disappears from `docker ps` and shows as **Exited** in `docker ps -a`.

### Step 5: Start and restart
```powershell
docker start web3
docker restart web3
docker ps
```

### Step 6: Remove the container and image
```powershell
docker rm -f web3
docker images
docker rmi nginx
```

## All commands in sequence
```powershell
docker run -d --name web3 -p 8083:80 nginx
docker ps
docker logs web3
docker exec web3 nginx -v
docker stop web3
docker ps -a
docker start web3
docker restart web3
docker rm -f web3
docker images
docker rmi nginx
```

## Command explanation
| Command | Purpose |
|---------|---------|
| `docker run` | Create and start a container |
| `docker ps` / `docker ps -a` | List running / all containers |
| `docker logs` | Show logs |
| `docker exec` | Run a command inside a container |
| `docker stop` / `start` / `restart` | Control the container |
| `docker rm` | Remove container |
| `docker rmi` | Remove image |

## Important viva questions
**Q1. What is a container?**
A lightweight, isolated running instance of an image.

**Q2. How do you see stopped containers?**
`docker ps -a`

**Q3. `docker stop` vs `docker kill`?**
`stop` shuts down gracefully. `kill` stops it immediately.

**Q4. `docker exec` vs `docker run`?**
`run` creates a new container. `exec` runs a command in an already running container.

**Q5. How do you remove all stopped containers?**
`docker container prune`

**Q6. What does `docker restart` do?**
Stops and starts the container again.

## Common errors and fixes
| Error | Fix |
|-------|-----|
| `Cannot connect to the Docker daemon` | Start Docker Desktop |
| `container name already in use` | `docker rm -f web3` |
| `port is already allocated` | Use a different host port, e.g. `-p 8093:80` |

## Conclusion
Thus, Docker containers were run, listed, stopped, started, restarted and removed using basic Docker commands.

## Practical difficulty / time / requirement
- **Difficulty:** Very easy
- **Execution time:** About 5 minutes
- **Requirement:** Docker Desktop running, internet for the first image download

## Output
(paste your screenshot here)
