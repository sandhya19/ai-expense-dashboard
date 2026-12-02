## 🎥 Video Walkthrough
👉 **[Watch the End-to-End Walkthrough on YouTube](https://youtu.be/y1w3cqEqrow?si=wqMaM03cJbKkR6HE)**

## ☸️ Kubernetes Deployment
ReceiptBrain runs as a two-tier containerised workload (`Next.js` frontend + `Python FastAPI` processor) using Kubernetes `Deployments`, `Services`, `ConfigMaps`, and `Secrets`:

```bash
# 1. Create Kubernetes Secrets from your environment files
kubectl create secret generic backend-secrets --from-env-file=services/receipt-processor/.env
kubectl create secret generic frontend-secrets --from-env-file=.env.local

# 2. Apply Kubernetes manifests
kubectl apply -f k8s/deployment.yaml
kubectl get pods
```

## 🏗️ Architecture & Security
See [`ARCHITECTURE.md`](ARCHITECTURE.md) for the service boundaries, OCR provider abstraction (`Mock`, `Qwen-VL`, `Amazon Bedrock`), and Supabase Row-Level Security (RLS) design.
