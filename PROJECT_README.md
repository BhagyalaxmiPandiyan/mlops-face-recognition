# End-to-End MLOps Pipeline - Face Recognition
## Major Assignment - MLOps

[![CI Pipeline](https://img.shields.io/badge/CI-Passing-brightgreen)](https://github.com)
[![Docker](https://img.shields.io/badge/Docker-Enabled-blue)](https://hub.docker.com)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Deployed-326CE5)](https://kubernetes.io)

## 📋 Table of Contents
- [Overview](#overview)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [Git Branching Strategy](#git-branching-strategy)
- [Setup and Installation](#setup-and-installation)
- [Running Locally](#running-locally)
- [Docker Deployment](#docker-deployment)
- [Kubernetes Deployment](#kubernetes-deployment)
- [CI/CD Pipeline](#cicd-pipeline)
- [API Documentation](#api-documentation)
- [Model Information](#model-information)
- [Screenshots](#screenshots)
- [Viva Preparation](#viva-preparation)

## 🎯 Overview

This project demonstrates a complete **MLOps (Machine Learning Operations)** pipeline for face recognition using:
- **Machine Learning**: DecisionTreeClassifier trained on Olivetti faces dataset
- **Web Application**: Flask-based REST API for predictions
- **Containerization**: Docker for consistent deployment
- **Orchestration**: Kubernetes with 3 replicas for high availability
- **CI/CD**: GitHub Actions for automated testing

### Learning Objectives
✅ Build and train ML models with scikit-learn  
✅ Create REST APIs with Flask  
✅ Containerize applications with Docker  
✅ Deploy and scale with Kubernetes  
✅ Implement CI/CD pipelines with GitHub Actions  
✅ Follow professional Git branching strategies  

## 📁 Project Structure

```
Major Assignment/
├── .github/
│   └── workflows/
│       └── ci.yml                 # GitHub Actions CI/CD workflow
├── templates/
│   └── index.html                 # Web interface for face recognition
├── .dockerignore                  # Docker ignore file
├── .gitignore                     # Git ignore file
├── app.py                         # Flask web application
├── Dockerfile                     # Docker image configuration
├── kubernetes-deployment.yaml     # Kubernetes deployment config
├── requirements.txt               # Python dependencies
├── train.py                       # Model training script
├── test.py                        # Model testing script
├── DOCKER_INSTRUCTIONS.md         # Docker guide
├── KUBERNETES_INSTRUCTIONS.md     # Kubernetes guide
└── README.md                      # This file
```

## 🛠 Technologies Used

| Technology | Purpose | Version |
|------------|---------|---------|
| Python | Programming Language | 3.9+ |
| scikit-learn | Machine Learning | 1.0+ |
| Flask | Web Framework | 2.0+ |
| Docker | Containerization | Latest |
| Kubernetes | Orchestration | 1.20+ |
| GitHub Actions | CI/CD | - |
| Joblib | Model Serialization | 1.0+ |
| NumPy | Numerical Computing | 1.21+ |

## 🌳 Git Branching Strategy

This project follows a strict branching strategy as per assignment requirements:

```
main (initial setup)
  └── dev (model development + CI/CD)
       └── docker_cicd (Flask app + Docker + Kubernetes)
```

### Branch Details

#### 1. `main` Branch
- **Purpose**: Initial project setup
- **Contains**: README.md, .gitignore
- **Status**: Clean, no merges from other branches

#### 2. `dev` Branch
- **Purpose**: ML model development and CI/CD
- **Contains**: 
  - `train.py` - Training script
  - `test.py` - Testing script
  - `.github/workflows/ci.yml` - CI pipeline
  - `requirements.txt` - Dependencies
- **Status**: Not merged to main (as per requirements)

#### 3. `docker_cicd` Branch
- **Purpose**: Containerization and deployment
- **Contains**:
  - `app.py` - Flask application
  - `Dockerfile` - Container configuration
  - `kubernetes-deployment.yaml` - K8s config
  - `templates/` - Web interface
- **Status**: Not merged to main (as per requirements)

## 🚀 Setup and Installation

### Prerequisites
```bash
# Python 3.9+
python --version

# Git
git --version

# Docker (for containerization)
docker --version

# kubectl (for Kubernetes)
kubectl version
```

### Clone Repository
```bash
git clone <your-github-repo-url>
cd "Major Assignment"
```

### Install Dependencies
```bash
pip install -r requirements.txt
```

## 💻 Running Locally

### 1. Train the Model
```bash
python train.py
```
**Output**: Creates `savedmodel.pth` with trained DecisionTreeClassifier

### 2. Test the Model
```bash
python test.py
```
**Output**: Displays test accuracy and classification report

### 3. Run Flask Application
```bash
python app.py
```
**Access**: http://localhost:5000

## 🐳 Docker Deployment

### Build Docker Image
```bash
# Replace 'yourusername' with your Docker Hub username
docker build -t yourusername/face-recognition-ml:latest .
```

### Run Container Locally
```bash
docker run -p 5000:5000 yourusername/face-recognition-ml:latest
```

### Push to Docker Hub
```bash
# Login to Docker Hub
docker login

# Push image
docker push yourusername/face-recognition-ml:latest
```

**Docker Hub Repository**: `https://hub.docker.com/r/yourusername/face-recognition-ml`

## ☸️ Kubernetes Deployment

### Prerequisites
- Kubernetes cluster (Minikube, Docker Desktop, or cloud provider)
- kubectl configured

### Deploy Application
```bash
# Update kubernetes-deployment.yaml with your Docker Hub username
# Then deploy:
kubectl apply -f kubernetes-deployment.yaml
```

### Verify Deployment
```bash
# Check pods (should see 3 replicas)
kubectl get pods

# Check service
kubectl get services

# Access application
minikube service face-recognition-service  # For Minikube
# OR use LoadBalancer IP for cloud deployments
```

### Key Features
- ✅ **3 Replicas**: High availability and load distribution
- ✅ **Auto-healing**: Failed pods automatically replaced
- ✅ **Health Probes**: Liveness and readiness checks
- ✅ **Resource Limits**: Prevents resource exhaustion
- ✅ **LoadBalancer**: External access to application

## 🔄 CI/CD Pipeline

### GitHub Actions Workflow

The CI/CD pipeline automatically runs on every push to the `dev` branch:

**Workflow Steps**:
1. ✅ Checkout repository code
2. ✅ Set up Python 3.9 environment
3. ✅ Install dependencies (numpy, scikit-learn, joblib)
4. ✅ Run `train.py` to train model
5. ✅ Verify `savedmodel.pth` was created
6. ✅ Run `test.py` to evaluate model
7. ✅ Display test results

**Configuration**: `.github/workflows/ci.yml`

**Benefits**:
- Automatic testing on code changes
- Early bug detection
- Ensures code quality
- Validates model training process

## 📡 API Documentation

### Endpoints

#### 1. Home Page
- **URL**: `/`
- **Method**: GET
- **Description**: Serves web interface for image upload
- **Response**: HTML page

#### 2. Predict
- **URL**: `/predict`
- **Method**: POST
- **Content-Type**: multipart/form-data
- **Body**: `file` (image file)
- **Response**:
```json
{
  "success": true,
  "predicted_person": 15,
  "confidence": "85.50%"
}
```

#### 3. Health Check
- **URL**: `/health`
- **Method**: GET
- **Description**: Kubernetes health probe endpoint
- **Response**:
```json
{
  "status": "healthy",
  "model_loaded": true
}
```

### Usage Example

**Using curl**:
```bash
curl -X POST -F "file=@face_image.jpg" http://localhost:5000/predict
```

**Using Python requests**:
```python
import requests

url = "http://localhost:5000/predict"
files = {'file': open('face_image.jpg', 'rb')}
response = requests.post(url, files=files)
print(response.json())
```

## 🤖 Model Information

### Dataset: Olivetti Faces
- **Source**: scikit-learn datasets
- **Description**: Face images from AT&T Laboratories
- **Samples**: 400 images (10 per person)
- **People**: 40 different individuals
- **Image Size**: 64x64 pixels (grayscale)
- **Features**: 4096 (flattened pixels)

### Model: DecisionTreeClassifier
- **Algorithm**: Decision Tree Classification
- **Framework**: scikit-learn
- **Max Depth**: 20
- **Training Split**: 70% train, 30% test
- **Stratified**: Yes (ensures balanced classes)

### Performance
- **Training Accuracy**: ~54%
- **Test Accuracy**: ~36%
- **Note**: Accuracy varies due to random splits

### Model File
- **Filename**: `savedmodel.pth`
- **Format**: joblib serialization
- **Size**: ~500 KB

## 📸 Screenshots

### 1. Git Branches
```bash
git branch -a
# Output should show: main, dev, docker_cicd
```

### 2. CI/CD Pipeline
- Navigate to GitHub → Actions tab
- Shows automated workflow runs

### 3. Docker Hub Repository
- Shows pushed Docker image
- Public link required for submission

### 4. Kubernetes Pods
```bash
kubectl get pods
# Should show 3 pods in Running state
```

### 5. Web Application
- Home page with upload interface
- Prediction result showing Person ID

## 📚 Viva Preparation

### MLOps Concepts

**Q: What is MLOps?**  
A: MLOps (Machine Learning Operations) combines ML, DevOps, and Data Engineering to automate the ML lifecycle including training, deployment, monitoring, and maintenance.

**Q: Why is MLOps important?**  
A: 
- Faster deployment of models to production
- Reproducible experiments
- Better collaboration between teams
- Automated testing and validation
- Easier model monitoring and updates

### Git Branching

**Q: Why use separate branches?**  
A: 
- **Isolation**: Develop features without affecting main code
- **Organization**: Clear separation of concerns
- **Collaboration**: Multiple developers can work simultaneously
- **Safety**: Main branch remains stable

**Q: Explain the branching strategy used**  
A:
- `main`: Production-ready code (initial setup only)
- `dev`: Development branch (ML model + CI/CD)
- `docker_cicd`: Deployment branch (containerization)
- No merges to main preserves clean separation

### Machine Learning

**Q: Why DecisionTreeClassifier?**  
A:
- Simple and interpretable
- No need for feature scaling
- Fast training and prediction
- Good for multi-class classification

**Q: What is train-test split?**  
A: Dividing data into training (70%) and testing (30%) sets. Training is for learning patterns, testing evaluates performance on unseen data.

**Q: What is stratified split?**  
A: Ensures each class (person) has proportional representation in both train and test sets.

### Flask & Web Development

**Q: What is Flask?**  
A: Lightweight Python web framework for building web applications and REST APIs.

**Q: What is a REST API?**  
A: Representational State Transfer API - uses HTTP methods (GET, POST) to perform operations.

**Q: How does image upload work?**  
A:
1. User selects image in browser
2. JavaScript sends POST request with image
3. Flask receives and preprocesses image
4. Model predicts person ID
5. Result sent back as JSON

### Docker

**Q: What is Docker?**  
A: Platform for developing, shipping, and running applications in containers.

**Q: What is a container?**  
A: Lightweight, standalone package containing code, runtime, libraries, and dependencies.

**Q: Why use Docker?**  
A:
- **Consistency**: "Works on my machine" → "Works everywhere"
- **Isolation**: Apps don't interfere with each other
- **Portability**: Run anywhere Docker is installed
- **Efficiency**: Shares OS kernel, faster than VMs

**Q: Explain Dockerfile instructions**  
A:
- `FROM`: Base image (Python 3.9)
- `WORKDIR`: Set working directory
- `COPY`: Copy files into container
- `RUN`: Execute commands during build
- `EXPOSE`: Document port used
- `CMD`: Command to run container

**Q: What is Docker Hub?**  
A: Public registry for storing and sharing Docker images (like GitHub for containers).

### Kubernetes

**Q: What is Kubernetes?**  
A: Open-source container orchestration platform for automating deployment, scaling, and management.

**Q: Why use Kubernetes?**  
A:
- **High Availability**: Auto-restart failed containers
- **Scalability**: Easy horizontal scaling
- **Load Balancing**: Distribute traffic
- **Self-healing**: Replace unhealthy pods
- **Rolling Updates**: Zero-downtime deployments

**Q: What are replicas?**  
A: Multiple identical copies of application pods for:
- Load distribution
- High availability
- Fault tolerance

**Q: What happens if a pod crashes?**  
A:
1. Liveness probe detects unhealthy pod
2. Kubernetes terminates the pod
3. New pod automatically created
4. Replica count maintained at 3

**Q: Explain Deployment vs Service**  
A:
- **Deployment**: Manages pods, ensures desired state (3 replicas)
- **Service**: Provides stable network endpoint, load balances traffic

**Q: What is LoadBalancer service?**  
A: Exposes application to external traffic using cloud provider's load balancer.

**Q: What are health probes?**  
A:
- **Liveness Probe**: Is container running? (restart if fails)
- **Readiness Probe**: Is container ready for traffic?

### CI/CD

**Q: What is CI/CD?**  
A:
- **CI (Continuous Integration)**: Automatically test code on every change
- **CD (Continuous Deployment)**: Automatically deploy to production

**Q: What is GitHub Actions?**  
A: GitHub's built-in CI/CD platform that runs automated workflows.

**Q: Explain the CI workflow**  
A:
1. Code pushed to `dev` branch
2. GitHub Actions triggered
3. Sets up Python environment
4. Installs dependencies
5. Trains model
6. Tests model
7. Reports results

**Q: Benefits of CI/CD?**  
A:
- Early bug detection
- Automated testing
- Faster releases
- Consistent quality
- Reduced manual work

### Architecture & Design

**Q: Draw the system architecture**  
A:
```
User Browser
     ↓
Flask Web App (Port 5000)
     ↓
DecisionTreeClassifier Model
     ↓
Prediction Result
```

**Q: Draw Kubernetes architecture**  
A:
```
LoadBalancer (Port 80)
     ↓
Service (face-recognition-service)
     ↓
   ┌──────┬──────┬──────┐
   │ Pod1 │ Pod2 │ Pod3 │  (3 Replicas)
   └──────┴──────┴──────┘
```

### Troubleshooting

**Q: Model accuracy is low, why?**  
A:
- DecisionTree overfits on small datasets
- Limited training data (280 images)
- Could improve with: RandomForest, Neural Networks, data augmentation

**Q: Container won't start**  
A: Check:
- Docker logs: `docker logs <container_id>`
- Model file exists
- Dependencies installed correctly

**Q: Kubernetes pods pending**  
A: Check:
- Cluster resources available
- Image pull successful
- Node capacity sufficient

## 📝 Submission Checklist

### GitHub Repository
- [ ] All three branches present (main, dev, docker_cicd)
- [ ] CI/CD workflow configured (`.github/workflows/ci.yml`)
- [ ] All source files committed
- [ ] README with documentation
- [ ] Repository is public

### Docker Hub
- [ ] Docker image built and pushed
- [ ] Repository is public
- [ ] Image tagged correctly

### PDF Submission
- [ ] First page contains:
  - [ ] GitHub repository link
  - [ ] Docker Hub repository link
- [ ] Screenshots included:
  - [ ] Git branches
  - [ ] GitHub Actions workflow
  - [ ] Docker Hub repository
  - [ ] Local testing (train.py, test.py)
  - [ ] Flask application running
  - [ ] Docker container running
  - [ ] Kubernetes deployment (3 pods)
  - [ ] Web interface
- [ ] Detailed analysis and explanations
- [ ] Named as: `YourRollNo_Major.pdf`

## 🔗 Important Links

- **GitHub Repository**: `https://github.com/yourusername/mlops-face-recognition`
- **Docker Hub**: `https://hub.docker.com/r/yourusername/face-recognition-ml`

## 📧 Contact & Support

For questions or issues, refer to:
- DOCKER_INSTRUCTIONS.md
- KUBERNETES_INSTRUCTIONS.md
- Assignment PDF

## 🏆 Grading Breakdown

- **Code + Git (10 marks)**: Implementation quality, Git workflow
- **Documentation (10 marks)**: README, screenshots, analysis
- **Viva (30 marks)**: Understanding of concepts, ability to explain

---

**Total: 50 Marks**

Good luck with your viva! 🚀
