# DevOps Practical - Set C (Q2)

## Aim
Write a basic Dockerfile, build an image, tag it and run it on a custom port.

## Software required
Docker Desktop (Windows), PowerShell, a web browser.

## Download link
**https://www.docker.com/products/docker-desktop/**

## Practical information
- A **Dockerfile** is a text file with instructions to build an image.
- `docker build` reads the Dockerfile and creates the image.
- A **tag** is a name:version label for an image, like `myweb:1.0`.
- The files `Dockerfile` and `index.html` are already inside this folder.

### Dockerfile (4 lines)
```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```
| Line | Meaning |
|------|---------|
| `FROM nginx:alpine` | Base image to start from (small nginx web server) |
| `COPY index.html ...` | Copy our web page into the image |
| `EXPOSE 80` | Tells that the container listens on port 80 |
| `CMD [...]` | Command that runs when the container starts |

> [!IMPORTANT]
> Open **Docker Desktop** and wait until it shows **Running**. Use **PowerShell**.

## Step by step

### Step 1: Go to the folder that has the Dockerfile
```powershell
cd C-dockerfile
dir
```
You should see `Dockerfile` and `index.html`.

### Step 2: Build the image
```powershell
docker build -t myweb:1.0 .
docker images
```
`-t` sets the tag. The `.` at the end means "use the current folder". Expected: `Successfully built` / `naming to docker.io/library/myweb:1.0`, and `myweb 1.0` appears in the list.

### Step 3: Tag the image again
```powershell
docker tag myweb:1.0 myweb:latest
docker images
```
Now the same image has two tags: `1.0` and `latest`.

### Step 4: Run on a custom port
```powershell
docker run -d --name myweb -p 9090:80 myweb:1.0
docker ps
```
Open **http://localhost:9090**. You will see "Hello from my Docker container!".

### Step 5: Clean up
```powershell
docker stop myweb
docker rm myweb
```

## All commands in sequence
```powershell
cd C-dockerfile
docker build -t myweb:1.0 .
docker images
docker tag myweb:1.0 myweb:latest
docker run -d --name myweb -p 9090:80 myweb:1.0
docker ps
docker stop myweb
docker rm myweb
```

## Command explanation
| Command | Purpose |
|---------|---------|
| `docker build -t name:tag .` | Build an image from the Dockerfile |
| `docker tag src new` | Give an image another name/tag |
| `docker run -p host:container` | Run container with port mapping |
| `docker images` | List images |

## Important viva questions
**Q1. What is a Dockerfile?**
A text file with step by step instructions to build a Docker image.

**Q2. What does `FROM` do?**
Sets the base image.

**Q3. `COPY` vs `ADD`?**
Both copy files. `ADD` can also extract archives and download URLs. `COPY` is simpler and preferred.

**Q4. `CMD` vs `RUN`?**
`RUN` executes while building the image. `CMD` runs when the container starts.

**Q5. What does `EXPOSE` do?**
It documents the port. It does not publish it. Publishing is done with `-p`.

**Q6. What is the `.` in `docker build`?**
The build context, the current folder.

**Q7. What is an image tag?**
A version label such as `1.0` or `latest`.

## Common errors and fixes
| Error | Fix |
|-------|-----|
| `unable to prepare context: path not found` | You are in the wrong folder. `cd` to the folder with the Dockerfile |
| `failed to read dockerfile` | File name must be exactly `Dockerfile` (no .txt) |
| `port is already allocated` | Use another port, e.g. `-p 9091:80` |

## Conclusion
Thus, a Dockerfile was written, an image was built and tagged, and a container was run on a custom port.

## Practical difficulty / time / requirement
- **Difficulty:** Easy
- **Execution time:** About 5-7 minutes
- **Requirement:** Docker Desktop running, internet for the nginx base image

## Output
(paste your screenshot here)
