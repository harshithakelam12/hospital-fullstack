# 🏥 Hospital Management System – Fullstack Kubernetes Deployment

## 📁 Project Structure
hospital-fullstack/
├── frontend/
├── backend/
├── helm-chart/
└── README.md

## ⚙️ Prerequisites
- Docker
- Kubernetes (Minikube, Kind, or any cluster)
- Helm
- Docker Hub account

## 🚀 Deployment Steps
### 1️⃣ Build Docker Images
docker build -t your_dockerhub_username/hospital-frontend:latest ./frontend
docker build -t your_dockerhub_username/hospital-backend:latest ./backend

### 2️⃣ Push to Docker Hub
docker push your_dockerhub_username/hospital-frontend:latest
docker push your_dockerhub_username/hospital-backend:latest

### 3️⃣ Deploy with Helm
helm install hospital ./helm-chart --namespace hospital --create-namespace 
  --set image.frontend.repository=your_dockerhub_username/hospital-frontend 
  --set image.frontend.tag=latest 
  --set image.backend.repository=your_dockerhub_username/hospital-backend 
  --set image.backend.tag=latest

### 4️⃣ Verify
kubectl get all -n hospital

### 5️⃣ Access
kubectl port-forward svc/hospital-frontend 8080:80 -n hospital
Visit http://localhost:8080
"# hospital-fullstack" 
