# 🚀 QUICK START GUIDE - Your Complete Assignment

## ✅ What's Been Completed

All assignment requirements have been implemented! Here's what you have:

### 1. ✅ Three Git Branches
- **main**: Initial setup (README, .gitignore)
- **dev**: ML model + CI/CD pipeline
- **docker_cicd**: Flask app + Docker + Kubernetes

### 2. ✅ ML Model (DecisionTreeClassifier)
- `train.py`: Trains model on Olivetti faces dataset (70-30 split)
- `test.py`: Tests model and shows accuracy
- Model saved as `savedmodel.pth`

### 3. ✅ Flask Web Application
- `app.py`: Web server for face recognition
- `templates/index.html`: Beautiful UI for image upload
- REST API endpoints for predictions

### 4. ✅ CI/CD Pipeline
- `.github/workflows/ci.yml`: Automated testing on push
- Runs train.py and test.py automatically

### 5. ✅ Docker Configuration
- `Dockerfile`: Container configuration
- `.dockerignore`: Optimization file
- Ready to build and push to Docker Hub

### 6. ✅ Kubernetes Deployment
- `kubernetes-deployment.yaml`: 3 replicas configuration
- LoadBalancer service
- Health probes and resource limits

### 7. ✅ Comprehensive Documentation
- `PROJECT_README.md`: Complete project documentation
- `SUBMISSION_GUIDE.md`: Step-by-step submission instructions
- `DOCKER_INSTRUCTIONS.md`: Docker guide
- `KUBERNETES_INSTRUCTIONS.md`: Kubernetes guide

---

## 🎯 NEXT STEPS - What You Need to Do

### Step 1: Create GitHub Account & Push Code (15 minutes)

