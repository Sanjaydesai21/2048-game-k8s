# 🎮 2048 Game Deployment on Kubernetes

This project demonstrates how to deploy the popular **2048 Game** application on a Kubernetes cluster using a Pod and expose it to external users through a Kubernetes Service of type **LoadBalancer**.

It is a beginner-friendly Kubernetes project designed to understand the fundamentals of:

- Kubernetes Pods
- Labels and Selectors
- Services
- LoadBalancer Exposure
- Application Deployment

---

## 📂 Project Structure

```bash
2048-game-k8s/
├── 2048-pod.yaml
└── 2048-svc.yaml
```

---

## 🚀 Project Overview

The deployment consists of two Kubernetes resources:

### 1. Pod

The Pod runs the 2048 game container.

- Pod Name: `2048-game`
- Container Name: `game-cont`
- Image Used: `oats87/2048`
- Exposed Container Port: `80`

### 2. Service

The Service exposes the Pod to users.

- Service Name: `svc-2048`
- Service Type: `LoadBalancer`
- Port: `80`
- Target Port: `80`

The Service uses labels to identify the Pod and route traffic to it.

---

## 📋 Prerequisites

Before deploying this project, ensure you have:

- Kubernetes Cluster (Minikube, EKS, K3s, etc.)
- kubectl installed and configured
- Access to create Kubernetes resources

Verify cluster connectivity:

```bash
kubectl get nodes
```

---

## 📄 Pod Manifest

File: `2048-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
    name: 2048-game
    labels:
      type: game
spec:
  containers:
  - name: game-cont
    image: oats87/2048
    ports:
    - containerPort: 80
```

---

## 📄 Service Manifest

File: `2048-svc.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: svc-2048
  labels:
    type: game
spec:
  type: LoadBalancer
  selector:
    type: game
  ports:
  - port: 80
    targetPort: 80
```

---

## ⚙️ Deployment Steps

### Step 1: Deploy the Pod

```bash
kubectl apply -f 2048-pod.yaml
```

Expected Output:

```bash
pod/2048-game created
```

---

### Step 2: Verify the Pod

```bash
kubectl get pods
```

Example:

```bash
NAME         READY   STATUS    RESTARTS   AGE
2048-game    1/1     Running   0          1m
```

---

### Step 3: Deploy the Service

```bash
kubectl apply -f 2048-svc.yaml
```

Expected Output:

```bash
service/svc-2048 created
```

---

### Step 4: Verify the Service

```bash
kubectl get svc
```

Example:

```bash
NAME         TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)
svc-2048     LoadBalancer   10.100.50.10    <pending>       80:31245/TCP
```

If using a cloud provider such as AWS EKS, an external Load Balancer IP/DNS will eventually be assigned.

Example:

```bash
NAME         TYPE           CLUSTER-IP      EXTERNAL-IP
svc-2048     LoadBalancer   10.100.50.10    a1b2c3.amazonaws.com
```

---

## 🌐 Access the Application

After the LoadBalancer becomes active, open the assigned External IP or DNS in your browser:

```bash
http://<EXTERNAL-IP>
```

You should see the 2048 game running successfully.

---

## Useful Commands

### View Pods

```bash
kubectl get pods
```

### View Services

```bash
kubectl get svc
```

### Describe Pod

```bash
kubectl describe pod 2048-game
```

### Describe Service

```bash
kubectl describe svc svc-2048
```

### View Logs

```bash
kubectl logs 2048-game
```

### Delete Resources

Delete Pod:

```bash
kubectl delete -f 2048-pod.yaml
```

Delete Service:

```bash
kubectl delete -f 2048-svc.yaml
```

Delete Everything:

```bash
kubectl delete -f .
```

---

## 🎯 Learning Outcomes

By completing this project, you will understand:

- How Pods work in Kubernetes
- How labels and selectors connect resources
- How Services expose applications
- The purpose of LoadBalancer Services
- Basic Kubernetes application deployment workflow

---

## 📚 Future Improvements

This project can be enhanced by:

- Converting the Pod into a Deployment
- Adding multiple replicas
- Implementing rolling updates
- Using Ingress instead of LoadBalancer
- Deploying on Amazon EKS
- Integrating monitoring with Prometheus and Grafana
- Automating deployment using CI/CD pipelines

---

## 👨‍💻 Author

**Sanjay Desai**

A hands-on Kubernetes practice project created to strengthen DevOps and Cloud engineering skills.
