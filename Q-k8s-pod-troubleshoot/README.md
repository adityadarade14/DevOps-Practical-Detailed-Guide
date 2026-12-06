# DevOps Practical - Set Q (Q2)

## Aim
Create a Kubernetes pod, view its logs, describe it and troubleshoot a failing pod using kubectl.

## Software required
Docker Desktop, minikube, kubectl, PowerShell. Internet for downloading images.

## Download links
- minikube: **https://minikube.sigs.k8s.io/docs/start/**
- kubectl: **https://kubernetes.io/docs/tasks/tools/**
- Docker Desktop: **https://www.docker.com/products/docker-desktop/**

## Practical information
- **Kubernetes (K8s)** manages containers across machines.
- A **Pod** is the smallest unit in Kubernetes. It holds one or more containers.
- **minikube** runs a small single-node Kubernetes cluster on your own computer.
- **kubectl** is the command line tool to talk to the cluster.
- Troubleshooting flow: `kubectl get pods` (status) -> `kubectl describe pod` (events, reason) -> `kubectl logs` (application output).

> [!IMPORTANT]
> minikube must be running before any `kubectl` command. Start Docker Desktop first.

## Step by step

### Step 1: Start the cluster
```powershell
minikube start --driver=docker
kubectl get nodes
```
Expected: node `minikube` with status **Ready**. First start takes a few minutes.

### Step 2: Create a pod
```powershell
kubectl run nginx-pod --image=nginx
kubectl get pods
```
Status goes `ContainerCreating` -> `Running`. Repeat `kubectl get pods` until it shows **Running**.

### Step 3: View logs
```powershell
kubectl logs nginx-pod
```
Shows nginx startup messages.

### Step 4: Describe the pod
```powershell
kubectl describe pod nginx-pod
```
Shows name, node, IP, image, status and an **Events** list at the bottom.

### Step 5: Troubleshoot a broken pod
Create a pod with a wrong image name on purpose:
```powershell
kubectl run bad-pod --image=nginx:doesnotexist
kubectl get pods
kubectl describe pod bad-pod
```
`get pods` shows **ErrImagePull** then **ImagePullBackOff**. In `describe`, the **Events** section says the image could not be pulled / not found. That is the reason.

Fix: delete the bad pod and create it with the correct image:
```powershell
kubectl delete pod bad-pod
kubectl run bad-pod --image=nginx
kubectl get pods
```

### Step 6: Clean up
```powershell
kubectl delete pod bad-pod nginx-pod
minikube stop
```

## All commands in sequence
```powershell
minikube start --driver=docker
kubectl get nodes
kubectl run nginx-pod --image=nginx
kubectl get pods
kubectl logs nginx-pod
kubectl describe pod nginx-pod
kubectl run bad-pod --image=nginx:doesnotexist
kubectl get pods
kubectl describe pod bad-pod
kubectl delete pod bad-pod nginx-pod
```

## Command explanation
| Command | Purpose |
|---------|---------|
| `minikube start` | Start the local cluster |
| `kubectl get nodes` | List cluster nodes |
| `kubectl run` | Create a pod |
| `kubectl get pods` | List pods and their status |
| `kubectl logs` | Show the pod's logs |
| `kubectl describe pod` | Show detailed info and events |
| `kubectl delete pod` | Delete a pod |

## Important viva questions
**Q1. What is a pod?**
The smallest deployable unit in Kubernetes, containing one or more containers.

**Q2. What is minikube?**
A tool that runs a single-node Kubernetes cluster locally for learning and testing.

**Q3. What does `ImagePullBackOff` mean?**
Kubernetes cannot download the image (wrong name/tag, or no access) and keeps retrying with delay.

**Q4. What does `CrashLoopBackOff` mean?**
The container starts and keeps crashing. Check `kubectl logs`.

**Q5. Which command shows why a pod failed?**
`kubectl describe pod <name>` (Events section).

**Q6. `logs` vs `describe`?**
`logs` shows the application output. `describe` shows Kubernetes information and events.

**Q7. What is kubectl?**
The command line client for Kubernetes.

## Common errors and fixes
| Error | Fix |
|-------|-----|
| `connection refused` / `Unable to connect to the server` | minikube is not running. Run `minikube start` |
| `minikube start` fails | Docker Desktop is not running. Start it |
| Pod stuck in `ContainerCreating` | Wait 1-2 minutes (image is downloading) |
| `'kubectl' is not recognized` | Install kubectl and add it to Path |

## Conclusion
Thus, a pod was created, its logs and details were viewed, and a failing pod was troubleshot using kubectl.

## Practical difficulty / time / requirement
- **Difficulty:** Medium
- **Execution time:** About 10-15 minutes (first minikube start is slow)
- **Requirement:** Docker Desktop, minikube, kubectl running; internet

## Output
(paste your screenshot here)
