# Kubernetes Deployment Instructions

## Prerequisites
1. Install kubectl: https://kubernetes.io/docs/tasks/tools/
2. Set up a Kubernetes cluster (options):
   - **Minikube** (local): https://minikube.sigs.k8s.io/docs/start/
   - **Docker Desktop** (enable Kubernetes in settings)
   - **Cloud providers**: GKE, EKS, AKS

## Understanding the Deployment File

### Deployment Section
```yaml
replicas: 3  # Runs 3 copies of your app for high availability
```
- If one pod fails, K8s automatically creates a new one
- Load is distributed across all 3 replicas
- Zero-downtime updates possible

### Service Section
```yaml
type: LoadBalancer  # Exposes app externally
port: 80           # External port
targetPort: 5000   # Container port
```

## Step 1: Update Deployment File
Before deploying, replace `yourusername` in `kubernetes-deployment.yaml` with your Docker Hub username:
```yaml
image: yourusername/face-recognition-ml:latest
```

## Step 2: Deploy to Kubernetes

### For Minikube (Local Testing)
```bash
# Start Minikube
minikube start

# Enable metrics (optional)
minikube addons enable metrics-server

# Deploy the application
kubectl apply -f kubernetes-deployment.yaml

# Check deployment status
kubectl get deployments

# Check pods (should see 3 running)
kubectl get pods

# Check service
kubectl get services

# Access the application (Minikube)
minikube service face-recognition-service
```

### For Docker Desktop Kubernetes
```bash
# Deploy the application
kubectl apply -f kubernetes-deployment.yaml

# Get external IP (may take a few minutes)
kubectl get services face-recognition-service

# Access at: http://localhost (or external IP shown)
```

### For Cloud Providers (GKE, EKS, AKS)
```bash
# Deploy the application
kubectl apply -f kubernetes-deployment.yaml

# Wait for LoadBalancer to get external IP
kubectl get services -w

# Access using the EXTERNAL-IP shown
```

## Step 3: Verify Deployment

### Check pods are running
```bash
kubectl get pods
# Should show 3 pods in "Running" state
```

### View pod logs
```bash
# Get pod name from 'kubectl get pods'
kubectl logs <pod-name>
```

### Describe a pod (detailed info)
```bash
kubectl describe pod <pod-name>
```

### Check deployment details
```bash
kubectl describe deployment face-recognition-deployment
```

## Step 4: Test High Availability

### Delete a pod (K8s will recreate it automatically)
```bash
# Delete one pod
kubectl delete pod <pod-name>

# Watch pods - you'll see a new one created
kubectl get pods -w
```

### Scale replicas
```bash
# Scale to 5 replicas
kubectl scale deployment face-recognition-deployment --replicas=5

# Check pods
kubectl get pods
```

## Step 5: Update Application

### Update to new version
```bash
# Build new image with tag
docker build -t yourusername/face-recognition-ml:v2 .

# Push to Docker Hub
docker push yourusername/face-recognition-ml:v2

# Update deployment
kubectl set image deployment/face-recognition-deployment face-recognition-container=yourusername/face-recognition-ml:v2

# Watch rolling update
kubectl rollout status deployment/face-recognition-deployment
```

## Common Commands

### View all resources
```bash
kubectl get all
```

### Get detailed logs from all pods
```bash
kubectl logs -l app=face-recognition --all-containers=true
```

### Access pod shell
```bash
kubectl exec -it <pod-name> -- /bin/bash
```

### Port forward for local testing
```bash
kubectl port-forward service/face-recognition-service 8080:80
# Access at: http://localhost:8080
```

### Delete deployment and service
```bash
kubectl delete -f kubernetes-deployment.yaml
```

### View resource usage
```bash
kubectl top pods
kubectl top nodes
```

## Cleanup

```bash
# Delete all resources
kubectl delete deployment face-recognition-deployment
kubectl delete service face-recognition-service

# Or delete using file
kubectl delete -f kubernetes-deployment.yaml

# Stop Minikube (if using)
minikube stop
```

## For Your Viva - Key Concepts to Explain

### 1. What is Kubernetes?
- Container orchestration platform
- Automates deployment, scaling, and management
- Ensures desired state (e.g., always 3 replicas)

### 2. Why use Kubernetes?
- **High Availability**: Auto-restart failed pods
- **Scalability**: Easy to scale up/down
- **Load Balancing**: Distributes traffic across pods
- **Rolling Updates**: Zero-downtime deployments
- **Self-healing**: Replaces unhealthy pods

### 3. Deployment vs Service
- **Deployment**: Manages pods, ensures replicas
- **Service**: Provides stable network endpoint

### 4. What are replicas?
- Multiple identical copies of your app
- If one fails, others continue serving
- Load distributed across all replicas

### 5. Types of Services
- **ClusterIP**: Internal only (default)
- **NodePort**: Exposes on each node's IP
- **LoadBalancer**: Cloud load balancer (what we use)

### 6. What happens when a pod crashes?
1. Kubernetes detects pod is not healthy (liveness probe)
2. Automatically terminates the pod
3. Creates a new pod to maintain replica count
4. New pod starts and becomes ready (readiness probe)

### 7. Resource Limits
```yaml
resources:
  requests: # Minimum guaranteed
  limits:   # Maximum allowed
```
- Prevents one pod from using all resources
- Ensures fair resource distribution

### 8. Health Probes
- **Liveness Probe**: Is container alive? (restart if fails)
- **Readiness Probe**: Is container ready for traffic?

## Architecture Diagram

```
                    Internet
                       |
                  LoadBalancer
                       |
        --------------------------------
        |              |               |
     Pod 1          Pod 2           Pod 3
   (Container)    (Container)     (Container)
    Flask App      Flask App       Flask App
```

## Troubleshooting

### Pods not starting
```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

### Service not accessible
```bash
kubectl get services
kubectl describe service face-recognition-service
```

### Image pull errors
```bash
# Make sure image is public on Docker Hub
# Or create image pull secret for private images
```

### Pods crashing
```bash
# Check logs
kubectl logs <pod-name> --previous

# Check events
kubectl get events --sort-by=.metadata.creationTimestamp
```
