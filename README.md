# 🎮 Numbers Game (2048) on Kubernetes & AWS EKS

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![AWS EKS](https://img.shields.io/badge/AWS_EKS-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

A high-availability web-based **Numbers Game (2048)** containerized and deployed on **Kubernetes (K8s)** and **AWS Elastic Kubernetes Service (EKS)**.

---

## 🚀 Architecture & Overview

This project containerizes the classic 2048 Numbers Game using Docker and orchestrates it on Kubernetes with complete readiness for production deployment on **AWS EKS**.

### Included Resources
- `deployment.yaml`: Defines a multi-replica Kubernetes Deployment with resource limits, CPU/memory requests, and pod selectors.
- `service.yaml`: Kubernetes `LoadBalancer` Service directing traffic on port 80 to game containers.
- `ingress-aws-alb.yaml`: Ingress resource configured for **AWS Load Balancer Controller (ALB)** on EKS.
- `2048-pod.yaml`: Single pod test specification for localized K8s testing.
- `mygame-svc.yaml`: NodePort service manifest for local testing (Minikube / Kind / Docker Desktop).

---

## 🛠️ Quick Start (Local Kubernetes)

To test and run locally using `kubectl` (Minikube, Kind, or Docker Desktop Kubernetes):

```bash
# 1. Apply the Deployment
kubectl apply -f deployment.yaml

# 2. Apply the Service
kubectl apply -f service.yaml

# 3. Check the running resources
kubectl get pods -l app=numbers-game
kubectl get svc numbers-game-service
```

---

## ☁️ Deployment on AWS EKS

Follow these steps to deploy the Numbers Game to a live **AWS EKS Cluster**:

### Prerequisites
- [AWS CLI](https://aws.amazon.com/cli/) installed and configured (`aws configure`)
- [`eksctl`](https://eksctl.io/) installed
- [`kubectl`](https://kubernetes.io/docs/tasks/tools/) installed

### Step 1: Create an EKS Cluster
```bash
eksctl create cluster \
  --name numbers-game-cluster \
  --region us-east-1 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 4 \
  --managed
```

### Step 2: Configure kubectl context
```bash
aws eks update-kubeconfig --name numbers-game-cluster --region us-east-1
```

### Step 3: Deploy Application Resources
```bash
# Deploy game application
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

### Step 4: Access via AWS LoadBalancer
Get the AWS Load Balancer external DNS name:
```bash
kubectl get svc numbers-game-service
```
Copy the `EXTERNAL-IP` URL (e.g. `a1234567890.us-east-1.elb.amazonaws.com`) into your browser to play the game!

### Optional: AWS ALB Ingress Controller Setup
If using AWS ALB Ingress instead of `LoadBalancer` service:
```bash
kubectl apply -f ingress-aws-alb.yaml
```

---

## 📂 Project Structure

```
.
├── deployment.yaml         # K8s Deployment manifest (replicas, limits, container spec)
├── service.yaml            # K8s Service (LoadBalancer)
├── ingress-aws-alb.yaml    # AWS ALB Ingress definition
├── 2048-pod.yaml           # Standalone pod manifest
├── mygame-svc.yaml         # NodePort service manifest
└── README.md               # Project documentation
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git checkout -b feature/AmazingFeature`)
5. Open a Pull Request

---

## 📜 License

Distributed under the MIT License.