1. **Create GitHub account** (if you don't have one):
   - Go to https://github.com
   - Sign up for free

2. **Create new repository**:
   - Click "New Repository"
   - Name: `mlops-face-recognition`
   - Make it **PUBLIC**
   - Don't initialize with anything
   - Click "Create"

3. **Push your code**:
   ```bash
   cd "c:\Users\bhagya\Desktop\IIT\Mlops\Major Assignment"
   
   # Add your GitHub repository (replace URL with yours)
   git remote add origin https://github.com/YOUR-USERNAME/mlops-face-recognition.git
   
   # Push all branches
   git push -u origin main
   git push -u origin dev
   git push -u origin docker_cicd
   ```

4. **Verify**: Check GitHub - you should see all 3 branches

---

### Step 2: Docker Hub Setup & Push (20 minutes)

**Prerequisites**: Install Docker Desktop from https://www.docker.com/products/docker-desktop

1. **Create Docker Hub account**:
   - Go to https://hub.docker.com
   - Sign up for free
   - Verify email

2. **Build and push Docker image**:
   ```bash
   cd "c:\Users\bhagya\Desktop\IIT\Mlops\Major Assignment"
   git checkout docker_cicd
   
   # Login to Docker Hub
   docker login
   # Enter your Docker Hub username and password
   
   # Build image (replace 'YOUR-DOCKERHUB-USERNAME')
   docker build -t YOUR-DOCKERHUB-USERNAME/face-recognition-ml:latest .
   
   # Push to Docker Hub
   docker push YOUR-DOCKERHUB-USERNAME/face-recognition-ml:latest
   ```

3. **Make repository public**:
   - Go to Docker Hub → Your Repositories
   - Click on `face-recognition-ml`
   - Settings → Make Public

4. **Get your link**: 
   - `https://hub.docker.com/r/YOUR-USERNAME/face-recognition-ml`

---

### Step 3: Take Screenshots (30 minutes)

You need about 15 screenshots. Here's the exact commands:

#### Screenshot 1-3: Git & GitHub
```bash
# Show branches
git branch -a

# Show commit history
git log --oneline --graph --all
```
**Also capture**: GitHub repository page showing all 3 branches

#### Screenshot 4: CI/CD
**Capture**: GitHub → Actions tab showing workflow run

#### Screenshot 5-6: Model Training & Testing
```bash
git checkout dev
python train.py
python test.py
```

#### Screenshot 7-8: Flask Application
```bash
git checkout docker_cicd
python app.py
```
**Capture**:
- Terminal showing Flask running
- Browser at http://localhost:5000
- Upload an image and show prediction result

#### Screenshot 9-11: Docker
```bash
docker images
docker ps
```
**Also capture**: Docker Hub repository page

#### Screenshot 12-13: Kubernetes (Optional but recommended)
```bash
# If you have minikube or kubectl
kubectl apply -f kubernetes-deployment.yaml
kubectl get all
kubectl get pods
```

#### Screenshot 14: Project Files
**Capture**: File explorer showing project structure

---

### Step 4: Create PDF Document (2-3 hours)

Use the template in `SUBMISSION_GUIDE.md`. Your PDF should have:

**Page 1**: Links
```
Name: [Your Name]
Roll Number: [Your Roll Number]

GitHub Repository: [Your GitHub link]
Docker Hub Repository: [Your Docker Hub link]
```

**Then include** (15-20 pages total):
1. Introduction (1 page)
2. Git Branching Strategy (2-3 pages with screenshots)
3. ML Model Development (2-3 pages with screenshots)
4. Flask Web Application (2 pages with screenshots)
5. CI/CD Pipeline (2 pages with screenshots)
6. Docker Implementation (3 pages with screenshots)
7. Kubernetes Deployment (3 pages with screenshots)
8. Challenges & Solutions (1-2 pages)
9. Analysis & Conclusion (1-2 pages)

**Important**: 
- Include ALL screenshots
- Explain EACH screenshot
- Write detailed analysis
- Make it professional

**Save as**: `YourRollNumber_Major.pdf`

---

## 📚 VIVA PREPARATION (Study This!)

### Core Concepts to Master

#### 1. MLOps
**Q: What is MLOps?**  
**A**: Machine Learning Operations - combines ML, DevOps, and Data Engineering to automate the ML lifecycle.

**Benefits**: Faster deployment, reproducible experiments, automated testing, easier monitoring.

#### 2. Git Branching
**Q: Why separate branches?**  
**A**: 
- `main`: Stable production code
- `dev`: Feature development and testing
- `docker_cicd`: Deployment configurations
- Keeps changes isolated and organized

**Q: Why not merge to main?**  
**A**: Assignment requirement - demonstrates understanding of branch isolation and professional workflow.

#### 3. Machine Learning
**Dataset**: Olivetti faces - 400 images, 40 people, 64x64 pixels  
**Model**: DecisionTreeClassifier  
**Split**: 70% train, 30% test  
**Accuracy**: ~36% test accuracy

**Q: Why low accuracy?**  
**A**: Small dataset, simple model. Could improve with RandomForest, CNN, or data augmentation.

#### 4. Flask
**Routes**:
- `/` - Home page (GET)
- `/predict` - Prediction endpoint (POST)
- `/health` - Health check (GET)

**Image Processing**: Grayscale → Resize to 64x64 → Flatten → Normalize → Predict

#### 5. Docker
**Q: What is Docker?**  
**A**: Containerization platform - packages app with all dependencies.

**Q: Docker vs VM?**  
**A**: 
- Docker: Shares OS kernel, lightweight, fast
- VM: Full OS copy, heavy, slower

**Dockerfile explained**:
```dockerfile
FROM python:3.9-slim      # Base image
WORKDIR /app              # Working directory
COPY requirements.txt .   # Copy dependencies
RUN pip install -r...     # Install packages
COPY . .                  # Copy application
EXPOSE 5000               # Port number
CMD ["python", "app.py"]  # Start command
```

#### 6. Kubernetes
**Q: What is Kubernetes?**  
**A**: Container orchestration - automates deployment, scaling, and management.

**Key Features**:
- **3 Replicas**: High availability, load distribution
- **Self-healing**: Auto-restart failed pods
- **LoadBalancer**: External access
- **Health Probes**: Liveness (restart if unhealthy) + Readiness (ready for traffic)

**Q: What happens if pod crashes?**  
**A**: 
1. Liveness probe detects failure
2. Kubernetes terminates pod
3. New pod created automatically
4. Maintains 3 replicas

#### 7. CI/CD
**GitHub Actions Workflow**:
1. Checkout code
2. Setup Python
3. Install dependencies
4. Train model
5. Test model
6. Report results

**Benefits**: Automatic testing, early bug detection, consistent quality

---

## 🎓 Common Viva Questions & Answers

### Technical Questions

**Q: Explain your project architecture**  
**A**: [Draw this diagram]
```
User → Browser → Flask (Port 5000) → ML Model → Prediction
                    ↓
              Docker Container
                    ↓
            Kubernetes (3 Pods)
                    ↓
              LoadBalancer
```

**Q: Why scikit-learn DecisionTree?**  
**A**: Simple, interpretable, fast training, no feature scaling needed, good for multi-class.

**Q: How does Flask handle image upload?**  
**A**: 
1. User uploads via HTML form
2. Flask receives as file object
3. Convert to PIL Image
4. Preprocess (grayscale, resize, flatten, normalize)
5. Model predicts
6. Return JSON response

**Q: What's in savedmodel.pth?**  
**A**: Serialized DecisionTreeClassifier trained on Olivetti faces using joblib.

**Q: Why train.py runs in Dockerfile?**  
**A**: Ensures model is ready when container starts. Model trained during build, not runtime.

**Q: Explain Kubernetes Service**  
**A**: Provides stable endpoint and load balances traffic across 3 pod replicas.

**Q: What if all 3 pods crash?**  
**A**: Kubernetes automatically creates 3 new pods to maintain desired state.

**Q: How does CI/CD help?**  
**A**: Automatically tests code on every push. Catches bugs early, ensures code quality.

---

## 🔧 Testing Commands (Run These Before Submission)

```bash
# Test 1: Model works
git checkout dev
python train.py
python test.py

# Test 2: Flask works
git checkout docker_cicd
python app.py
# Open http://localhost:5000 and test

# Test 3: Docker builds
docker build -t test-build .

# Test 4: All branches exist
git branch -a
```

---

## ⚠️ Common Mistakes to Avoid

1. ❌ **Forgetting to push all branches to GitHub**
   ✅ Push main, dev, AND docker_cicd

2. ❌ **Private repository**
   ✅ Make GitHub and Docker Hub repositories PUBLIC

3. ❌ **Wrong PDF filename**
   ✅ Use: `YourRollNumber_Major.pdf`

4. ❌ **Missing links on first page**
   ✅ Include both GitHub and Docker Hub links

5. ❌ **Poor quality screenshots**
   ✅ Clear, readable, properly labeled

6. ❌ **No analysis in PDF**
   ✅ Explain WHY, not just WHAT

7. ❌ **Not testing before submission**
   ✅ Run all commands to verify everything works

---

## 📝 Final Checklist

### Before Submission ✅
- [ ] GitHub repository created and PUBLIC
- [ ] All 3 branches pushed to GitHub
- [ ] Docker Hub account created
- [ ] Docker image built and pushed
- [ ] Docker Hub repository is PUBLIC
- [ ] 15+ screenshots taken
- [ ] PDF document created (15-20 pages)
- [ ] First page has both links
- [ ] PDF named correctly: `RollNumber_Major.pdf`
- [ ] All code tested and working
- [ ] Read PROJECT_README.md
- [ ] Practiced explaining architecture

### For Viva ✅
- [ ] Can explain every line of code
- [ ] Can draw architecture diagram
- [ ] Understand Git branching strategy
- [ ] Know Docker vs VM differences
- [ ] Understand Kubernetes concepts
- [ ] Can explain CI/CD workflow
- [ ] Practiced demo of running application
- [ ] Know how to troubleshoot issues

---

## 🎯 Time Estimate

- **GitHub setup & push**: 15 minutes
- **Docker Hub & push**: 20 minutes  
- **Screenshots**: 30 minutes
- **PDF creation**: 2-3 hours
- **Testing & review**: 30 minutes
- **Viva preparation**: 2-3 hours

**Total**: 6-8 hours

---

## 📞 Need Help?

1. **Code issues**: Check error messages, read documentation files
2. **Concept confusion**: Review PROJECT_README.md viva section
3. **Submission doubts**: Follow SUBMISSION_GUIDE.md step by step

---

## 🎉 You're Ready!

Everything is implemented and documented. Just follow the steps above to:
1. Push to GitHub ✅
2. Push to Docker Hub ✅
3. Take screenshots ✅
4. Create PDF ✅
5. Submit ✅
6. Prepare for viva ✅

**Good luck! You've got this! 🚀**
