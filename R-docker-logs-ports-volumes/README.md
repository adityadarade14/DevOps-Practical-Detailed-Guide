# DevOps Practical - Set R (Q1)

## Aim
View container logs, check port mapping, inspect a container and use a Docker volume.

## Software required
Docker Desktop (Windows), PowerShell, a web browser.

## Download link
**https://www.docker.com/products/docker-desktop/**

## Practical information
- `docker logs` shows the output of a container.
- `docker port` shows which host port is linked to which container port.
- `docker inspect` shows all details of a container in JSON.
- A **volume** stores data outside the container. Data in a volume stays even after the container is deleted.

> [!IMPORTANT]
> Open **Docker Desktop** and wait until it shows **Running**. Use **PowerShell** (not Git Bash, which changes `/usr/...` paths).

## Step by step

### Step 1: Run a container with a port and a volume
```powershell
docker run -d --name web2 -p 8082:80 -v myvol:/usr/share/nginx/html nginx
docker ps
```
`-v myvol:/usr/share/nginx/html` creates a volume named `myvol` and connects it to that folder inside the container.

### Step 2: View logs
```powershell
docker logs web2
```
Open **http://localhost:8082** once in the browser, then run `docker logs web2` again. A new log line for your request appears.

### Step 3: Check ports
```powershell
docker port web2
```
Expected: `80/tcp -> 0.0.0.0:8082`

### Step 4: Inspect the container
```powershell
docker inspect web2
```
Look for `State`, `Mounts` (shows `myvol`), `NetworkSettings` and `Ports` in the output.

### Step 5: Check the volume
```powershell
docker volume ls
docker volume inspect myvol
```
`myvol` is listed. `inspect` shows its `Mountpoint`.

### Step 6: Prove the volume keeps data
Create a file inside the volume:
```powershell
docker exec web2 sh -c "echo Hello Volume > /usr/share/nginx/html/test.txt"
```
Delete the container, then start a new one with the same volume:
```powershell
docker rm -f web2
docker run -d --name web3 -p 8083:80 -v myvol:/usr/share/nginx/html nginx
docker exec web3 cat /usr/share/nginx/html/test.txt
```
Expected output: `Hello Volume`. The file survived because it was stored in the volume.

### Step 7: Clean up
```powershell
docker rm -f web3
docker volume rm myvol
```

## All commands in sequence
```powershell
docker run -d --name web2 -p 8082:80 -v myvol:/usr/share/nginx/html nginx
docker ps
docker logs web2
docker port web2
docker inspect web2
docker volume ls
docker volume inspect myvol
docker exec web2 sh -c "echo Hello Volume > /usr/share/nginx/html/test.txt"
docker rm -f web2
docker run -d --name web3 -p 8083:80 -v myvol:/usr/share/nginx/html nginx
docker exec web3 cat /usr/share/nginx/html/test.txt
docker rm -f web3
docker volume rm myvol
```

## Command explanation
| Command | Purpose |
|---------|---------|
| `docker logs` | Show container logs |
| `docker port` | Show port mappings |
| `docker inspect` | Show detailed container info (JSON) |
| `docker volume ls` | List volumes |
| `docker volume inspect` | Show volume details |
| `docker exec` | Run a command inside a running container |
| `-v name:path` | Attach a volume to a path in the container |

## Important viva questions
**Q1. What is a Docker volume?**
Storage managed by Docker that keeps data outside the container, so it survives container deletion.

**Q2. Why use volumes?**
Containers are temporary. Volumes keep important data like databases.

**Q3. Volume vs bind mount?**
A volume is managed by Docker. A bind mount links a specific folder on your computer.

**Q4. What does `docker logs -f` do?**
It follows the logs live.

**Q5. What does `docker inspect` return?**
Low-level details of a container in JSON (IP, ports, mounts, state).

**Q6. What does `docker exec` do?**
Runs a command inside a running container.

## Common errors and fixes
| Error | Fix |
|-------|-----|
| `port is already allocated` | Change the host port, e.g. `-p 8090:80` |
| `container name already in use` | `docker rm -f web2` and run again |
| `volume is in use` | Remove the container using it first |
| Path looks like `C:/Program Files/Git/usr/...` | You used Git Bash. Use PowerShell |

## Conclusion
Thus, container logs, ports and volumes were checked, and it was shown that volume data stays after the container is removed.

## Practical difficulty / time / requirement
- **Difficulty:** Easy
- **Execution time:** About 5-8 minutes
- **Requirement:** Docker Desktop running, internet for the nginx image

## Output
(paste your screenshot here)
