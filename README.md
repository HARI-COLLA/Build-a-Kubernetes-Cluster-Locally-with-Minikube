# TASK 5 — Minikube Kubernetes Cluster Deployment (Windows)

## 📌 Overview
This project is part of TASK 5, where we deploy a custom Nginx-based application to a local Kubernetes cluster using Minikube on **Windows**.  
The setup includes:
- Custom Docker image with HTML content
- Kubernetes Deployment
- Kubernetes Service (NodePort)
- Scaling & rolling updates
- Screenshots for proof of execution

---

## 🛠 Prerequisites
- Windows 10/11
- Docker Desktop (with WSL2 enabled)
- kubectl
- Minikube

---

## 📂 Folder Structure
TASK5-Minikube/
│
├── Dockerfile
├── deployment.yaml
├── service.yaml
├── README.md
│
├── html/
│ └── index.html
│
└── screenshots/
├── pods.png
├── services.png
├── describe-deployment.png 


---

## 🚀 Steps to Run

### 1️⃣ start Minikube
```powershell
minikube start --driver=docker --memory=4096 --cpus=2
kubectl get nodes

###2️⃣ Point Docker to Minikube’s Docker daemon
& minikube -p minikube docker-env --shell powershell | Invoke-Expression

3️⃣ Build Docker Image
docker build -t myapp:1.0 .
docker images

4️⃣ Deploy to Kubernetes
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

5️⃣ Verify Deployment
kubectl get deployments
kubectl get pods -o wide
kubectl get svc

6️⃣ Access the Application
minikube service myapp-service --url


