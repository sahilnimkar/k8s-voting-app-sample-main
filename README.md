## Components
- Voting frontend (users submit votes)
- Result service (displays real-time results)
- Redis queue (temporary storage)
- Worker service (processes votes)

## How to Deploy
1. Build Docker images (or use prebuilt images)
2. Apply Kubernetes manifests:
    ```
    kubectl apply -f k8s/
    ```
3. Expose services with NodePort or LoadBalancer
4. Access web UI via assigned port

## Purpose
Learning Kubernetes deployments, services, and orchestration.
