# Kubernetes Web Workload

A small, security-conscious Kubernetes workload that demonstrates core application deployment practices without requiring cloud infrastructure.

## What it demonstrates

- Namespace isolation and resource organization
- ConfigMap-based application content
- Deployment with multiple replicas
- ClusterIP Service discovery
- Readiness and liveness probes
- CPU and memory requests/limits
- Non-root container execution and a read-only root filesystem
- Dropped Linux capabilities and disabled service-account token automount
- Horizontal Pod Autoscaler (HPA)

## Prerequisites

- A working Kubernetes cluster and configured `kubectl` context
- Metrics Server installed for HPA metrics
- Permission to create Namespaces, ConfigMaps, Deployments, Services, and HPAs

This lab can run on a local cluster such as kind or minikube. It does not create AWS resources.

## Deploy

From this directory:

```bash
kubectl apply -f namespace.yaml
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml
```

Check the rollout and resources:

```bash
kubectl -n portfolio-web rollout status deployment/portfolio-web
kubectl -n portfolio-web get pods,svc,hpa
```

Access the service locally using port forwarding:

```bash
kubectl -n portfolio-web port-forward service/portfolio-web 8080:80
```

Open `http://localhost:8080` in a browser.

## Cleanup

```bash
kubectl delete namespace portfolio-web
```

## Notes

- The HPA requires Metrics Server. Without it, the workload can still run, but autoscaling metrics will be unavailable.
- The sample uses the unprivileged Nginx image and mounts writable temporary/cache paths while keeping the container root filesystem read-only.
- Review image tags and pin a tested image digest before adopting this pattern in a production environment.
- This is a portfolio lab, not a complete production platform. Ingress, TLS, network policies, secrets management, observability, and cluster-level policy are intentionally outside this workload's scope.
