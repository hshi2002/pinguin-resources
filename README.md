# 🐧 Pinguin Infra – Kubernetes Manifests

This repository contains the **Kubernetes manifests** for deploying the [Pinguin App](https://github.com/hshi2002/pinguin-app) onto an AWS EKS cluster.

## 📂 Structure
```
deployment/
  pinguin-app.yaml        # Flask frontend + API
  pinguin-worker.yaml     # Worker service (pinging hosts)
service/
  pinguin-app-svc.yaml    # Service exposing the app to Nginx
  mongo-svc.yaml          # Internal MongoDB service
config/
  mongo-secret.yaml       # MongoDB credentials
  app-config.yaml         # App environment variables
ingress/
  pinguin-ingress.yaml    # Ingress resource (if used)
```

## 🚀 Deployment
Manifests are applied via **CI/CD from [pinguin-app](https://github.com/hshi2002/pinguin-app)** pipeline.

### Manual Apply
```bash
# Ensure kubectl is configured for your EKS cluster
kubectl apply -f deployment/
kubectl apply -f service/
kubectl apply -f config/
kubectl apply -f ingress/
```

### Update Image
Images are updated automatically in CI/CD using:
```bash
kubectl set image deployment/pinguin-app pinguin-app=ghcr.io/hshi2002/pinguin-app:<tag>
kubectl set image deployment/pinguin-worker pinguin-worker=ghcr.io/hshi2002/pinguin-app:<tag>
```

## 🛠️ Notes
- The manifests assume a **MongoDB StatefulSet** is running.
- Secrets should be injected via `kubectl create secret` or sealed-secrets.
- Nginx Ingress Controller is required if you want domain exposure.
