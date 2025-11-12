# Docker Build and Push Instructions

## Prerequisites
1. Install Docker Desktop from: https://www.docker.com/products/docker-desktop
2. Create a Docker Hub account at: https://hub.docker.com
3. Login to Docker Hub in terminal: `docker login`

## Step 1: Build Docker Image
```bash
# Replace 'yourusername' with your Docker Hub username
docker build -t yourusername/face-recognition-ml:latest .
```

**What this does:**
- `docker build`: Creates a Docker image
- `-t yourusername/face-recognition-ml:latest`: Tags the image with a name
- `.`: Uses Dockerfile in current directory

## Step 2: Test Docker Image Locally
```bash
docker run -p 5000:5000 yourusername/face-recognition-ml:latest
```

**What this does:**
- `docker run`: Starts a container from the image
- `-p 5000:5000`: Maps port 5000 (host:container)
- Opens application at: http://localhost:5000

## Step 3: Push to Docker Hub
```bash
# Login to Docker Hub (do this once)
docker login

# Push the image
docker push yourusername/face-recognition-ml:latest
```

**What this does:**
- Uploads your image to Docker Hub
- Makes it accessible from anywhere
- Enables Kubernetes deployment

## Quick Reference Commands

### List local images
```bash
docker images
```

### List running containers
```bash
docker ps
```

### Stop a container
```bash
docker stop <container_id>
```

### Remove an image
```bash
docker rmi yourusername/face-recognition-ml:latest
```

### View container logs
```bash
docker logs <container_id>
```

## For Your Viva - Explain These Concepts

1. **What is a Dockerfile?**
   - Blueprint for creating Docker images
   - Contains instructions to build the application environment

2. **What are Docker layers?**
   - Each instruction in Dockerfile creates a layer
   - Layers are cached for faster rebuilds

3. **Why use Docker?**
   - Consistency across environments
   - Easy deployment
   - Isolation from host system
   - Reproducible builds

4. **What is Docker Hub?**
   - Public registry for Docker images
   - Like GitHub for Docker images
   - Enables sharing and deployment
