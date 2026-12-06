# DevOps Practical - Set B (Q1)

## Aim
Create, start, stop and remove a Docker container using Docker commands.

## Software required
Docker Desktop (Windows), PowerShell, a web browser. Internet is needed once to download the `nginx` image.

## Download link
**https://www.docker.com/products/docker-desktop/**

## Practical information
- **Docker** packages an application with everything it needs into a **container**.
- **Image** = a read-only template (like a recipe). **Container** = a running copy of an image.
- Container lifecycle: **Create/Run -> Running -> Stopped -> Removed**.
- `nginx` is a web server. We run it in a container and open it in the browser to see it working.

> [!IMPORTANT]
> Open **Docker Desktop** first and wait until it shows **Running**. Use **PowerShell** for this practical.

## Step by step

### Step 1: Check Docker
```powershell
docker --version
```
Example output: `Docker version 28.x.x, build ...`

### Step 2: Download an image
```powershell
docker pull nginx
docker images
```
`docker images` lists images on your computer, `nginx` should be there.

### Step 3: Create and start a container
```powershell
docker run -d --name web1 -p 8080:80 nginx
docker ps
```
- `-d` runs in background, `--name web1` gives a name, `-p 8080:80` maps your port 8080 to container port 80.

`docker ps` shows `web1` with status **Up**. Open **http://localhost:8080** in the browser. You will see "Welcome to nginx!".

### Step 4: Stop the container
```powershell
docker stop web1
docker ps
docker ps -a
```
`docker ps` no longer shows it. `docker ps -a` shows it with status **Exited**.

### Step 5: Start it again
```powershell
docker start web1
docker ps
```

### Step 6: Remove container and image
```powershell
docker rm -f web1
docker ps -a
docker rmi nginx
docker images
```
`-f` force-removes even a running container. `docker rmi` deletes the image.

## All commands in sequence
```powershell
docker --version
docker pull nginx
docker images
docker run -d --name web1 -p 8080:80 nginx
docker ps
docker stop web1
docker ps -a
docker start web1
docker rm -f web1
docker rmi nginx
```

## Command explanation
| Command | Purpose |
|---------|---------|
| `docker pull` | Download an image |
| `docker images` | List images |
| `docker run` | Create and start a container |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers (including stopped) |
| `docker stop` | Stop a running container |
| `docker start` | Start a stopped container |
| `docker rm` | Remove a container |
| `docker rmi` | Remove an image |

## Important viva questions
**Q1. What is Docker?**
A platform to build, ship and run applications in containers.

**Q2. Image vs container?**
An image is a template. A container is a running instance of that image.

**Q3. What does `-d` mean?**
Detached mode: the container runs in the background.

**Q4. What does `-p 8080:80` mean?**
Maps host port 8080 to container port 80.

**Q5. `docker stop` vs `docker rm`?**
`stop` only stops the container, it still exists. `rm` deletes it.

**Q6. Why can't I remove an image used by a container?**
Remove the container first, then the image.

**Q7. Container vs virtual machine?**
Containers share the host OS kernel, so they are lighter and start faster than VMs.

## Common errors and fixes
| Error | Fix |
|-------|-----|
| `cannot connect to the Docker daemon` / `failed to connect to the docker API` | Docker Desktop is not running. Start it and wait |
| `port is already allocated` | Use another port, e.g. `-p 8090:80` |
| `container name already in use` | `docker rm -f web1` and run again |

## Conclusion
Thus, a Docker container was created, started, stopped and removed using Docker commands.

## Practical difficulty / time / requirement
- **Difficulty:** Easy
- **Execution time:** About 5 minutes (plus image download time)
- **Requirement:** Docker Desktop running, internet for first download

## Output
(paste your screenshot here)
