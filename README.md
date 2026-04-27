# CI/CD P
ipeline for Containerized Web Application

An end-to-end DevOps project that automates the build, test, and deployment lifecycle of a Node.js web application using Jenkins, Docker, Kubernetes, and GitHub.

---

## 🚀 Project Overview

Code → GitHub → Jenkins → Docker Build → Test → Kubernetes Deploy

This project demonstrates a complete CI/CD workflow where the application is containerized, validated through health checks, and deployed on Kubernetes using Minikube.

---

## 🛠 Tech Stack

- Git
- GitHub
- Jenkins
- Docker
- Kubernetes
- Minikube
- Linux
- Node.js
- Express.js

---

## 📌 Features

- Automated CI/CD pipeline using Jenkins
- Docker image build and containerized deployment
- Health check validation stage
- Kubernetes Deployment and Service configuration
- Multi-replica workload deployment
- Rollout verification
- Real-world DevOps troubleshooting

---

## 📂 Project Structure

ci-cd-devops-project/
│── app.js
│── package.json
│── Dockerfile
│── Jenkinsfile
│── README.md
└── k8s/
    ├── deployment.yaml
    └── service.yaml

---

## ⚙️ Pipeline Stages

1. Clean Workspace  
2. Clone Repository  
3. Build Docker Image  
4. Run Test Container  
5. Health Check  
6. Deploy to Kubernetes  
7. Verify Rollout

---

## ▶️ Run Locally

```bash
npm install
node app.js

Open: http://localhost:3000

🐳 Docker Run
docker build -t devops-app .
docker run -d -p 3000:3000 devops-app
☸️ Kubernetes Deploy
kubectl apply -f k8s/
minikube service devops-service
📈 Skills Demonstrated
CI/CD Automation
Containerization
Kubernetes Orchestration
Linux Administration
DevOps Troubleshooting
🔮 Future Enhancements
Deploy to AWS EC2
Push images to ECR
Use EKS
Add Monitoring
Add Helm Charts
👤 Author

Prashanth
