# Kubernetes & Amazon EKS Portfolio

[![Kubernetes CI](https://github.com/RepoforKumar/kube-main/actions/workflows/kubernetes-ci.yml/badge.svg?branch=main)](https://github.com/RepoforKumar/kube-main/actions/workflows/kubernetes-ci.yml)

A collection of Kubernetes learning exercises, Helm templates, and Terraform-based Amazon EKS infrastructure examples. The recommended starting point is the curated workload project below.

## Featured project: Kubernetes Web Workload

**[Open project documentation](projects/01-web-workload/)**

A small Kubernetes application deployment designed to demonstrate common workload practices:

- Namespace and ConfigMap
- Multi-replica Deployment and ClusterIP Service
- Readiness and liveness probes
- CPU and memory requests/limits
- Non-root container execution, read-only root filesystem, dropped capabilities
- Horizontal Pod Autoscaler

The project runs on a local Kubernetes cluster such as kind or minikube and does not provision AWS resources.

### Quick start

See the [project README](projects/01-web-workload/README.md) for prerequisites, deployment, verification, port-forwarding, and cleanup commands.

## Repository map

| Path | Contents |
|---|---|
| `projects/01-web-workload/` | Curated Kubernetes workload project |
| `dev/kubernetes_deployments/` | Learning examples for Pods, Deployments, Services, Ingress, HPA, Jobs, CronJobs, ConfigMaps, and Secrets |
| `dev/networkpolicy/` | NetworkPolicy examples |
| `dev/upgrade/` | Pod disruption budget and pod anti-affinity examples |
| `demo/` | Helm chart example |
| `dev/` and `module/eks/` | Terraform configuration for an Amazon EKS cluster |

## CI validation

GitHub Actions performs two checks:

1. Kubeconform validates the curated Kubernetes manifests against Kubernetes schemas.
2. Helm lint checks the chart under `demo/`.

These checks validate configuration structure. They do not create a cluster, deploy workloads, or prove runtime behavior.

## Amazon EKS Terraform warning

The Terraform files under `dev/` and `module/eks/` are retained as learning material and are **not currently recommended for deployment**. Review and redesign networking, IAM permissions, cluster/node versions, subnet placement, SSH exposure, and cost settings before using them. The existing security group configuration includes broad SSH ingress, and the example uses public subnets for worker nodes.

An EKS cluster and its worker nodes can incur ongoing AWS charges. Do not run `terraform apply` without reviewing the plan, security configuration, and estimated cost.

## Secrets and credentials

Kubernetes Secret values encoded with Base64 are not encrypted by Base64. The legacy Secret example now contains placeholders only. Do not commit real credentials, kubeconfigs, private keys, Terraform state, or local `.tfvars` files. For real workloads, use an appropriate secret-management integration and configure encryption at rest and access controls.

## Scope

This repository is a learning and portfolio collection, not a production-ready Kubernetes platform. The curated workload is intended for hands-on practice and CI validation. Production environments need additional controls for networking, TLS, identity, policy, observability, upgrades, backups, and disaster recovery.
